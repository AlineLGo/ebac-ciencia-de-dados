🛒 Previsão de Intenção de Compra Online (Classificação Binária)

Projeto de Ciência de Dados voltado para prever se um cliente já realizou ou realizará compras no e-commerce (WebPurchases), a partir de dados demográficos e comportamentais de loja física e online.

O objetivo é apoiar o time de marketing no direcionamento mais eficiente da verba de campanhas — priorizando clientes com maior propensão à compra online e criando estratégias específicas para engajar os demais.

🎯 Problema de Negócio e Variável-Alvo

Tipo de problema: Classificação Binária.

Variável-alvo (WebPurchases):

0: clientes que nunca compraram no site.

1: clientes que já compraram no site.

Base de dados: marketing_campaign.csv (2.240 registros iniciais e 16 colunas).

🛠️ Tecnologias Utilizadas

Python 3

Pandas & NumPy (manipulação e limpeza de dados)

Matplotlib & Seaborn (visualização e storytelling)

Scikit-Learn (pré-processamento, modelagem e avaliação)

📋 Etapas do Projeto

1. Exploração e Limpeza dos Dados

Após o diagnóstico inicial (info, describe, isnull, duplicated e boxplots), foram tomadas as seguintes decisões para garantir a qualidade da base:

Duplicatas: removidas 201 linhas duplicadas para evitar viés e overfitting.

Valores nulos (Income): removidas as 24 linhas com renda ausente (1,07% da base), evitando a criação artificial de dados.

Outliers em Year_Birth: removidos os 3 registros de clientes nascidos antes de 1920 (1893, 1899 e 1900).

Outliers em Income: mantidos, considerando que rendas acima da média podem representar clientes reais de alta renda.

Categorias em Marital_Status: removidas as categorias inválidas Absurd e YOLO (4 registros) e unificada a categoria Alone em Single (removendo 1 duplicata gerada após a unificação).

Base final limpa: 2.008 registros únicos e 16 colunas, com variável-alvo balanceada (~50,6% Classe 1 vs. 49,4% Classe 0) — dispensando técnicas de rebalanceamento como SMOTE.

2. Análise Exploratória com Storytelling (Principais Insights)

Renda Anual (Income): clientes que compram online possuem renda mediana significativamente maior (63.887) em comparação aos que nunca compraram (36.790).

Comportamento Multicanal (NumStorePurchases): quem compra online também é mais frequente na loja física (mediana de 7 compras vs. 3 compras de quem não compra no site). Os canais se complementam em vez de concorrerem entre si.

Visitas ao Site (NumWebVisitsMonth): maior número de visitas não significa conversão. Quem nunca comprou online visita mais o site (mediana de 6 visitas/mês, chegando a 20) do que quem já comprou (5 visitas/mês, máx. 10), indicando possível pesquisa de preço sem fechamento.

Educação (Education): clientes com nível Basic apresentam taxa de compra online muito baixa (6,1%), enquanto níveis superiores (PhD: 56,3%, Graduation: 52,1%, Master: 49,8%) concentram as maiores conversões.

Estado Civil (Marital_Status): taxas bastante uniformes entre Single, Together, Married e Divorced (entre 48,3% e 53,3%), com leve destaque para Widow (59,4%).

Gastos por Categoria: clientes online apresentam gastos muito superiores em Vinhos (mediana 420 vs. 24) e Carnes (mediana 162 vs. 16).

3. Análise de Correlação e Seleção de Variáveis

Maiores correlações positivas com WebPurchases: MntWines (+0,544), NumStorePurchases (+0,539) e Income (+0,424).

Maior correlação negativa: Kidhome (-0,411).

Variáveis removidas: Recency (-0,003) e Complain (-0,027), por apresentarem correlação linear praticamente nula com a variável-alvo.

Variável mantida: Year_Birth (-0,156), pois ainda demonstra uma leve tendência negativa em relação à compra online.

4. Pré-processamento

Codificação Categórica (One-Hot Encoding): aplicado pd.get_dummies() em Education e Marital_Status com drop_first=True para evitar hierarquias numéricas falsas e multicolinearidade, totalizando 20 colunas.

Separação Treino/Teste: divisão estratificada em 80% treino (1.606 linhas) e 20% teste (402 linhas) com random_state=42.

Padronização (StandardScaler): aplicado fit_transform exclusivamente no conjunto de treino e transform no conjunto de teste para colocar as variáveis na mesma escala e evitar vazamento de dados (data leakage).

🤖 Modelagem e Avaliação

Foram treinados e comparados dois algoritmos distintos de classificação binária:

Regressão Logística (modelo linear baseline)

Random Forest (ensemble com 100 árvores de decisão)

### Resultados no Conjunto de Teste (402 clientes)

| Métrica / Quadrante | Regressão Logística | Random Forest |
| :--- | :---: | :---: |
| **Acurácia** | 0,82 (330/402) | **0,91 (365/402)** |
| **F1-Score (Classe 0 / Classe 1)** | — | **0,90 / 0,91** |
| **Verdadeiros Negativos** (`Real 0` / `Prev. 0`) | 165 | **171** |
| **Verdadeiros Positivos** (`Real 1` / `Prev. 1`) | 165 | **194** |
| **Falsos Positivos** (`Real 0` / `Prev. 1`) | 33 | **27** |
| **Falsos Negativos** (`Real 1` / `Prev. 0`) | 39 | **10** |

🏆 Modelo Selecionado: Random Forest

O Random Forest superou a Regressão Logística em todas as métricas avaliadas. Além de alcançar 91% de acurácia, ele reduziu drasticamente os falsos negativos (de 39 para apenas 10) e diminuiu os falsos positivos (de 33 para 27).

Para o negócio, isso significa deixar de perder clientes com real propensão à compra online e reduzir o desperdício de verba de marketing com campanhas mal direcionadas.

💡 Recomendações de Negócio

Estratégia Multicanal: aproveitar os clientes fiéis da loja física (por meio de QR Codes ou cupons no caixa) para incentivar a primeira compra online.

Conversão de Visitantes: criar ações de remarketing ou cupons de primeira compra voltados para clientes que visitam o site com frequência, mas ainda não converteram.

Personalização de Campanhas: utilizar as previsões do modelo Random Forest para segmentar o orçamento de marketing em clientes com maior propensão e alto potencial de gasto.

🚀 Como Executar o Projeto

Clone este repositório:

git clone https://github.com/seu-usuario/nome-do-repositorio.git


Certifique-se de ter o arquivo marketing_campaign.csv na mesma pasta do notebook.

Instale as dependências necessárias:

pip install pandas numpy matplotlib seaborn scikit-learn


Abra o notebook Jupyter e execute as células em ordem.
