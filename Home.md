# Análise de Churn de Clientes
## Foram realizadas análises gerais e específicas incluindo "insights" para resolução.<br>
As análises e insights seguem em cada resposta respectiva.
Para responder a primeira pergunta usei a análise de correlação somada a uma análise do histograma de cancelamento por atributo.

### 1. Problema: Identificar os fatores que influenciam o churns e prever quais clientes têm maior probabilidade de cancelar suas assinaturas.
#### Perguntas:
#### A) Quais características dos clientes estão mais associadas ao cancelamento?
[resposta 1](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-1)
#### B) A Análise temporal de ligações ao call center por cliente tem relação com churn?
[resposta 2](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-2)
#### C) Quais Estados estão mais associados ao churn?
[resposta 3](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-3)
#### D) Os motivos de cancelamento estão relacionados ao churn?
[resposta 4](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-4)

### 2. Base de Dados:
#### A base de dados definida possui 5 tabelas, (1) Fato e (4) Dimensão e foram todas carregadas no GitHub:

```https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimCliente.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimAssinatura.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimDataCallCenter.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimEstados.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/Fato_Cancelamento.xlsx
```
### 3. Modelagem, Relacionamentos e Catálogo:
[Modelagem](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Modelagem,-Relacionamentos-e-Cat%C3%A1logo.)
 
Análise descritiva para entender a distribuição das variáveis (idade, sexo, tempo como cliente, etc.).
Análise de correlação para identificar relações entre variáveis.
Construção de um modelo preditivo (e.g., regressão logística) para prever o cancelamento.

#Pipeline feito com Databricks Community com método Spark
### 4. ETL - código comentado
[ETL_cod](https://github.com/jcbertucci/datawarehouse-datasets/wiki/C%C3%B3digo)

