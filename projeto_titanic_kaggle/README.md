🚢 Titanic — Machine Learning from Disaster (Duelo de Modelos)

Projeto prático de Ciência de Dados desenvolvido com a clássica base do Titanic (Kaggle), focado em estruturar um pipeline completo de modelagem do zero, comparar múltiplos algoritmos (SVM, KNN, Random Forest e XGBoost) e justificar as técnicas de cada tomada de decisão.

O objetivo foi evoluir a performance de forma consistente por meio de análise exploratória, engenharia de atributos, validação cruzada estratificada, teste de balanceamento de classes (SMOTE), padronização, ajuste de hiperparâmetros (GridSearchCV) e controle de overfitting.

🎯 Principais Resultados (Kaggle)

O grande destaque do projeto foi comprovar na prática o impacto da estabilidade (baixo desvio padrão) e da engenharia de atributos na capacidade de generalização do modelo em dados inéditos:

| Modelo / Envio | Estratégia | Validação Cruzada (Média ± Desvio) | Score Público (Kaggle) |
| :--- | :--- | :---: | :---: |
| **XGBoost V1** (`submission.csv`) | `GridSearchCV` sem SMOTE (`max_depth=7`) | `0.8406` | `0.76315` |
| **XGBoost V2** (`submission_xgb_v2.csv`) | Feature Eng. + regularizado (`max_depth=3`) | `0.8361 ± 0.0127` | `0.75837` |
| **SVM V2** (`submission_svm_v2.csv`) | Feature Eng. + `StandardScaler` (`C=1`) | `0.8316 ± 0.0135` | `0.77990` |
| 🏆 **Random Forest V2** (`submission_rf_v2.csv`) | Feature Eng. + regularizado (`max_depth=5`) | `0.8328 ± 0.0098` | `0.78229` |

Conclusão: O Random Forest V2 foi o modelo campeão, apresentando o menor desvio padrão na validação cruzada (± 0.0098) e a melhor pontuação no Kaggle (0.78229), superando a primeira submissão em +1,91 ponto percentual.

🔍 Etapas do Projeto

1. Análise Exploratória e Tratamento de Dados

Base de treino: 891 linhas e 12 colunas | Base de teste: 418 linhas e 11 colunas (sem Survived).

Principais insights: Mulheres, passageiros da 1ª classe e crianças apresentaram taxas de sobrevivência significativamente maiores.

Prevenção de Data Leakage: Todas as estatísticas (mediana e moda) foram calculadas exclusivamente na base de treino e aplicadas posteriormente à base de teste.

Tratamento de nulos:

Age: preenchida com a mediana (na V1, mediana geral; na V2, mediana agrupada por Title).

Embarked e Fare: preenchidas com a moda e a mediana do treino, respectivamente.

Cabin: convertida na variável binária HasCabin (1 se possui cabine registrada, 0 caso contrário) devido ao alto volume de nulos (~77%).

2. Engenharia de Atributos (Feature Engineering)

Na Versão 2 do projeto, foram criadas novas variáveis para capturar padrões sociais e familiares:

Title: extração dos títulos da coluna Name (Mr, Mrs, Miss, Master, agrupando títulos raros em Rare).

FamilySize: tamanho total da família a bordo (SibSp + Parch + 1).

IsAlone: indicador binário para passageiros viajando sozinhos (FamilySize == 1).

Codificação: mapeamento binário em Sex e One-Hot Encoding (drop_first=True) em Embarked e Title.

3. Padronização e Validação Cruzada

Utilizou-se StratifiedKFold (5 dobras) para manter a proporção original da variável alvo (61,6% não sobreviventes vs. 38,4% sobreviventes) em todas as divisões.

A padronização com StandardScaler foi aplicada via Pipeline apenas nos modelos sensíveis à escala das variáveis (SVM e KNN).

4. Teste de Balanceamento de Classes (SMOTE) e GridSearchCV

Como o desbalanceamento é leve a moderado (61,6% vs. 38,4%), testou-se o SMOTE dentro de um ImbPipeline (sem vazamento de dados na validação) antes e durante o GridSearchCV:

| Modelo | Sem SMOTE (GridSearchCV) | Com SMOTE (GridSearchCV) |
| :--- | :---: | :---: |
| **SVM** | `0.8249` | `0.8125` |
| **Random Forest** | `0.8350` | `0.8204` |
| **XGBoost** | `0.8406` | `0.8316` |

Aprendizado: Em todos os cenários, manter a distribuição original dos dados (sem SMOTE) superou o balanceamento sintético, pois o SMOTE distorceu a probabilidade real da base e introduziu ruído em um conjunto de dados pequeno.

🛠️ Tecnologias Utilizadas

Python 3

Pandas & NumPy — manipulação e análise de dados

Matplotlib & Seaborn — visualização exploratória

Scikit-Learn — Pipeline, StandardScaler, StratifiedKFold, GridSearchCV, SVC, RandomForestClassifier, KNeighborsClassifier

XGBoost — XGBClassifier

Imbalanced-Learn — ImbPipeline e SMOTE

## 📁 Estrutura de Arquivos

```text
├── titanic_projeto.ipynb    # Notebook completo e comentado com todas as etapas
├── train.csv                # Base de treino (Kaggle)
├── test.csv                 # Base de teste (Kaggle)
├── submission.csv           # Submissão V1 - XGBoost (0.76315)
├── submission_xgb_v2.csv    # Submissão V2 - XGBoost (0.75837)
├── submission_svm_v2.csv    # Submissão V2 - SVM (0.77990)
├── submission_rf_v2.csv     # Submissão V2 - Random Forest 🏆 (0.78229)
└── README.md                # Documentação do projeto
