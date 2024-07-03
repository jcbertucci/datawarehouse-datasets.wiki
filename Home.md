# MVP 2 - Disciplina: Sprint: Engenharia de Dados (40530010057_20240_01)JOSÉ BERTUCC
## Análise de Churn de Clientes
### 1. Problema: Identificar os fatores que influenciam o cancelamento de assinaturas e prever quais clientes têm maior probabilidade de cancelar suas assinaturas.
### Perguntas:
#### Quais características dos clientes estão mais associadas ao cancelamento?
#### Como o comportamento de uso influencia o cancelamento?
#### Qual é a relação entre o tempo como cliente e a probabilidade de cancelamento?
#### Como diferentes tipos de assinatura e durações de contrato afetam o cancelamento?

### 2. Base de Dados:
#### A base de dados definida possui 5 tabelas, (1) Fato e (4) Dimensão e foram todas carregadas no GitHub:

```https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimCliente.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimAssinatura.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimDataCallCenter.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimEstados.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/Fato_Cancelamento.xlsx
```
### 3. Modelagem, Relacionamentos e Catálogo:
## Diagrama de Modelagem 
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/77fe2b8a-a73b-40df-bc87-702720fe5a54)

## Relações e Cardinalidade
#### •	DimEstados (1) - (N) DimCliente: Cada estado pode ter múltiplos clientes.
#### •	DimCliente (1) - (N) DimAssinatura: Cada cliente pode ter múltiplas assinaturas.
#### •	DimCliente (1) - (N) DimDataCallCenter: Cada cliente pode fazer múltiplas ligações ao call center.
#### •	DimCliente (1) - (N) FatoCancelamento: Cada cliente pode ter múltiplos cancelamentos.
#### •	DimAssinatura (1) - (N) FatoCancelamento: Cada assinatura pode ter múltiplos cancelamentos.
 

## Catálogo de Dados (clique no link para ver a tabela com catálogo)
[Catalogo_de_Dados](https://github.com/jcbertucci/datawarehouse-datasets/blob/f4c826e56571f7da708ed60928f18bd9f689c031/Cat%C3%A1logo%20Churn.xlsx)
```
import pandas as pd

# Criar dataframes para cada tabela com o catálogo de dados
dim_cliente_catalogo = pd.DataFrame({
    "Campo": ["ClienteID", "Idade", "sexo", "UF", "EstadoID", "Assinatura", "Tipo Assinatura", "Tipo de Plano", "PlanoID", "Data Assinatura", "tempo_como_assin"],
    "Tipo de Dados": ["INT", "INT", "STRING", "STRING", "INT", "STRING", "STRING", "STRING", "INT", "DATE", "INT"],
    "Descrição": ["Identificador único do cliente", "Idade do cliente", "Sexo do cliente", "Unidade Federativa do cliente", "Identificador do estado do cliente", "Tipo de assinatura do cliente", "Frequência de cobrança da assinatura", "Tipo de plano", "Identificador do plano", "Data da assinatura", "Tempo como assinante em meses"],
    "Valor Mínimo": [1, 0, "N/A", "N/A", 1, "N/A", "N/A", "N/A", 1, "'01-01-1900'", 0],
    "Valor Máximo": [999999, 120, "N/A", "N/A", 27, "N/A", "N/A", "N/A", 9999, "'31-12-9999'", 999],
    "Domínios": ["N/A", "N/A", "Male, Female", "N/A", "N/A", "Basic, Standard, Premium", "Monthly, Quarterly, Annual", "BasicMonthly, StandardQuarterly, PremiumAnnual", "N/A"]
})

dim_assinatura_catalogo = pd.DataFrame({
    "Campo": ["AssinID", "assinatura", "duracao_contrato", "tipo de plano", "Mensal", "Valor Plano"],
    "Tipo de Dados": ["INT", "STRING", "STRING", "STRING", "CURRENCY", "CURRENCY"],
    "Descrição": ["Identificador único da assinatura", "Nome da assinatura", "Duração do contrato", "Tipo de plano", "Valor mensal do plano", "Valor total do plano"],
    "Valor Mínimo": [1, "N/A", "N/A", "N/A", 0.00, 0.00],
    "Valor Máximo": [999999, "N/A", "N/A", "N/A", 9999.99, 99999.99],
    "Domínios": ["N/A", "Basic, Standard, Premium", "Monthly, Quarterly, Annual", "BasicMonthly, StandardQuarterly, PremiumAnnual", "N/A", "N/A"]
})

dim_estados_catalogo = pd.DataFrame({
    "Campo": ["EstadoID", "Estados", "Siglas"],
    "Tipo de Dados": ["INT", "STRING", "STRING"],
    "Descrição": ["Identificador único do estado", "Nome do estado", "Sigla do estado"],
    "Valor Mínimo": [1, "N/A", "N/A"],
    "Valor Máximo": [27, "N/A", "N/A"],
    "Domínios": ["N/A", "N/A", "N/A"]
})

dim_datacallcenter_catalogo = pd.DataFrame({
    "Campo": ["ClienteID", "DataLigacao"],
    "Tipo de Dados": ["INT", "DATE"],
    "Descrição": ["Identificador único do cliente", "Data da ligação ao call center"],
    "Valor Mínimo": [1, "'01-01-1900'"],
    "Valor Máximo": [999999, "'31-12-9999'"],
    "Domínios": ["N/A", "N/A"]
})

fato_cancelamento_catalogo = pd.DataFrame({
    "Campo": ["ClienteID", "ligacoes_callcenter", "Dias de atraso", "meses_ultima_interacao", "cancelou", "Data Cancelamento", "Motivo Cancelamento", "Investimento"],
    "Tipo de Dados": ["INT", "INT", "INT", "INT", "BOOLEAN", "DATE", "STRING", "CURRENCY"],
    "Descrição": ["Identificador único do cliente", "Número de ligações ao call center", "Número de dias de atraso", "Meses desde a última interação", "Indicador de cancelamento", "Data do cancelamento", "Motivo do cancelamento", "Investimento total"],
    "Valor Mínimo": [1, 0, 0, 0, 0, "'01-01-1900'", "N/A", 0.00],
    "Valor Máximo": [999999, 9999, 365, 120, 1, "'31-12-9999'", "Vários Motivos", 999999.99],
    "Domínios": ["N/A", "N/A", "N/A", "N/A", "N/A", "N/A", "N/A", "N/A"]
})

# Salvar os dataframes em arquivos Excel
dim_cliente_catalogo.to_excel("C:/Users/josec/Downloads/MVP/Mvp2/catalogo_dimcliente.xlsx", index=False)
dim_assinatura_catalogo.to_excel("C:/Users/josec/Downloads/MVP/Mvp2/catalogo_dimassinatura.xlsx", index=False)
dim_estados_catalogo.to_excel("C:/Users/josec/Downloads/MVP/Mvp2/catalogo_dimestados.xlsx", index=False)
dim_datacallcenter_catalogo.to_excel("C:/Users/josec/Downloads/MVP/Mvp2/catalogo_dimdatacallcenter.xlsx", index=False)
fato_cancelamento_catalogo.to_excel("C:/Users/josec/Downloads/MVP/Mvp2/catalogo_fatocancelamento.xlsx", index=False)

print("Catálogos salvos com sucesso na pasta especificada.")
```
### Visão Macro das Tabelas(detalhada no catálogo)
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/be7ef0cb-66d2-46c7-bf43-d4caf815a514)

### Tabelas Dimensão:

DimCliente: Contém informações sobre os clientes.
CustomerID
idade
sexo

DimAssinatura: Contém informações sobre as assinaturas.
assinatura
duracao_contrato

Tabela Fato (FatoCancelamento): Contém as medidas e referências às dimensões.
CustomerID
tempo_como_cliente
frequencia_uso
ligacoes_callcenter
dias_atraso
total_gasto
meses_ultima_interacao
cancelou

#Passo 2: Solução do Problema

Utilize bibliotecas Python ou SQL para responder às perguntas do objetivo.
Documente os resultados e discuta como eles solucionam o problema.
Exemplo de Análise:

Análise descritiva para entender a distribuição das variáveis (idade, sexo, tempo como cliente, etc.).
Análise de correlação para identificar relações entre variáveis.
Construção de um modelo preditivo (e.g., regressão logística) para prever o cancelamento.

#Pipeline feito com Databricks Community, de duas formas: uma, extraindo os arquivos do Github com Spark e outra, Salvando os arquivos diretos no DBFS, nas duas maneiras será demonstrada a criação dessas tabelas em ambiente de nuvem, o tratamento dela, um JOIN em SQL, e uma análise em Python para responder às perguntas.
Primeira forma: .spark
![video](https://github.com/jcbertucci/datawarehouse-datasets/issues/1#issue-2387444607)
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

# Inicializar sessão do Spark
spark = SparkSession.builder.appName("DataWarehouseProject").getOrCreate()

# URLs dos arquivos XLSX no GitHub
url_dimcliente = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimCliente.xlsx'
url_dimassinatura = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimAssinatura.xlsx'
url_dimdatacallcenter = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimDataCallCenter.xlsx'
url_dimestados = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimEstados.xlsx'
url_fatocancelamento = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/Fato_Cancelamento.xlsx'

# Baixar e carregar os arquivos XLSX
dataframes = {
    "DimCliente": baixar_arquivo_github(url_dimcliente),
    "DimAssinatura": baixar_arquivo_github(url_dimassinatura),
    "DimDataCallCenter": baixar_arquivo_github(url_dimdatacallcenter),
    "DimEstados": baixar_arquivo_github(url_dimestados),
    "FatoCancelamento": baixar_arquivo_github(url_fatocancelamento)
}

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
query = """
    SELECT 
        f.*,
        c.Idade, c.sexo, c.Assinatura, c.TipoAssinatura, c.AssinID, c.DataAssinatura, c.tempo_como_assin,
        a.duracao_contrato, a.TipoPlano, a.Mensal, a.ValorPlano,
        e.Estados, e.UF,
        d.DataLigacao
    FROM FatoCancelamento f
    LEFT JOIN DimCliente c ON f.ClienteID = c.ClienteID
    LEFT JOIN DimAssinatura a ON c.AssinID = a.AssinID
    LEFT JOIN DimEstados e ON c.EstadoID = e.EstadoID
    LEFT JOIN DimDataCallCenter d ON f.ClienteID = d.ClienteID
"""

# Executar a consulta SQL
df_combined_spark = spark.sql(query)

# Exibir as primeiras linhas do DataFrame resultante
df_combined_spark.show()
```

## Veja o vídeo abaixo
https://github.com/jcbertucci/datawarehouse-datasets/issues/1#issue-2387444607
## Veja o vídeo abaixo

<iframe width="560" height="315" src="https://github.com/jcbertucci/datawarehouse-datasets/issues/1#issue-2387444607" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

