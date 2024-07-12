# Explicação Detalhada: 
[código completo sem cortes](https://github.com/jcbertucci/datawarehouse-datasets/wiki/C%C3%B3digo-Completo)
## 1. Tratamento de ambiente e Importações Necessárias:

```
# Instalar bibliotecas necessárias
!pip install openpyxl
!pip install -U kaleido
!pip install plotly
!pip install git+https://github.com/plotly/Kaleido.git
!pip install scikit-learn

import os
import requests
import pandas as pd
from io import BytesIO
from pyspark.sql import SparkSession
from pyspark.sql.functions import col
import plotly.express as px
from plotly.graph_objects import Figure
from kaleido.scopes.plotly import PlotlyScope
from pyspark.sql.types import StringType
from pyspark.sql.functions import count, when, isnull

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report, roc_auc_score, roc_curve
import seaborn as sns
import matplotlib.pyplot as plt

# Verificar e criar diretório /mnt/data/ se necessário
path = "/mnt/data/"
if not os.path.exists(path):
    os.makedirs(path)
    print(f"Criando diretório {path}")
else:
    print(f"O diretório {path} já existe.")
```
## 2. Coleta
### * Este bloco baixa os arquivos XLSX dos URLs do GitHub e carrega em DataFrames.
```
# Função para baixar arquivos XLSX do GitHub
def baixar_arquivo_github(url):
    response = requests.get(url)
    if response.status_code == 200:
        data = BytesIO(response.content)
        df = pd.read_excel(data, engine='openpyxl')
        return df
    else:
        print("Erro ao baixar o arquivo: ", response.status_code)
        return None

# URLs dos arquivos XLSX no GitHub
url_dimcliente = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimCliente.xlsx'
url_dimestado = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimEstados.xlsx'
url_dimassinatura = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimAssinatura.xlsx'
url_datacallcenter = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimDataCallCenter.xlsx'
url_fatocancelamento = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/Fato_Cancelamento.xlsx'

# Baixar e carregar os arquivos XLSX
dataframes = {
    "DimCliente": baixar_arquivo_github(url_dimcliente),
    "DimAssinatura": baixar_arquivo_github(url_dimassinatura),
    "DimDataCallCenter": baixar_arquivo_github(url_datacallcenter),
    "DimEstados": baixar_arquivo_github(url_dimestado),
    "FatoCancelamento": baixar_arquivo_github(url_fatocancelamento)
}

```
## 3. Primeira Carga com Spark
```# Converter para Spark DataFrame e criar views temporárias
for name, df in dataframes.items():
    if df is not None:
        df.columns = df.columns.str.strip()  # Remover espaços extras dos nomes das colunas
        spark_df = spark.createDataFrame(df)
        spark_df.createOrReplaceTempView(name)
        print(f"Esquema da tabela {name}:")
        spark_df.printSchema()  # Imprimir o esquema da tabela
    else:
        print(f"Erro ao carregar a tabela {name}")

# Exibir as tabelas carregadas
spark.sql("SHOW TABLES").show()

```
## 4. Análises de PK e FK
```
# Inferir chaves primárias e estrangeiras
def inferir_chaves(tabelas):
    chaves_primarias = {}
    chaves_estrangeiras = {}

    for tabela in tabelas:
        df = spark.table(tabela)
        # Inferir chave primária
        primary_keys = [col for col in df.columns if col.lower().endswith('id') and 'clienteid' in col.lower()]
        if len(primary_keys) == 1:
            chaves_primarias[tabela] = primary_keys[0]

        # Inferir chaves estrangeiras
        foreign_keys = [col for col in df.columns if col.lower().endswith('id') and col not in primary_keys]
        if foreign_keys:
            chaves_estrangeiras[tabela] = foreign_keys

    return chaves_primarias, chaves_estrangeiras

# Listar as tabelas carregadas
tabelas_carregadas = [row.tableName for row in spark.sql("SHOW TABLES").collect()]
chaves_primarias, chaves_estrangeiras = inferir_chaves(tabelas_carregadas)

print("Chaves Primárias:", chaves_primarias)
print("Chaves Estrangeiras:", chaves_estrangeiras)
```
Print do resultado: 
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/a5730ecb-2731-425a-93b4-94159c90bd84)

## 5. Análise de Qualidade de Dados
```
# Analisar a qualidade dos dados
for table_name in ["DimCliente", "DimEstados", "DimAssinatura", "DimDataCallCenter", "FatoCancelamento"]:
    df = spark.sql(f"SELECT * FROM {table_name}")
    print(f"Análise de qualidade de dados para a tabela {table_name}:")

    # Estatísticas descritivas
    print("Estatísticas descritivas:")
    df.describe().show()

    # Verificar valores nulos
    print("Valores nulos por coluna:")
    for col in df.columns:
        null_count = df.filter(df[col].isNull()).count()
        if null_count > 0:
            print(f"{col}: {null_count} valores nulos")
        else:
            print(f"{col}: sem valores nulos")

    # Verificar duplicatas
    print("Número de registros duplicados:")
    duplicate_count = df.count() - df.dropDuplicates().count()
    print(f"{duplicate_count} registros duplicados")

    # Análise de dados categóricos
    print("Distribuição de valores categóricos:")
    for col in df.columns:
        if df.schema[col].dataType == StringType():
            df.groupBy(col).count().show(truncate=False)

    print("\n" + "-"*50 + "\n")

```
## 5. JOINs.
```# Carregar os dados da tabela combinada para análise 
df_combined = spark.sql("""
    SELECT 
        f.ClienteID, f.ligacoes_callcenter, f.Dias_de_atraso, f.meses_ultima_interacao, f.cancelou, f.DataCancelamento,
        f.`Motivo Cancelamento` AS MotivoCancelamento, f.Investimento,
        c.Idade, c.sexo, c.Assinatura, c.TipoAssinatura, c.TipoPlano, c.DataAssinatura, c.tempo_como_assin,
        a.assinatura AS assinatura_nome, a.duracao_contrato, a.TipoPlano AS plano_tipo, a.Mensal, a.ValorPlano,
        e.Estados, e.UF,
        d.DataLigacao
    FROM FatoCancelamento f
    LEFT JOIN DimCliente c ON f.ClienteID = c.ClienteID
    LEFT JOIN DimAssinatura a ON c.AssinID = a.AssinID
    LEFT JOIN DimEstados e ON c.EstadoID = e.EstadoID
    LEFT JOIN DimDataCallCenter d ON f.ClienteID = d.ClienteID
""")
```
## 6. Carga Final
```# Salvar os dados combinados em um destino final
df_combined.write.mode("overwrite").parquet("/mnt/data/final_combined_data.parquet")
```
## 7. Análises de Cancelamento por Atributo, com display de percentual de cancelamento, com filtro e sem filtro.
```# Exibição da distribuição geral de cancelamento
print("Distribuição geral de cancelamento:")
df_combined = df_combined.toPandas()
display(df_combined['cancelou'].value_counts(normalize='true'))
print("\n" + "-"*50 + "\n")
df_combined = df_combined[df_combined['duracao_contrato']!= "Monthly"]
df_combined = df_combined[df_combined['Mensal']< 120]
df_combined = df_combined[df_combined['Investimento']< 1000]
df_combined = df_combined[df_combined['ligacoes_callcenter']< 5]
df_combined = df_combined[df_combined['Dias_de_atraso']<= 20]
df_combined = df_combined[df_combined['Idade']<= 50]
df_combined = df_combined[df_combined['meses_ultima_interacao']<= 15]
print("Distribuição de cancelamento após aplicar medidas:")
display(df_combined['cancelou'].value_counts(normalize='true'))
```
![image](https://github.com/user-attachments/assets/4da78ae2-6cdf-40f0-ad56-1838efd34320)
```
# Amostrar os dados para evitar exceder o limite de tamanho
df_sample = df_combined.sample(n=1000, random_state=1)  # Ajuste o número conforme necessário

# Inicializar PlotlyScope
scope = PlotlyScope(
    plotlyjs="https://cdn.plot.ly/plotly-latest.min.js",
)

# Gerar histogramas para cada coluna e salvar usando PlotlyScope
for coluna in df_sample.columns:
    if coluna != 'cancelou':  # Evitar gerar histograma para a própria coluna 'cancelou'
        grafico = px.histogram(df_sample, x=coluna, color='cancelou', title=f'Histograma de {coluna} por Churn')
        fig = Figure(data=grafico.data, layout=grafico.layout)
        with open(f"/mnt/data/histogram_{coluna}.png", "wb") as f:
            f.write(scope.transform(fig, format="png"))
        grafico.show()

print("Análise e gráficos salvos com sucesso.")

```
# 8. Análises Preditivas e ML
## Escolha do método
### Preparação dos dados para os modelos de Regressão Logística e Árvore de Decisão
```
# Preparação dos dados para os modelos de Regressão Logística e Árvore de Decisão
# Selecionar as colunas relevantes para a predição
colunas_relevantes = [
    'ligacoes_callcenter', 'Dias_de_atraso', 'meses_ultima_interacao', 'Investimento', 'Idade', 'sexo', 
    'TipoAssinatura', 'TipoPlano', 'tempo_como_assin', 'duracao_contrato', 'Mensal', 'ValorPlano', 'Estados', 'UF'
]
df_model = df_combined[colunas_relevantes + ['cancelou']]

# Converter variáveis categóricas em variáveis dummy
df_model = pd.get_dummies(df_model, columns=['sexo', 'TipoAssinatura', 'TipoPlano', 'duracao_contrato', 'Estados', 'UF'], drop_first=True)

# Separar variáveis independentes (X) e dependentes (y)
X = df_model.drop('cancelou', axis=1)
y = df_model['cancelou']

# Dividir os dados em conjunto de treinamento e teste
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

# Treinar o modelo de Regressão Logística
modelo_lr = LogisticRegression(max_iter=1000)
modelo_lr.fit(X_train, y_train)

# Fazer previsões com Regressão Logística
y_pred_lr = modelo_lr.predict(X_test)

# Avaliar o modelo de Regressão Logística
print("Acurácia Regressão Logística:", accuracy_score(y_test, y_pred_lr))
print("Relatório de Classificação Regressão Logística:")
print(classification_report(y_test, y_pred_lr))

# Matriz de confusão Regressão Logística
matriz_confusao_lr = confusion_matrix(y_test, y_pred_lr)
sns.heatmap(matriz_confusao_lr, annot=True, fmt='d', cmap='Blues')
plt.xlabel('Previsto')
plt.ylabel('Real')
plt.title('Matriz de Confusão - Regressão Logística')
plt.show()

# Curva ROC para Regressão Logística
fpr, tpr, _ = roc_curve(y_test, modelo_lr.predict_proba(X_test)[:,1])
roc_auc = roc_auc_score(y_test, y_pred_lr)
plt.plot(fpr, tpr, label='Curva ROC (área = %0.2f)' % roc_auc)
plt.plot([0, 1], [0, 1], 'k--')
plt.xlabel('Taxa de Falsos Positivos')
plt.ylabel('Taxa de Verdadeiros Positivos')
plt.title('Curva ROC - Regressão Logística')
plt.legend(loc='lower right')
plt.show()

# Treinar o modelo de Árvore de Decisão
modelo_dt = DecisionTreeClassifier(random_state=42)
modelo_dt.fit(X_train, y_train)

# Fazer previsões com Árvore de Decisão
y_pred_dt = modelo_dt.predict(X_test)

# Avaliar o modelo de Árvore de Decisão
print("Acurácia Árvore de Decisão:", accuracy_score(y_test, y_pred_dt))
print("Relatório de Classificação Árvore de Decisão:")
print(classification_report(y_test, y_pred_dt))

# Matriz de confusão Árvore de Decisão
matriz_confusao_dt = confusion_matrix(y_test, y_pred_dt)
sns.heatmap(matriz_confusao_dt, annot=True, fmt='d', cmap='Blues')
plt.xlabel('Previsto')
plt.ylabel('Real')
plt.title('Matriz de Confusão - Árvore de Decisão')
plt.show()

# Curva ROC para Árvore de Decisão
fpr, tpr, _ = roc_curve(y_test, modelo_dt.predict_proba(X_test)[:,1])
roc_auc = roc_auc_score(y_test, y_pred_dt)
plt.plot(fpr, tpr, label='Curva ROC (área = %0.2f)' % roc_auc)
plt.plot([0, 1], [0, 1], 'k--')
plt.xlabel('Taxa de Falsos Positivos')
plt.ylabel('Taxa de Verdadeiros Positivos')
plt.title('Curva ROC - Árvore de Decisão')
plt.legend(loc='lower right')
plt.show()
```


### Devido à alta acurácia percebida com a Árvore de decisão, este foi o modelo escolhido.
 
![image](https://github.com/user-attachments/assets/7ce4b9a2-7d90-40d3-aea7-7be9d96ef2d2)

![image](https://github.com/user-attachments/assets/a9362c18-c399-49ef-bdbd-7423083e3448)

# 9. Prever clientes com maior potencial de cancelamento usando o modelo de Árvore de Decisão
```
# Reconstruir df_model para garantir que todas as colunas estejam presentes
df_model = df_combined[colunas_relevantes + ['cancelou']]
df_model = pd.get_dummies(df_model, columns=['sexo', 'TipoAssinatura', 'TipoPlano', 'duracao_contrato', 'Estados', 'UF'], drop_first=True)

# Prever probabilidades de cancelamento
df_combined['proba_cancelamento'] = modelo_dt.predict_proba(df_model.drop('cancelou', axis=1))[:, 1]

# Selecionar clientes com potencial de cancelamento acima de 0.8 e remover duplicatas
clientes_com_potencial_de_cancelamento = df_combined[df_combined['proba_cancelamento'] > 0.8]
clientes_unicos = clientes_com_potencial_de_cancelamento.drop_duplicates(subset='ClienteID')

# Classificar pelo potencial de cancelamento e exibir os 10 principais
top_clientes = clientes_unicos[['ClienteID', 'proba_cancelamento']].sort_values(by='proba_cancelamento', ascending=False).head(10)
print("Top 10 clientes com maior potencial de cancelamento:")
display(top_clientes)

# Gerar lista de IDs dos top clientes
top_clientes_ids = top_clientes['ClienteID'].tolist()

# Criar a view temporária para df_combined no Spark
spark_df_combined = spark.createDataFrame(df_combined)
spark_df_combined.createOrReplaceTempView("df_combined_view")

# Gerar o SQL para obter as informações detalhadas dos top clientes sem duplicidade
query = f"""
WITH RankedClients AS (
    SELECT 
        f.ClienteID, 
        c.AssinID, 
        c.EstadoID,
        f.ligacoes_callcenter, 
        f.Dias_de_atraso, 
        f.meses_ultima_interacao, 
        f.cancelou, 
        f.DataCancelamento,
        f.MotivoCancelamento, 
        f.Investimento,
        c.Idade, 
        c.sexo, 
        c.Assinatura, 
        c.TipoAssinatura, 
        c.TipoPlano, 
        c.DataAssinatura, 
        c.tempo_como_assin,
        a.assinatura AS assinatura_nome, 
        a.duracao_contrato, 
        a.TipoPlano AS plano_tipo, 
        a.Mensal, 
        a.ValorPlano,
        e.Estados, 
        e.UF,
        d.DataLigacao,
        f.proba_cancelamento,
        ROW_NUMBER() OVER (PARTITION BY f.ClienteID ORDER BY f.proba_cancelamento DESC) as row_num
    FROM df_combined_view f
    LEFT JOIN DimCliente c ON f.ClienteID = c.ClienteID
    LEFT JOIN DimAssinatura a ON c.AssinID = a.AssinID
    LEFT JOIN DimEstados e ON c.EstadoID = e.EstadoID
    LEFT JOIN DimDataCallCenter d ON f.ClienteID = d.ClienteID
    WHERE f.ClienteID IN ({','.join(map(str, top_clientes_ids))})
)
SELECT * FROM RankedClients WHERE row_num = 1
"""

# Executar a consulta e exibir os resultados
top_clientes_info = spark.sql(query)
top_clientes_info.show()

# Converter os resultados do Spark DataFrame para um Pandas DataFrame
top_clientes_info_pandas = top_clientes_info.toPandas()

# Estilizar a tabela usando Pandas
styled_table = top_clientes_info_pandas.style.set_table_styles(
    [{'selector': 'th', 'props': [('font-weight', 'bold'), ('background-color', '#f2f2f2')]}]
).set_properties(**{
    'background-color': '#ffffff',
    'color': 'black',
    'border-color': 'black',
    'border-width': '1px',
    'border-style': 'solid',
    'border-collapse': 'collapse',
}).set_caption('Top 10 Clientes com Maior Potencial de Cancelamento')

# Exibir a tabela estilizada
display(HTML(styled_table.render()))
```
![image](https://github.com/user-attachments/assets/0e384437-e4be-4b35-8008-00061aea1f7e)

[Home](https://github.com/jcbertucci/datawarehouse-datasets/wiki)

