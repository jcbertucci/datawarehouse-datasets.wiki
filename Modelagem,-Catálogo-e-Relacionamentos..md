## Catálogo de Dados (clique no link para ver a tabela com catálogo)
[Catalogo_de_Dados](https://github.com/jcbertucci/datawarehouse-datasets/blob/f4c826e56571f7da708ed60928f18bd9f689c031/Cat%C3%A1logo%20Churn.xlsx)

## Diagrama de Modelagem 
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/5ff4b664-45d3-49bb-8f42-bf56ffaf1dec)

## Relações e Cardinalidade
### Relacionamento entre Tabelas
#### •	DimEstados (1) - (N) DimCliente: Cada estado pode ter múltiplos clientes.
#### •	DimCliente (1) - (N) DimAssinatura: Cada cliente pode ter múltiplas assinaturas.
#### •	DimCliente (1) - (N) DimDataCallCenter: Cada cliente pode fazer múltiplas ligações ao call center.
#### •	DimCliente (1) - (N) FatoCancelamento: Cada cliente pode ter múltiplos cancelamentos.
#### •	DimAssinatura (1) - (N) FatoCancelamento: Cada assinatura pode ter múltiplos cancelamentos.
 
## Visão Geral dos Atributos (detalhada no catálogo)
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/be7ef0cb-66d2-46c7-bf43-d4caf815a514)
