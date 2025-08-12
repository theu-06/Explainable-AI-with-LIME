- Decifrando a Caixa Preta: Tornando Modelos de IA Explicáveis com LIME

   Este projeto foi desenvolvido como parte de um trabalho acadêmico para a disciplina de Inteligência Artificial / Ciência de Dados.  
   O objetivo principal é mostrar, de forma prática, como a técnica LIME pode ajudar a entender as previsões de modelos de Machine Learning.

Aqui, foi usado um modelo para prever risco de crédito, inspirado no dataset Statlog (German Credit Data) disponível na [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/statlog+(german+credit+data)).

---

- Objetivos do Trabalho
   1. Demonstrar a importância da interpretabilidade em modelos de IA.
   2. Explicar de maneira simples como o LIME funciona.
   3. Mostrar, com exemplos reais, como visualizar as variáveis que mais influenciam uma previsão.
   4. Contribuir para a transparência e confiança em sistemas preditivos.

----

- Estrutura dos Arquivos


   Código+LIME.ipynb    # Notebook com todo o código e gráficos 
   requirements.txt     # Lista de bibliotecas necessárias
   lime_explanation_instance2.png      #Imagem do gráfico gerado em uma das tentativas
   lime_explanation_instance1.png      #Imagem do gráfico gerado em uma das tentativas


----

- Tecnologias Utilizadas
   Python 3.x
   pandas
   numpy
   matplotlib
   seaborn
   scikit-learn
   lime

- Passos Realizados no Projeto

1. Carregamento do Dataset
   O conjunto de dados é carregado usando `pandas`, com as colunas organizadas para facilitar a análise.

2. Pré-processamento 
   - Nomeação das colunas.
   - Conversão de tipos de dados (quando necessário).
   - Separação de variáveis independentes (`X`) e variável alvo (`y`).

3. Treinamento do Modelo
   - Uso do `RandomForestClassifier` para prever o risco de crédito.
   - Divisão do dataset em dados de treino e teste.

4. Avaliação do Modelo  
   - Cálculo da acurácia.
   - Análise da matriz de confusão.
   - Verificação da importância das variáveis.

5. Aplicação do LIME
   - Geração de explicações para previsões individuais.
   - Visualização das variáveis mais relevantes para cada caso.


- Instalar Dependências

pip install -r requirements.txt


O LIME gera gráficos e tabelas que mostram a contribuição de cada variável para uma previsão específica, ajudando a entender "por que" o modelo chegou naquela resposta.


- Referências
   - Ribeiro, M.T., Singh, S., & Guestrin, C. (2016). "Why Should I Trust You?": Explaining the Predictions of Any Classifier.
   - [Documentação do LIME](https://github.com/marcotcr/lime)
   - [Dataset German Credit - UCI](https://archive.ics.uci.edu/ml/datasets/statlog+(german+credit+data))
