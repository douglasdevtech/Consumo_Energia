![Capa do Projeto](Canal-Solar-Energia-IA-o-que-o-setor-eletrico-precisa-saber-agora-1200x900.webp)

# ⚡ Análise e Previsão do Consumo de Energia Elétrica

Previsão de Demanda de Energia Elétrica no Brasil | Machine Learning
📌 Sobre o Projeto
Projeto de Ciência de Dados desenvolvido com o objetivo de analisar o comportamento do consumo de energia elétrica no Brasil e aplicar modelos de Machine Learning para previsão da demanda energética por região.

A análise utiliza dados horários referentes ao período de janeiro de 2025 a novembro de 2026, considerando as regiões Norte, Nordeste, Sudeste/Centro-Oeste e Sul.

O projeto busca identificar padrões temporais, compreender diferenças regionais de consumo e avaliar o desempenho de diferentes algoritmos de regressão na previsão da demanda elétrica.

🎯 Objetivos
Realizar análise exploratória dos dados de consumo energético.

Identificar padrões de consumo por horário, dia da semana e mês.

Investigar correlações entre as regiões brasileiras.

Identificar e avaliar valores atípicos (outliers).

Desenvolver variáveis temporais e estatísticas para os modelos.

Implementar e comparar diferentes algoritmos de Machine Learning.

Avaliar o desempenho preditivo individualmente por região.

📊 Base de Dados
Período: 01/01/2025 a 11/11/2026.

Registros: 16.320 observações horárias.

Frequência: Horária.

Variável de interesse: Demanda de energia elétrica (MW).

Abrangência: Quatro regiões brasileiras.

🔎 Análise Exploratória de Dados (EDA)
Foram realizadas análises para compreender a distribuição e o comportamento da demanda energética.

Principais investigações:

Demanda média por região.

Perfil horário de consumo.

Demanda média por dia da semana.

Comportamento mensal da demanda.

Distribuição estatística do consumo.

Correlação entre as regiões.

Identificação e análise de outliers utilizando o método IQR.

Principais Insights
A região Sudeste/Centro-Oeste apresenta a maior demanda média de energia.

O consumo nacional apresenta seu maior nível médio às 19h, aproximadamente 91.038 MW.

O menor consumo médio ocorre às 4h, aproximadamente 69.160 MW.

A quarta-feira apresenta a maior demanda média entre os dias da semana.

O domingo apresenta redução expressiva no consumo, com média aproximada de 71.022 MW.

Fevereiro apresenta a maior demanda média mensal, enquanto junho registra a menor.

Tratamento de Outliers
Foi aplicado o método IQR (Intervalo Interquartil) para identificar observações atípicas.

Foram identificados 292 registros fora dos limites estatísticos estabelecidos.

Após analisar sua distribuição e representatividade, os registros foram mantidos na base, considerando que poderiam representar comportamentos reais da demanda energética.

⚙️ Engenharia de Atributos
Foram desenvolvidas variáveis explicativas para representar padrões temporais e históricos de consumo.

Variáveis temporais:

Hora.

Dia da semana.

Mês.

Dia do ano.

Indicador de final de semana.

Variáveis cíclicas:

Hora seno e cosseno.

Mês seno e cosseno.

Variáveis históricas:

Lag 1: demanda da hora anterior.

Lag 24: demanda das últimas 24 horas.

Lag 168: demanda de uma semana antes.

Média móvel de 24 horas.

Média móvel de 168 horas.

As médias móveis foram calculadas utilizando dados anteriores ao instante previsto, evitando a utilização direta de informações futuras.

🤖 Modelos de Machine Learning
Foram implementados três algoritmos de regressão, além de um modelo de referência.

Modelo	Configuração
Baseline	Demanda da hora anterior (Lag 1)
Regressão Linear	StandardScaler + LinearRegression
Random Forest	200 estimadores, profundidade máxima 20
XGBoost	300 estimadores, profundidade 6, learning rate 0.05
Os modelos foram treinados individualmente para cada região brasileira.

Estratégia de Treinamento
Foi utilizada separação cronológica dos dados:

80% para treinamento.

20% para teste.

Essa estratégia preserva a sequência temporal das observações.

📈 Métricas de Avaliação
O desempenho dos modelos foi avaliado utilizando três métricas:

MAE (Mean Absolute Error): mede o erro absoluto médio das previsões.

RMSE (Root Mean Squared Error): penaliza erros de maior magnitude.

R² (Coeficiente de Determinação): indica a capacidade explicativa do modelo em relação à variabilidade dos dados.

🏆 Resultados Obtidos
Após comparar os modelos, foram identificados diferentes algoritmos com melhor desempenho dependendo da região analisada.

Região	Melhor Modelo	MAE (MW)	RMSE (MW)	R²
Norte	Regressão Linear	136.73	181.25	93.88%
Nordeste	Random Forest	198.28	285.79	96.42%
Sudeste/Centro-Oeste	XGBoost	374.13	525.23	99.25%
Sul	XGBoost	176.06	246.13	99.05%
Principais Destaques
Norte: a Regressão Linear apresentou o menor erro entre os modelos avaliados.

Nordeste: Random Forest apresentou melhor equilíbrio entre as métricas de erro e R².

Sudeste/Centro-Oeste: XGBoost alcançou R² de aproximadamente 99,25%.

Sul: XGBoost apresentou o melhor resultado geral, com R² de aproximadamente 99,05%.

💡 Conclusão
O projeto demonstrou que diferentes regiões brasileiras apresentam comportamentos específicos de consumo energético, refletindo a importância de avaliar os dados regionalmente.

Os resultados mostraram que um único algoritmo não necessariamente apresenta o melhor desempenho para todas as regiões.

A aplicação individual dos modelos permitiu identificar diferentes padrões e selecionar os algoritmos mais adequados para cada conjunto de dados.

O trabalho proporcionou experiência prática em análise exploratória, engenharia de atributos, análise estatística, modelagem preditiva e avaliação de algoritmos de Machine Learning.

🛠️ Tecnologias e Bibliotecas
Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

XGBoost

Jupyter Notebook
