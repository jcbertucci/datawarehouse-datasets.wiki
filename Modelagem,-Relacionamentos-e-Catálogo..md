## Diagrama de Modelagem 
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/855d671d-b947-4f78-8c33-7490241d2916)

## Relações e Cardinalidade
#### •	DimEstados (1) - (N) DimCliente: Cada estado pode ter múltiplos clientes.
#### •	DimCliente (1) - (N) DimAssinatura: Cada cliente pode ter múltiplas assinaturas.
#### •	DimCliente (1) - (N) DimDataCallCenter: Cada cliente pode fazer múltiplas ligações ao call center.
#### •	DimCliente (1) - (N) FatoCancelamento: Cada cliente pode ter múltiplos cancelamentos.

## Catálogo de Dados
### Visão Macro das Tabelas(detalhada no catálogo)
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/44ff50aa-9471-47cf-a395-8fd2e8c2e8ac)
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
| Investimento           | Investimento total                      |
| Motivo Cancelamento    | Motivo do cancelamento                  |
### Tabela Dimensão (DimCliente)
**Descrição:** Contém informações detalhadas sobre os clientes.

| Atributo           | Descrição                                         |
|--------------------|---------------------------------------------------|
| ClienteID          | Identificador único do cliente                    |
| AssinID            | Identificador do plano                            |
| Idade              | Idade do cliente                                  |
| sexo               | Sexo do cliente                                   |
| EstadoID           | Identificador do estado do cliente                |
| Assinatura         | Tipo de assinatura do cliente                     |
| Tipo Assinatura    | Frequência de cobrança da assinatura              |
| Tipo de Plano      | Tipo de plano                                     |
| Data Assinatura    | Data da assinatura                                |
| tempo_como_assin   | Tempo como assinante em meses                     |
| CPF                | Identificador de CPF por cliente                  |
| Nome               | Nome do Cliente                                   |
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


