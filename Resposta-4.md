# 4.Os motivos de cancelamento estão relacionados ao churn?
Código usado para obter a análise:
```
df_motivo_cancelamento = df_combined['MotivoCancelamento'].value_counts().reset_index()
df_motivo_cancelamento.columns = ['MotivoCancelamento', 'NumeroCancelamentos']
fig_motivo = px.bar(df_motivo_cancelamento, x='MotivoCancelamento', y='NumeroCancelamentos', title='Motivos de Cancelamento')
fig_motivo.show()

```
Print do resultado:
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/d37c7469-23a2-49e0-8e31-120dcc696889)
### Resposta:
#### O gráfico mostra que os principais motivos de cancelamento são variados, com "Outro", "Muito Caro" e "Insatisfação" sendo os mais frequentes. Para reduzir o churn, é necessário abordar essas áreas específicas através de uma melhor compreensão dos motivos "Outro", revisão de preços, melhoria da satisfação do cliente e implementação de programas de fidelidade. A coleta contínua de feedback e a ação proativa sobre as preocupações dos clientes são essenciais para melhorar a retenção a longo prazo.<br>
### Análises:

Eixo Y (NumeroCancelamentos): Representa o número de cancelamentos.<br>
Eixo X (MotivoCancelamento): Representa os motivos declarados pelos clientes para o cancelamento do serviço.<br>
#### Observações:
Motivo "Outro":
> Este é o motivo mais frequente, com mais de 200.000 cancelamentos. A categoria "Outro" é bastante ampla e pode incluir uma variedade de razões não especificadas ou menos comuns.<br>
Motivo "Muito Caro": Também representa mais de 200.000 cancelamentos. O custo é claramente uma preocupação significativa para os clientes.<br>
Motivo "Insatisfação": Este motivo está em um patamar similar aos outros dois, com mais de 200.000 cancelamentos, indicando que muitos clientes estão insatisfeitos com algum aspecto do serviço.<br>
### Insights e Recomendações:
Detalhamento dos Motivos:

#### Categoria "Outro": É crucial entender melhor o que está incluído nesta categoria. Uma análise qualitativa adicional, como revisar feedbacks de clientes ou realizar entrevistas, pode ajudar a identificar submotivos específicos dentro desta categoria ampla.
Análise de Texto: Se houver dados textuais disponíveis (como comentários ou descrições fornecidas pelos clientes), a utilização de técnicas de processamento de linguagem natural (NLP) pode ajudar a categorizar melhor os motivos de cancelamento atualmente classificados como "Outro".
#### Preço:
> Revisão de Preços: A alta frequência de cancelamentos devido ao preço indica que uma revisão da estrutura de preços pode ser necessária. Considerar a implementação de diferentes planos de preços ou descontos para clientes de longa data pode ajudar a reter mais clientes.
#### Ofertas e Promoções: 
> Desenvolver campanhas de marketing que ofereçam valor adicional ou descontos temporários pode ajudar a aliviar a percepção de que o serviço é muito caro.
#### Satisfação do Cliente:
> Melhoria do Serviço: A insatisfação é um motivo significativo para o churn. Realizar pesquisas de satisfação regulares para identificar áreas problemáticas e agir rapidamente para resolvê-las pode melhorar a retenção.
#### Qualidade do Atendimento ao Cliente: 
> Investir no treinamento e na capacitação da equipe de atendimento ao cliente para garantir que eles possam resolver problemas de forma eficiente e eficaz.
#### Programa de Fidelidade:
> Benefícios para Clientes Fiéis: Desenvolver um programa de fidelidade que ofereça benefícios tangíveis para clientes de longa data pode ajudar a reduzir o churn, especialmente entre aqueles que consideram o serviço muito caro ou estão insatisfeitos.
#### Feedback Contínuo:
> Engajamento com o Cliente: Estabelecer canais de feedback contínuos para que os clientes possam expressar suas preocupações antes de decidirem cancelar. Isso pode incluir pesquisas de saída, e-mails de acompanhamento após interações com o atendimento ao cliente e fóruns de discussão.

[Home](https://github.com/jcbertucci/datawarehouse-datasets/wiki)