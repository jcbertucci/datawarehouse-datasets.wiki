# Explicação Detalhada: 
[código completo sem cortes](https://github.com/jcbertucci/datawarehouse-datasets/wiki/C%C3%B3digo-Completo)
## 1. Tratamento de ambiente e Importações Necessárias:
### * Importação das bibliotecas necessárias para projeto.
```
!pip install openpyxl
import requests
import pandas as pd
from io import BytesIO
from pyspark.sql import SparkSession
from pyspark.sql.functions import col
import plotly.express as px

```
## 2. Coleta
### * Este bloco baixa e carrega os arquivos XLSX dos URLs fornecidos no GitHub com a função "baixar_arquivo_github" e armazena os DataFrames resultantes em "dataframes".
```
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
```
## 3.Joi
### No tratamento fiz o join entre as tabelas Dimensão e Fato, conforme modelagem definida.
```

```
## 3.Modelagem
[Modelagem](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Modelagem;-Relacionamentos-e-Cat%C3%A1logo.)
### A modelagem 
##### (Inclui a definição do esquema e o catálogo de dados, não mostrado aqui para brevidade)
Carga: 
### Iniciar sessão Spark, converter para Spark DataFrame e Criar Views Temporárias:
```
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
```
## Análise:
### 5a. Qualidade de Dados
```# Passo 5: Análise
# 5a. Qualidade de Dados
# Analisar a qualidade dos dados
for table_name in ["DimCliente", "DimEstado", "DimAssinatura", "DimDataCallCenter", "FatoCancelamento"]:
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