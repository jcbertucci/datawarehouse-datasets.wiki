# 2.A Análise temporal de ligações ao call center por cliente tem relação com churn?
Código usado para obter a análise:
```
df_combined['DataLigacao'] = pd.to_datetime(df_combined['DataLigacao'])
df_temporal = df_combined.groupby(['DataLigacao', 'cancelou']).size().unstack(fill_value=0)
fig_temporal = px.line(df_temporal, title='Ligações ao Call Center por Data e Churn')
fig_temporal.show()
```
Print do resultado:
![image](https://github.com/jcbertucci/datawarehouse-datasets/assets/151897238/599067ac-5bad-4f22-b441-6c721d0cb111)

### Análises:
#### O gráfico sugere uma forte correlação entre o alto volume de ligações ao call center e o churn. Focando em melhorar a experiência de atendimento ao cliente, resolvendo problemas de forma eficaz e proativa, e oferecendo ferramentas de autoatendimento, é possível reduzir significativamente o churn. Essas ações ajudarão a melhorar a satisfação do cliente e a retenção a longo prazo.<br>
Eixo Y (value): Representa o número de ligações ao call center.<br>
Eixo X (DataLigacao): Representa a data das ligações.<br>
Linhas Coloridas:<br>
Linha Vermelha (1): Representa os clientes que cancelaram o serviço.<br>
Linha Azul (0): Representa os clientes que não cancelaram o serviço.<br>
Observações:
Volume de Ligações:<br>

_Clientes que Cancelaram: O volume de ligações (linha vermelha) é consistentemente mais alto do que o volume de ligações dos clientes que não cancelaram._
_Clientes que Não Cancelaram: O volume de ligações (linha azul) é visivelmente mais baixo._
_Padrões ao Longo do Tempo_:

Ambas as linhas mostram uma certa consistência ao longo do tempo, sem grandes picos ou quedas bruscas, indicando que a frequência das ligações se mantém relativamente estável.
Possíveis Causas para Alto Volume de Ligações:

Insatisfação: Os clientes que acabam cancelando (linha vermelha) tendem a ligar mais frequentemente, o que pode ser um indicador de insatisfação ou problemas não resolvidos.
Busca por Suporte: Esses clientes podem estar buscando resolver problemas, esclarecer dúvidas ou reclamar de algum aspecto do serviço.

### Insights e Recomendações:
#### Monitorar e Melhorar o Atendimento ao Cliente.

#### Qualidade do Atendimento:
>  A alta frequência de ligações entre clientes que cancelam pode sugerir que o atendimento atual não está resolvendo os problemas de forma eficaz. Revisar os processos de atendimento ao cliente e investir em treinamento pode ajudar a reduzir a insatisfação.
#### Tempo de Resolução: 
> Garantir que os problemas sejam resolvidos na primeira ligação ou o mais rápido possível pode diminuir a necessidade de múltiplas chamadas e, consequentemente, o churn.
#### Identificar Problemas Comuns:
 > Analisar o conteúdo e as causas das ligações pode fornecer insights valiosos sobre os principais problemas enfrentados pelos clientes. Focar na resolução desses problemas específicos pode ter um impacto direto na redução do churn.
#### Proatividade no Atendimento:
> Feedback Regular: Implementar sistemas de feedback proativo, como pesquisas de satisfação após o atendimento, pode ajudar a identificar e resolver problemas antes que o cliente decida cancelar.
#### Engajamento Personalizado:
>  Usar dados de ligações para identificar clientes em risco de churn e oferecer um atendimento mais personalizado pode melhorar a retenção.
#### Ferramentas de Autoatendimento:
> Recursos Online: Melhorar e promover o uso de recursos de autoatendimento, como FAQs, chatbots e tutoriais online, pode ajudar a reduzir a carga do call center e proporcionar aos clientes uma forma rápida e eficiente de resolver problemas.