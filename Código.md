# Explicação Detalhada: 
[código completo sem cortes](https://github.com/jcbertucci/datawarehouse-datasets/wiki/C%C3%B3digo-Completo)
## 1. Importações Necessárias:
### * Importação das bibliotecas necessárias para realizar a coleta e manipulação de dados.
```
import requests
import pandas as pd
from io import StringIO
from pyspark.sql import SparkSession
```
## 2. Coleta
### * Este bloco de código baixa e carrega os arquivos XLSX dos URLs fornecidos no GitHub. Ele usa a função baixar_arquivo_github para fazer isso e armazena os DataFrames resultantes em um dicionário chamado dataframes.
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

# Baixar e carregar os arquivos XLSX
dataframes = {
    "DimCliente": baixar_arquivo_github(url_dimcliente),
    "DimAssinatura": baixar_arquivo_github(url_dimassinatura),
    "DimDataCallCenter": baixar_arquivo_github(url_datacallcenter),
    "DimEstados": baixar_arquivo_github(url_dimestado),
    "FatoCancelamento": baixar_arquivo_github(url_fatocancelamento)
}
```
## 3.Modelagem
### A modelagem 
##### (Inclui a definição do esquema e o catálogo de dados, não mostrado aqui para brevidade)
Carga: 
### Iniciar sessão Spark, converter para Spark DataFrame e Criar Views Temporárias:
```
spark = SparkSession.builder.appName("DataWarehouseProject").getOrCreate()

for name, df in dataframes.items():
    if df is not None:
        df.columns = df.columns.str.strip()  # Remover espaços extras dos nomes das colunas
        spark_df = spark.createDataFrame(df)
        spark_df.createOrReplaceTempView(name)
    else:
        print(f"Erro ao carregar a tabela {name}")

```
#### > _Cada DataFrame do Pandas é convertido em um DataFrame do Spark._
#### >_Em seguida, é criada uma view temporária para cada DataFrame do Spark, permitindo consultas SQL sobre essas views._
```
spark.sql("SHOW TABLES").show()
```
## Análise:
### 5a. Qualidade de Dados
```for table_name in ["DimCliente", "DimEstado", "DimAssinatura", "DimDataCallCenter", "FatoCancelamento"]:
    df = spark.sql(f"SELECT * FROM {table_name}")
    print(f"Análise de qualidade de dados para a tabela {table_name}:")
    df.describe().show()
```