## Diagrama de Modelagem 
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/855d671d-b947-4f78-8c33-7490241d2916)

Para realizar a análise de churn de clientes, vamos usar um conjunto de tabelas fato e dimensão, seguindo o modelo de Star Schema. Iremos incluir os valores máximos e mínimos permitidos para cada campo e os domínios, para garantir a integridade e qualidade dos dados e conforme solicitado no projeto.

## Relações e Cardinalidade
#### •	DimEstados (1) - (N) DimCliente: Cada estado pode ter múltiplos clientes.
#### •	DimCliente (1) - (N) DimAssinatura: Cada cliente pode ter múltiplas assinaturas.
#### •	DimCliente (1) - (N) DimDataCallCenter: Cada cliente pode fazer múltiplas ligações ao call center.
#### •	DimCliente (1) - (N) FatoCancelamento: Cada cliente pode ter múltiplos cancelamentos.

## Catálogo de Dados
### Visão Macro das Tabelas
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/44ff50aa-9471-47cf-a395-8fd2e8c2e8ac)
### Catálogo:
#### Tabela Fato (FatoCancelamento)
**Descrição:** Contém as medidas e referências às dimensões, relacionadas aos cancelamentos de clientes.

| Campo                   | Tipo de Dados | Descrição                      | Valor Mínimo | Valor Máximo | Domínios       |
|-------------------------|---------------|--------------------------------|--------------|--------------|----------------|
| ClienteID               | INT           | Identificador único do cliente | 1            | 999999       | N/A            |
| ligacoes_callcenter     | INT           | Número de ligações ao call center | 0         | 9999         | N/A            |
| Dias_de_atraso          | INT           | Número de dias de atraso       | 0            | 365          | N/A            |
| meses_ultima_interacao  | INT           | Meses desde a última interação | 0            | 120          | N/A            |
| cancelou                | BOOLEAN       | Indicador de cancelamento      | 0            | 1            | N/A            |
| DataCancelamento        | DATE          | Data do cancelamento           | '01-01-1900' | '31-12-9999' | N/A            |
| Motivo Cancelamento     | STRING        | Motivo do cancelamento         | N/A          | N/A          | Vários Motivos |
| Investimento            | CURRENCY      | Investimento total             | 0            | 999999,99    | N/A            |

Esquema da tabela FatoCancelamento:
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/c7a2ea7a-cfe7-4ab9-8e4a-ed26e2cc125b)


## Tabelas Dimensão

### 1. Dimensão Cliente (DimCliente):
Esta tabela contém informações sobre os clientes.

| Campo              | Tipo de Dados | Descrição                               | Valor Mínimo  | Valor Máximo  | Domínios                                                                                         |
|--------------------|---------------|-----------------------------------------|---------------|---------------|--------------------------------------------------------------------------------------------------|
| ClienteID          | INT           | Identificador único do cliente          | 1             | 999999        | N/A                                                                                              |
| Idade              | INT           | Idade do cliente                        | 0             | 120           | N/A                                                                                              |
| sexo               | STRING        | Sexo do cliente                         | N/A           | N/A           | Male, Female                                                                                     |
| EstadoID           | INT           | Identificador do estado do cliente      | 1             | 27            | N/A                                                                                              |
| Assinatura         | STRING        | Tipo de assinatura do cliente           | N/A           | N/A           | Basic, Standard, Premium                                                                         |
| Tipo Assinatura    | STRING        | Frequência de cobrança da assinatura    | N/A           | N/A           | Monthly, Quarterly, Annual                                                                       |
| Tipo de Plano      | STRING        | Tipo de plano                           | N/A           | N/A           | BasicMonthly, BasicQuarterly, BasicAnnual, StandardMonthly, StandardQuarterly, StandardAnnual, PremiumMonthly, PremiumQuarterly, PremiumAnnual |
| AssinID            | INT           | Identificador do plano                  | 1             | 9999          | N/A                                                                                              |
| Data Assinatura    | DATE          | Data da assinatura                      | '01-01-1900'  | '31-12-9999'  | N/A                                                                                              |
| tempo_como_assin   | INT           | Tempo como assinante em meses           | 0             | 999           | N/A                                                                                              |
| CPF                | object        | Número de Cadastro de Pessoa Física (CPF)| 14            | 14            | ['xxx.xxx.xxx-xx']                                                                               |
| Nome               | object        | Nome completo do cliente                | 8             | 19            | N/A                                                                                              

![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/d963e858-44e6-4ba0-b926-d0d213d83e42)


### Tabela Dimensão (DimAssinatura)
**Descrição:** Contém detalhes sobre as assinaturas dos clientes.

| Campo             | Tipo de Dados | Descrição                           | Valor Mínimo | Valor Máximo | Domínios                                                                                          |
|-------------------|---------------|-------------------------------------|--------------|--------------|---------------------------------------------------------------------------------------------------|
| AssinID           | INT           | Identificador único da assinatura   | 1            | 999999       | N/A                                                                                               |
| assinatura        | STRING        | Nome da assinatura                  | N/A          | N/A          | Basic, Standard, Premium                                                                          |
| duracao_contrato  | STRING        | Duração do contrato                 | N/A          | N/A          | Monthly, Quarterly, Annual                                                                        |
| tipo de plano     | STRING        | Tipo de plano                       | N/A          | N/A          | BasicMonthly, BasicQuarterly, BasicAnnual, StandardMonthly, StandardQuarterly, StandardAnnual, PremiumMonthly, PremiumQuarterly, PremiumAnnual |
| Mensal            | CURRENCY      | Valor mensal do plano               | 0            | 9999,99      | N/A                                                                                               |
| Valor Plano       | CURRENCY      | Valor total do plano                | 0            | 99999,99     | N/A                                                                                               |

![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/8bba0b31-b1fb-4493-bc95-7e819f5a0845)


### Tabela Dimensão (DimEstados)
**Descrição:** Contém informações sobre os estados.


| Campo   | Tipo de Dados | Descrição                     | Valor Mínimo | Valor Máximo | Domínios |
|---------|---------------|-------------------------------|--------------|--------------|----------|
| EstadoID| INT           | Identificador único do estado | 1            | 27           | N/A      |
| Estados | STRING        | Nome do estado                | N/A          | N/A          | N/A      |
| UF  | STRING        | Sigla do estado               | N/A          | N/A          | N/A      |

![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/688ab50a-d139-4550-9fe2-2e6a9ee8c4c8)


### Tabela Dimensão (DimDataCallCenter)
**Descrição:** Contém informações sobre as ligações ao call center.

| Campo       | Tipo de Dados | Descrição                           | Valor Mínimo  | Valor Máximo  | Domínios |
|-------------|----------------|-------------------------------------|---------------|---------------|----------|
| ClienteID   | INT            | Identificador único do cliente      | 1             | 999999        | N/A      |
| DataLigacao | DATE           | Data da ligação ao call center      | '01-01-1900'  | '31-12-9999'  | N/A      |

![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/af357fb1-42b9-4161-8a38-43ea13cd3f07)

### Código que traz Análise do esquema das tabelas.
```
for name, df in dataframes.items():
    if df is not None:
        df.columns = df.columns.str.strip()  # Remover espaços extras dos nomes das colunas
        spark_df = spark.createDataFrame(df)
        spark_df.createOrReplaceTempView(name)
        print(f"Esquema da tabela {name}:")
        spark_df.printSchema()  # Imprimir o esquema da tabela
    else:
        print(f"Erro ao carregar a tabela {name}")

# Exibir as tabelas carregadas
spark.sql("SHOW TABLES").show()
```
[Home](https://github.com/jcbertucci/datawarehouse-datasets/wiki)