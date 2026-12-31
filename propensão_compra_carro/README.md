Propensão de Compra de Carros com XGBoost

Projeto de classificação binária desenvolvido no Módulo 39, aplicando o algoritmo XGBoost (Extreme Gradient Boosting) para prever quais clientes têm maior propensão a comprar um carro, com foco em um pipeline completo: preparação de dados, análise exploratória, modelagem, avaliação, otimização de hiperparâmetros e interpretação crítica de feature importance.

🎯 Objetivo

Identificar clientes propensos a comprar um carro (Purchased = 1) a partir de características demográficas e financeiras, além de validar se as variáveis mais importantes segundo o XGBoost coincidem com as que apresentaram maior correlação com o alvo na análise exploratória.

📊 Base de Dados

Arquivo: CARRO_CLIENTES.csv

Dimensões: 1.000 registros e 5 colunas (User ID, Gender, Age, AnnualSalary, Purchased)

Valores faltantes: Nenhum (0 nulos em todas as colunas)

Pré-processamento aplicado:

Remoção da coluna User ID (identificador único, sem poder preditivo).

Codificação da variável categórica Gender com LabelEncoder (Female = 0, Male = 1) e descarte da coluna original em texto.

## 📈 Análise de Correlação

A matriz de Pearson em relação à variável alvo (`Purchased`) indicou:

| Variável | Correlação com `Purchased` |
| :--- | :---: |
| `Age` | **0.62** |
| `AnnualSalary` | **0.36** |
| `Gender_encoded` | **-0.05** |

⚙️ Divisão e Modelagem

Separação dos dados: train_test_split com 80% para treino (800 linhas) e 20% para teste (200 linhas), utilizando random_state=42 e stratify=y para manter a proporção das classes.

Hiperparâmetros iniciais (baseados na documentação do XGBoost):

n_estimators = 100: ponto de partida equilibrado entre capacidade de aprendizado e tempo de execução para bases pequenas/médias.

learning_rate = 0.1: passo de aprendizado mais conservador que o padrão (0.3), reduzindo o risco de overfitting.

max_depth = 3: árvores rasas para evitar regras complexas, dado que o modelo utiliza 3 variáveis preditoras.

✅ Avaliação do Modelo (Base de Teste — 200 clientes)

Utilizando o ponto de corte padrão de 0.5 sobre as probabilidades previstas (predict_proba):

Acurácia: 91.00% (182 acertos e 18 erros)
### Relatório de Classificação

| Classe | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| **0 (Não Comprou)** | 0.93 | 0.93 | 0.93 | 120 |
| **1 (Comprou)** | 0.89 | 0.89 | 0.89 | 80 |
| **Accuracy** | — | — | **0.91** | **200** |

### Matriz de Confusão

| | Previsto: Não Comprou (0) | Previsto: Comprou (1) |
| :--- | :---: | :---: |
| **Real: Não Comprou (0)** | 111 | 9 |
| **Real: Comprou (1)** | 9 | 71 |

Os erros ficaram perfeitamente equilibrados: **9 falsos positivos e 9 falsos negativos**.

🔍 Otimização com GridSearchCV

Para validar a escolha dos hiperparâmetros, foram testadas 36 combinações com validação cruzada de 5 dobras (cv=5):

Melhores hiperparâmetros encontrados: {'learning_rate': 0.1, 'max_depth': 4, 'n_estimators': 100}

Melhor acurácia média na validação cruzada (treino): 91.12%

Acurácia no conjunto de teste (modelo otimizado): 91.00%

Insight: Como o modelo inicial (max_depth=3) e o modelo otimizado (max_depth=4) empataram em 91.00% no conjunto de teste, a versão com max_depth=3 é uma excelente escolha pelo princípio da parcimônia (modelo mais simples e com menor risco de overfitting).

## 🏆 Feature Importance vs. Correlação

| Ranking | Variável | Correlação (`Purchased`) | Importância (XGBoost) | Peso (%) |
| :---: | :--- | :---: | :---: | :---: |
| **1º** | `Age` | 0.62 | 0.613888 | 61,4% |
| **2º** | `AnnualSalary` | 0.36 | 0.323150 | 32,3% |
| **3º** | `Gender_encoded` | -0.05 | 0.062962 | 6,3% |

A ordem de importância das variáveis no XGBoost coincidiu perfeitamente com a matriz de correlação. Juntas, Age e AnnualSalary concentram mais de 93% do peso nas decisões do modelo, enquanto Gender_encoded teve impacto mínimo (6,3%), coerente com sua correlação quase nula (-0.05).

🛠️ Tecnologias Utilizadas

Python

Pandas & NumPy

Scikit-Learn (LabelEncoder, train_test_split, GridSearchCV, métricas)

XGBoost

Matplotlib & Seaborn
