# MVP - Engenharia de Dados 
## Análise de Churn de Clientes

## OBJETIVO: Identificar os fatores que influenciam o churn e prever quais clientes têm maior probabilidade de cancelar suas assinaturas.

Nesta documentação você poderá navegar detalhadamente no pipeline executado bem como terá acesso ao código sem cortes.<br>

O Pipeline possui: COLETA, MODELAGEM, CARGA E ANÁLISE.<br>

Foi utilizado o Databricks versão community para executar o código e montar o pipeline.

#### Perguntas:
>As análises, respostas e soluções seguem em cada resposta respectiva.
#### A) Quais características dos clientes estão mais associadas ao cancelamento?
[Resposta: 1](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-1)
#### B) As ligações ao call center tem relação com churn?
[Resposta: 2](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-2)
#### C) Quais Estados estão mais associados ao churn?
[Resposta: 3](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-3)
#### D) Os motivos de cancelamento estão relacionados ao churn?
[Resposta: 4](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-4)

### 2. Base de Dados:
#### A base de dados definida possui 5 tabelas, (1) Fato e (4) de Dimensão e foram todas alocadas no GitHub:

```https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimCliente.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimAssinatura.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimDataCallCenter.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimEstados.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/Fato_Cancelamento.xlsx
```
### 3. Modelagem, Relacionamentos e Catálogo:
[Modelagem](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Modelagem,-Relacionamentos-e-Cat%C3%A1logo)
 
Análise descritiva para entender a distribuição das variáveis (idade, sexo, tempo como cliente, etc.).
Análise de correlação para identificar relações entre variáveis.
Construção de um modelo preditivo (e.g., regressão logística) para prever o cancelamento.

#Pipeline feito com Databricks Community com método Spark
### 4. ETL - código comentado
[Cod_Comentado](https://github.com/jcbertucci/datawarehouse-datasets/wiki/C%C3%B3digo-Comentado)

