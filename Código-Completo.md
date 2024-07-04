```
import requests
import pandas as pd
from io import BytesIO
from pyspark.sql import SparkSession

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

# Passo 3: Modelagem
# (Inclui a definição do esquema e o catálogo de dados, não mostrado aqui para brevidade)

# Passo 4: Carga
# Converter para Spark DataFrame e criar views temporárias
for name, df in dataframes.items():
    if df is not None:
        df.columns = df.columns.str.strip()  # Remover espaços extras dos nomes das colunas
        spark_df = spark.createDataFrame(df)
        spark_df.createOrReplaceTempView(name)
    else:
        print(f"Erro ao carregar a tabela {name}")

# Exibir as tabelas carregadas
spark.sql("SHOW TABLES").show()

# Passo 5: Análise
# 5a. Qualidade de Dados
# Analisar a qualidade dos dados
for table_name in ["DimCliente", "DimEstado", "DimAssinatura", "DimDataCallCenter", "FatoCancelamento"]:
    df = spark.sql(f"SELECT * FROM {table_name}")
    print(f"Análise de qualidade de dados para a tabela {table_name}:")
    df.describe().show()

# 5b. Solução do Problema
# Responder às perguntas elencadas
# Questão 1: Quais características dos clientes estão mais associadas ao churn?
df_combined_spark = spark.sql("""
    SELECT 
        f.*,
        c.Idade, c.sexo, c.UF, c.Assinatura, c.`Tipo Assinatura`, c.`Tipo de Plano`, c.AssinID, c.`Data Assinatura`, c.tempo_como_assin,
        a.assinatura AS assinatura_nome, a.duracao_contrato, a.`tipo de plano` AS plano_tipo, a.`Mensal`, a.`Valor Plano` AS ValorPlano,
        e.Estados, e.Siglas,
        d.DataLigacao
    FROM FatoCancelamento f
    LEFT JOIN DimCliente c ON f.ClienteID = c.ClienteID
    LEFT JOIN DimAssinatura a ON c.AssinID = a.AssinID
    LEFT JOIN DimEstado e ON c.EstadoID = e.EstadoID
    LEFT JOIN DimDataCallCenter d ON f.ClienteID = d.ClienteID
""")

# Converta o DataFrame do Spark para Pandas
df_combined_pandas = df_combined_spark.toPandas()

# Importação de biblioteca para visualização
import plotly.express as px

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