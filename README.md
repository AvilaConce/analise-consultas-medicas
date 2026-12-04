# analise-consultas-medicas
Análise de dados de consultas médicas e fatores relacionados às faltas dos pacientes utilizando Python e Pandas.
# Análise de Consultas Médicas e Faltas

Equipe: 
Ávila da Conceição Araújo - Códigos, análise dos dados e postagem

Radhyja do Carmo Silva Costa - Análise de dados e organização das informações obtidas por base.

Vanessa Karoliny Alves Rodrigues - Análise dos dados e organização

Sobre o projeto

Este projeto tem como objetivo analisar dados de consultas médicas para identificar padrões relacionados às faltas dos pacientes, buscando informações que possam contribuir para melhorar a organização dos atendimentos nos serviços de saúde.

A análise foi desenvolvida utilizando Python e Google Colab.

1. Base de dados

A base utilizada contém informações sobre consultas médicas, incluindo datas, horários, especialidades, idade dos pacientes, condições climáticas, comparecimento e motivos das faltas.

- Base original: 49.593 registros e 26 colunas.
- Base tratada: 46.450 registros e 28 colunas.

2. Perguntas investigadas

O projeto buscou responder às seguintes perguntas:

- Quais dias da semana apresentam mais faltas?
- Quais especialidades possuem maior número de ausências?
- Existe relação entre chuva e faltas?
- Quais horários concentram mais consultas?
- Quais são os motivos de falta mais frequentes?

3. Preparação dos dados

Foram realizados procedimentos de limpeza e tratamento, como:

- Identificação e remoção de 3.143 registros duplicados.
- Conversão e padronização de datas.
- Identificação de valores ausentes e datas inválidas.
- Tratamento dos motivos de falta.
- Remoção de uma coluna redundante.

4. Principais resultados

As análises identificaram os seguintes padrões:

- Dia da semana: sexta-feira apresentou a maior quantidade de faltas, com 1.080 registros.
- Especialidade: fonoaudiologia apresentou 1.105 faltas.
- Horário: 14h40 foi o horário com maior número de consultas, com 3.812 registros.
- Motivos: doença e falta de transporte foram os motivos mais frequentes, com 192 e 188 registros, respectivamente.
- Clima: o percentual de faltas foi de aproximadamente 10,50% em dias chuvosos e 9,83% em dias sem chuva.

5. Estatística e visualizações

Foram utilizadas medidas estatísticas descritivas, como média, mediana, desvio padrão, mínimo e máximo.

Também foram desenvolvidos cinco gráficos para visualizar e comparar os resultados:

1. Faltas por dia da semana.
2. Faltas por especialidade.
3. Percentual de faltas em dias chuvosos e sem chuva.
4. Dez horários com maior número de consultas.
5. Dez motivos de falta mais comuns.

6. Teste de hipótese

Foi aplicado o teste qui-quadrado de independência para investigar a associação entre chuva e faltas.

- H0: não existe associação entre chuva e faltas.
- H1: existe associação entre chuva e faltas.
- Valor-p: 0,0299.
- Nível de significância: 0,05.

Como o valor-p foi inferior a 0,05, rejeitou-se a hipótese nula. Os resultados indicaram evidência estatística de associação entre chuva e faltas, mas não comprovam uma relação de causa e efeito.

7. Conclusão

A análise permitiu identificar padrões de ausência relacionados aos dias da semana, especialidades, horários, motivos registrados e condições climáticas.
Os resultados podem contribuir para o planejamento das agendas, melhor distribuição dos atendimentos e desenvolvimento de estratégias para reduzir as faltas, como lembretes de consultas e melhorias na comunicação com os pacientes.

8. Ferramentas utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- SciPy
