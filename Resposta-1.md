# Questão 1: Quais características dos clientes estão mais associadas ao churn?
## Análise de Correlação
Código usado para obter a análise:
```
correlation_matrix = df_combined.corr()
print(correlation_matrix['cancelou'].sort_values(ascending=False))
```
Print do resultado: <br>
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/e5ce716c-84f7-4ca7-bafc-24ae453e969b)


##  Análises 
###
**Mensal** (0.307043): A variável Mensal tem uma correlação positiva moderada com o cancelamento. Isso indica que um valor mais alto nas mensalidades está associado a uma maior probabilidade de churn. Para reduzir o churn, pode ser útil revisar as políticas de preços e considerar descontos ou pacotes que tornem o custo mais atrativo.

**Dias_de_atraso** (0.290169): A correlação positiva com Dias_de_atraso sugere que clientes que atrasam mais o pagamento têm uma maior probabilidade de cancelar. Programas de incentivo para pagamento pontual ou lembretes automáticos podem ajudar a reduzir atrasos e, consequentemente, o churn.

**Ligações_callcenter** (0.158025): Uma correlação positiva, embora baixa, com Ligações_callcenter indica que clientes que fazem mais ligações para o call center tendem a cancelar mais. Isso pode ser um sinal de insatisfação ou problemas não resolvidos. Melhorar a qualidade do atendimento ao cliente pode ajudar a mitigar esse risco.

**Investimento** (0.133299): A correlação positiva, embora baixa, com Investimento pode indicar que clientes que investem mais tendem a cancelar. É necessário investigar se há insatisfação com os retornos ou serviços oferecidos em troca desse investimento.

**Meses_ultima_interacao**(0.130550): Clientes que interagiram há mais tempo com a empresa têm uma ligeira tendência a cancelar. Estratégias para aumentar o engajamento regular, como newsletters, promoções ou feedbacks periódicos, podem ser úteis.

**Idade** (0.104011): A idade tem uma correlação positiva baixa com o cancelamento. Talvez clientes de certas faixas etárias tenham necessidades ou expectativas específicas que não estão sendo atendidas adequadamente.

**Tempo_como_assin** (0.075821): Clientes com maior tempo de assinatura têm uma leve tendência a cancelar. Isso pode ser indicativo de uma saturação com os serviços oferecidos, e estratégias de renovação de interesse ou valor agregado podem ser úteis

### Resposta:
#### As principais caraterísticas dos clientes que estão mais associadas ao churn, são: Mensal; Dias de Atraso; Ligações Call Center; Investimento; Meses ultima interação; Idade e Tempo como Assinante. 
Analisando um filtro com esses atributos, nas métricas identificadas com o histograma. Percebemos uma reversão de cancelamento de 66% para 24%. <br>
## **O que significa uma redução de 63% da Taxa de Cancelamento.**<br>
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/d19b5b26-816c-4e04-b0a1-783b54392210)

Filtro e análise feitos nesse bloco do código completo.
```
# Exibição da distribuição geral de cancelamento
print("Distribuição geral de cancelamento:")
df_combined = df_combined.toPandas()
display(df_combined['cancelou'].value_counts(normalize='true'))
print("\n" + "-"*50 + "\n")
df_combined = df_combined[df_combined['duracao_contrato']!= "Monthly"]
df_combined = df_combined[df_combined['Mensal']< 120]
df_combined = df_combined[df_combined['Investimento']< 1000]
df_combined = df_combined[df_combined['ligacoes_callcenter']< 5]
df_combined = df_combined[df_combined['Dias_de_atraso']<= 20]
df_combined = df_combined[df_combined['Idade']<= 50]
df_combined = df_combined[df_combined['meses_ultima_interacao']<= 15]
print("Distribuição de cancelamento após aplicar medidas:")
display(df_combined['cancelou'].value_counts(normalize='true'))
```
### Insights e Recomendações:
#### Revisar Preços: 
> Considere ajustar as políticas de preços ou oferecer descontos para reduzir o impacto das mensalidades altas no churn.<br>
#### Incentivar Pagamentos Pontuais: 
> Implementar programas de incentivo para pagamentos pontuais e enviar lembretes automáticos para evitar atrasos.<br>
#### Melhorar Atendimento ao Cliente: 
>  Investir em treinamento e melhoria dos processos do call center para resolver problemas mais rapidamente e aumentar a satisfação do cliente.<br>
#### Engajamento: 
> Desenvolver estratégias para aumentar o engajamento contínuo dos clientes, especialmente aqueles que não interagem há algum tempo.<br>
#### Analisar Investimento e Valor do Plano: 
> Investigar mais a fundo os motivos que levam clientes com maiores investimentos a cancelar e continuar oferecendo valor agregado para clientes de planos mais caros.

[Home](https://github.com/jcbertucci/datawarehouse-datasets/wiki)
