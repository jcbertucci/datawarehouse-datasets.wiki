# MVP 2 - Disciplina: Sprint: Engenharia de Dados (40530010057_20240_01)JOSÉ BERTUCC
## Análise de Churn de Clientes
### 1. Problema: Identificar os fatores que influenciam o cancelamento de assinaturas e prever quais clientes têm maior probabilidade de cancelar suas assinaturas.
### Perguntas:
#### Quais características dos clientes estão mais associadas ao cancelamento?
#### Como o comportamento de uso influencia o cancelamento?
#### Qual é a relação entre o tempo como cliente e a probabilidade de cancelamento?
#### Como diferentes tipos de assinatura e durações de contrato afetam o cancelamento?

### Escolha da Base de Dados
#### A base de dados definida é fictícia foi alterada de uma tabela para 5 tabelas Fato e Dimensão e foram todas carregadas no GitHub:

```url_dimcliente = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimCliente.xlsx'
url_dimassinatura = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimAssinatura.xlsx'
url_dimdatacallcenter = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimDataCallCenter.xlsx'
url_dimestados = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/DimEstados.xlsx'
url_fatocancelamento = 'https://raw.githubusercontent.com/jcbertucci/datawarehouse-datasets/main/Fato_Cancelamento.xlsx' ````