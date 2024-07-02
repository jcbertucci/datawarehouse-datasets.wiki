#MVP 2 - Disciplina: Sprint: Engenharia de Dados (40530010057_20240_01)
##JOSÉ BERTUCCI
###Análise de Churn de Clientes
###Para realizar a análise de churn de clientes vou usar uma tabela Clientes, adquirida em um curso online que fiz, a tabela era compacta, dividi ela em Fato e Dimensão e criei novos atributos, como também novas tabelas para obter um conjunto de dados que pode ser atualizado e que me dê uma análise temporal; criei as tabelas: DataCallCenter (tabela Dimensão que agrupa as data de ligação do cliente ao Call Center), DimTempo, para poder realizar análises temporais e criei a ideia de tabela DimCidades que será a lista atualizada de cidades permitidas (imagine uma empresa Brasileira que pretende se expandir Internacionalmente e essas cidades podem mudar com o tempo).
###As tabelas são divididas seguindo o modelo de Star Schema (Esquema Estrela), donde teremos:  Dimensão Cidades (
