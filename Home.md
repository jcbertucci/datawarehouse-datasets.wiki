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
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/5ff4b664-45d3-49bb-8f42-bf56ffaf1dec)
## Relações e Cardinalidade
#### •	DimEstados (1) - (N) DimCliente: Cada estado pode ter múltiplos clientes.
#### •	DimCliente (1) - (N) DimAssinatura: Cada cliente pode ter múltiplas assinaturas.
#### •	DimCliente (1) - (N) DimDataCallCenter: Cada cliente pode fazer múltiplas ligações ao call center.
#### •	DimCliente (1) - (N) FatoCancelamento: Cada cliente pode ter múltiplos cancelamentos.
#### •	DimAssinatura (1) - (N) FatoCancelamento: Cada assinatura pode ter múltiplos cancelamentos.
 

## Catálogo de Dados (clique no link para ver a tabela com catálogo)
[Catalogo_de_Dados](https://github.com/jcbertucci/datawarehouse-datasets/blob/f4c826e56571f7da708ed60928f18bd9f689c031/Cat%C3%A1logo%20Churn.xlsx)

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
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/a27d194d-a6db-4617-899e-fb4ce89f2682)
```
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
```