# Análise de Churn de Clientes
### 1. Problema: Identificar os fatores que influenciam o cancelamento de assinaturas e prever quais clientes têm maior probabilidade de cancelar suas assinaturas.
#### Perguntas:
#### A) Quais características dos clientes estão mais associadas ao cancelamento?
#### B) Como o comportamento de uso influencia o cancelamento?
#### C) Qual é a relação entre o tempo como cliente e a probabilidade de cancelamento?
#### D) Como diferentes tipos de assinatura e durações de contrato afetam o cancelamento?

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
DimEstados
    |
    | 1:N
    |
DimCliente
  /     |     \
 /      |      \
/       |       \
1:N    1:N     1:N
DimAssinatura  FatoCancelamento
                  |
                  | N:1
                  |
           DimDataCallCenter

![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/77fe2b8a-a73b-40df-bc87-702720fe5a54)

## Relações e Cardinalidade
#### •	DimEstados (1) - (N) DimCliente: Cada estado pode ter múltiplos clientes.
#### •	DimCliente (1) - (N) DimAssinatura: Cada cliente pode ter múltiplas assinaturas.
#### •	DimCliente (1) - (N) DimDataCallCenter: Cada cliente pode fazer múltiplas ligações ao call center.
#### •	DimCliente (1) - (N) FatoCancelamento: Cada cliente pode ter múltiplos cancelamentos.
#### •	DimAssinatura (1) - (N) FatoCancelamento: Cada assinatura pode ter múltiplos cancelamentos.
 

## Catálogo de Dados
### Visão Macro das Tabelas(detalhada no catálogo)
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/be7ef0cb-66d2-46c7-bf43-d4caf815a514)
[Catalogo](https://github.com/jcbertucci/datawarehouse-datasets/blob/main/Cat%C3%A1logo%20Churn.xlsx)
<br>
[Cod_catalogo](https://github.com/jcbertucci/datawarehouse-datasets/wiki/C%C3%B3digo-que-cria-os-cat%C3%A1logos.)
#### Tabela Fato (FatoCancelamento)
**Descrição:** Contém as medidas e referências às dimensões, relacionadas aos cancelamentos de clientes.

| Atributo               | Descrição                               |
|------------------------|-----------------------------------------|
| ClienteID              | Identificador único do cliente          |
| ligacoes_callcenter    | Número de ligações ao call center       |
| Dias de atraso         | Número de dias de atraso                |
| meses_ultima_interacao | Meses desde a última interação          |
| cancelou               | Indicador de cancelamento (Booleano)    |
| Data Cancelamento      | Data do cancelamento                    |
| Motivo Cancelamento    | Motivo do cancelamento                  |
| Investimento           | Investimento total                      |

### Tabela Dimensão (DimCliente)
**Descrição:** Contém informações detalhadas sobre os clientes.

| Atributo           | Descrição                                         |
|--------------------|---------------------------------------------------|
| ClienteID          | Identificador único do cliente                    |
| Idade              | Idade do cliente                                  |
| sexo               | Sexo do cliente                                   |
| UF                 | Unidade Federativa do cliente                     |
| EstadoID           | Identificador do estado do cliente                |
| Assinatura         | Tipo de assinatura do cliente                     |
| Tipo Assinatura    | Frequência de cobrança da assinatura              |
| Tipo de Plano      | Tipo de plano                                     |
| PlanoID            | Identificador do plano                            |
| Data Assinatura    | Data da assinatura                                |
| tempo_como_assin   | Tempo como assinante em meses                     |

### Tabela Dimensão (DimAssinatura)
**Descrição:** Contém detalhes sobre as assinaturas dos clientes.

| Atributo           | Descrição                       |
|--------------------|---------------------------------|
| AssinID            | Identificador único da assinatura|
| assinatura         | Nome da assinatura              |
| duracao_contrato   | Duração do contrato             |
| tipo de plano      | Tipo de plano                   |
| Mensal             | Valor mensal do plano           |
| Valor Plano        | Valor total do plano            |

### Tabela Dimensão (DimEstados)
**Descrição:** Contém informações sobre os estados.

| Atributo           | Descrição               |
|--------------------|-------------------------|
| EstadoID           | Identificador único do estado |
| Estados            | Nome do estado          |
| Siglas             | Sigla do estado         |

### Tabela Dimensão (DimDataCallCenter)
**Descrição:** Contém informações sobre as ligações ao call center.

| Atributo           | Descrição                         |
|--------------------|-----------------------------------|
| ClienteID          | Identificador único do cliente    |
| DataLigacao        | Data da ligação ao call center    |

[Catalogo](https://github.com/jcbertucci/datawarehouse-datasets/wiki/C%C3%B3digo-que-cria-os-cat%C3%A1logos.)           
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

