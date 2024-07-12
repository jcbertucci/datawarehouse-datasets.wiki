# MVP - Engenharia de Dados 
## Análise de Churn de Clientes

## Objetivo
Identificar os fatores que influenciam o churn e prever quais clientes têm maior probabilidade de cancelar suas assinaturas.


### Nesta documentação você poderá navegar detalhadamente no pipeline,  terá acesso ao **Código Comentado**, ao  **Notebook** e **Código Completo**.<br>
 O Pipeline feito no **Databricks Community**.<br> Possui: COLETA, MODELAGEM, CARGA E ANÁLISE.<br>
***
### Veja o Notebook executado:  >>>> Clique no Link >>> [NOTEBOOK](https://databricks-prod-cloudfront.cloud.databricks.com/public/4027ec902e239c93eaaa8714f173bcfc/2119130910003572/3608314656485938/1632602246551414/latest.html)<br>
***
### No código você irá encontrar blocos com as seguintes funções: 

  1. Tratamento de ambiente e Importações Necessárias.
  2. Coleta.
  3. Esquema das tabelas.
  4. Análises de PK e FK.
  5. Distribuição de Valores Categóricos.
  6. Primeira Carga com Spark.
  7. Análise de Qualidade de Dados.
  8. JOINs.
  9. Carga Final.
  10. Análises de Cancelamento por Atributo, com display de percentual de cancelamento, com filtro e sem filtro.
  11. Análises Preditivas e ML
  12. Prever clientes com maior potencial de cancelamento usando o modelo de Árvore de Decisão
  13. Análise de Correlação (Resposta 1)
  14. Análise Temporal (Resposta 2)
  15. Análise de Distribuição de taxa de cancelamento (Resposta 1)
  16. Matriz de Confusão
  17. Curva ROC
  18. Top 10 clientes com maior probabilidade de cancelar
  19. 'SELECT' dos Top 10 Clientes



## Perguntas
 ( _As análises, respostas e soluções seguem em cada resposta respectiva._ )
### A) Quais características dos clientes estão mais associadas ao cancelamento?
[Resposta: 1](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-1)
### B) As ligações ao call center tem relação com churn?
[Resposta: 2](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-2)
### C) Quais Estados estão mais associados ao churn?
[Resposta: 3](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-3)
### D) Qual a relação entre os motivos de cancelamento e o churn?
[Resposta: 4](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Resposta-4)

## Base de Dados:
#### A base de dados definida possui 5 tabelas, (1) Fato e (4) de Dimensão e foram todas alocadas no GitHub:

```https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimCliente.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimAssinatura.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimDataCallCenter.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimEstados.xlsx
 https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/Fato_Cancelamento.xlsx
```
## Modelagem, Relacionamentos e Catálogo:
[Modelagem](https://github.com/jcbertucci/datawarehouse-datasets/wiki/Modelagem,-Relacionamentos-e-Cat%C3%A1logo)
 
## ETL - código comentado
[Cod_Comentado](https://github.com/jcbertucci/datawarehouse-datasets/wiki/C%C3%B3digo-Comentado)

