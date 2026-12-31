🚗 Propensão de Compra de Carros — Comparação entre SVM Linear, SVM Polinomial e XGBoost

Projeto de Ciência de Dados e Machine Learning focado na classificação binária de propensão de compra de carros (Purchased: 0 = Não comprou, 1 = Comprou).

O objetivo principal deste trabalho é aplicar o algoritmo SVM (Support Vector Machine) com dois kernels diferentes (Linear e Polinomial) sobre a mesma base e divisão estratificada utilizadas anteriormente com o XGBoost, realizando uma comparação justa e criteriosa de desempenho entre diferentes famílias de modelos.

🎯 Objetivos do Projeto

Reaplicar o pipeline completo de preparação de dados (limpeza, encoding, análise de correlação e divisão treino/teste).

Aplicar padronização de escalas (StandardScaler) prevenindo vazamento de dados (data leakage).

Treinar e avaliar modelos SVM com kernel Linear e kernel Polinomial (poly).

Comparar quantitativamente e qualitativamente o desempenho entre SVM Linear, SVM Polinomial e XGBoost.

🛠️ Tecnologias e Bibliotecas

Python 3

Pandas e NumPy — manipulação e análise de dados

Matplotlib e Seaborn — visualização de dados e matrizes de confusão

Scikit-Learn — LabelEncoder, train_test_split, StandardScaler, SVC e métricas de avaliação

VS Code / Jupyter Notebook — ambiente de desenvolvimento

📊 Sobre a Base de Dados

Total de registros: 1.000 linhas

Valores faltantes: 0

Colunas originais: User ID, Gender, Age, AnnualSalary, Purchased

Pré-processamento aplicado:

Remoção da coluna User ID (identificador único sem valor preditivo).

Codificação da variável categórica Gender via LabelEncoder (Female → 0, Male → 1).

Divisão estratificada em treino (80% / 800 linhas) e teste (20% / 200 linhas) com random_state=42.

Padronização com StandardScaler (fit_transform apenas no treino e transform no teste).

Principais Insights da Correlação (Pearson) com Purchased

Age (+0.62): correlação positiva mais forte com a compra.

AnnualSalary (+0.36): correlação positiva moderada.

Gender_encoded (-0.05): influência linear praticamente nula.

📈 Resultados e Comparação dos Modelos

Todos os modelos foram avaliados sobre exatamente o mesmo conjunto de teste (200 registros):
| Modelo | Acurácia | Falsos Negativos (Perdeu comprador) | Falsos Positivos (Alarme falso) | Recall (Classe 1) |
| :--- | :---: | :---: | :---: | :---: |
| **SVM Linear** | 0.8550 (85,5%) | 19 | 10 | 0.76 |
| **SVM Polinomial** | 0.88 (88%) | 19 | 6 | 0.76 |
| **XGBoost (Ex. 39)** | **0.9100 (91%)** | **9** | 9 | **~0.89** |

🧠 Conclusão

SVM Linear vs. SVM Polinomial: O SVM Polinomial superou o linear na acurácia geral (88% contra 85,5%). Embora ambos tenham cometido o mesmo número de Falsos Negativos (19) — mantendo o recall da classe 1 em 0.76 —, a fronteira curva do kernel polinomial reduziu os Falsos Positivos de 10 para 6, aumentando a precisão para quem realmente comprou.

Melhor modelo geral (XGBoost): Entre os três algoritmos, o XGBoost obteve o melhor desempenho (91% de acurácia) e o melhor equilíbrio entre acertos e erros. Por trabalhar com árvores de decisão em sequência (gradient boosting), ele captura combinações não lineares entre idade (Age) e salário (AnnualSalary) de forma mais flexível do que uma única fronteira linear ou polinomial, reduzindo os compradores perdidos (Falsos Negativos) de 19 para apenas 9.

🚀 Como Executar o Projeto

Clone este repositório:

git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git


Certifique-se de ter as bibliotecas instaladas:

pip install pandas numpy matplotlib seaborn scikit-learn


Abra o notebook MOD40_EXERCICIO.ipynb no VS Code ou Jupyter/Colab e certifique-se de que o arquivo car_data.csv está na mesma pasta.

Execute as células em ordem.

👩‍💻 Autora

Aline Lopes Gomes

Projeto desenvolvido durante a formação em Ciência de Dados — EBAC (Módulo 39 / 40 - Aplicando SVM).
