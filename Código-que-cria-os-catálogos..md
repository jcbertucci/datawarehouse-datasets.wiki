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