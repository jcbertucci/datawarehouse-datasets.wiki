```!pip install openpyxl
!pip install -U kaleido
!pip install plotly
!pip install git+https://github.com/plotly/Kaleido.git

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

# Verificar e criar diretório /mnt/data/ se necessário
path = "/mnt/data/"
if not os.path.exists(path):
    os.makedirs(path)
    print(f"Criando diretório {path}")
else:
    print(f"O diretório {path} já existe.")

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

# Passo 2: Coleta
# Baixar e carregar os arquivos XLSX
dataframes = {
    "DimCliente": baixar_arquivo_github(url_dimcliente),
    "DimAssinatura": baixar_arquivo_github(url_dimassinatura),
    "DimDataCallCenter": baixar_arquivo_github(url_datacallcenter),
    "DimEstados": baixar_arquivo_github(url_dimestado),
    "FatoCancelamento": baixar_arquivo_github(url_fatocancelamento)
}

# Inicializar sessão do Spark
spark = SparkSession.builder.appName("DataWarehouseProject").getOrCreate()

# Passo 4: Carga
# Converter para Spark DataFrame e criar views temporárias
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
# Carregar os dados da tabela combinada para análise em pandas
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

# Salvar os dados combinados em um destino final
df_combined.write.mode("overwrite").parquet("/mnt/data/final_combined_data.parquet")

# Convertendo para pandas DataFrame para análise
df_combined = df_combined.toPandas()
display(df_combined['cancelou'].value_counts(normalize='true'))
print("\n" + "-"*50 + "\n")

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


# Questão 1: Quais características dos clientes estão mais associadas ao churn?
atributos = ["Idade", "sexo", "tempo_como_assin", "ligacoes_callcenter", "Dias_de_atraso", "TipoAssinatura", "Investimento"]
for atributo in atributos:
    grafico = px.histogram(df_combined_pandas, x=atributo, color='cancelou', title=f'Histograma de {atributo} por Churn')
    grafico.show()

# Questão 2: Análise temporal de ligações ao call center por cliente e relação com churn
df_combined_pandas['cancelou'] = df_combined_pandas['cancelou'].astype(str)  # Converter a coluna 'cancelou' para string
temporal_analysis = df_combined_pandas.groupby(['ClienteID', 'DataLigacao', 'cancelou']).size().reset_index(name='counts')
temporal_grafico = px.line(temporal_analysis, x='DataLigacao', y='counts', color='cancelou', title='Análise Temporal de Ligações ao Call Center por Cliente e Churn')
temporal_grafico.show()

# Questão 3: Análise de churn por estado
churn_by_state = df_combined_pandas.groupby('Estados')['cancelou'].value_counts(normalize=True).unstack().fillna(0)
churn_by_state.plot(kind='bar', stacked=True, title='Análise de Churn por Estado')

# Questão 4: Como o comportamento de compra influencia o churn?
purchase_behavior_analysis = df_combined_pandas.groupby('TipoAssinatura')['cancelou'].value_counts(normalize=True).unstack().fillna(0)
purchase_behavior_analysis.plot(kind='bar', stacked=True, title='Análise de Comportamento de Compra e Churn')

# Questão 5: Quais ações podem ser tomadas para reduzir o churn?
# Análise de ações possíveis com base nos dados coletados
actions_to_reduce_churn = df_combined_pandas[df_combined_pandas['cancelou'] == '1'].groupby('MotivoCancelamento').size().reset_index(name='counts')
actions_to_reduce_churn = actions_to_reduce_churn.sort_values(by='counts', ascending=False)
px.bar(actions_to_reduce_churn, x='MotivoCancelamento', y='counts', title='Motivos de Cancelamento e Ações para Reduzir Churn').show()
```