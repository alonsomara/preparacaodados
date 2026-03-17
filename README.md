### Preparação e Modelagem de Dados com PySpark

Este projeto acadêmico realiza o processamento, transformação e modelagem de dados de vídeos utilizando PySpark, com foco em engenharia de atributos e construção de modelo preditivo.

### Etapas

Ingestão de dados: leitura de dataset em formato Parquet e criação do DataFrame principal.

Tratamento e transformação: ajuste de tipos, criação da variável Month a partir da data e indexação de variáveis categóricas (Keyword).

Feature Engineering: consolidação das variáveis (Likes, Views, Year, Month, Keyword Index) em um vetor de features com VectorAssembler.

Normalização: aplicação de MinMaxScaler para padronização das variáveis.

Redução de dimensionalidade: uso de PCA para compressão das features.

Divisão dos dados: separação em conjuntos de treino (80%) e teste (20%).

Modelagem: treinamento de modelo de Regressão Linear para predição da variável Comments.

Avaliação: análise de desempenho utilizando RMSE.

Persistência: salvamento do dataset final no formato Parquet.

🚀 Tecnologias

Python · PySpark · Machine Learning
