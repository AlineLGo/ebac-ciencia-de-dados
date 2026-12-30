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

Scikit-Learn (pré-processamento, pipelines, modelagem e validação cruzada)

📋 Etapas do Projeto

1. Exploração e Limpeza dos Dados

Após o diagnóstico inicial (info, describe, isnull, duplicated e boxplots), foram tomadas as seguintes decisões para garantir a qualidade da base:

Duplicatas: removidas 201 linhas duplicadas para evitar viés e overfitting.

Valores nulos (Income): removidas as 24 linhas com renda ausente (1,07% da base), evitando a criação artificial de dados.

Outliers em Year_Birth: removidos os 3 registros de clientes nascidos antes de 1920 (1893, 1899 e 1900).

Outliers em Income: mantidos inicialmente para posterior análise de impacto (ver seção de Análise de Sensibilidade).

Categorias em Marital_Status: removidas as categorias inválidas Absurd e YOLO (4 registros) e unificada a categoria Alone em Single (removendo 1 duplicata gerada após a unificação).

Base final limpa: 2.008 registros únicos e 16 colunas, com variável-alvo balanceada (~50,6% Classe 1 vs. 49,4% Classe 0) — dispensando técnicas de rebalanceamento como SMOTE.

| Etapa / Problema Encontrado | Decisão Adotada | Resultado |
| :--- | :--- | :---: |
| **Base original** | Carregamento (`sep=';'`) | **2.240 linhas e 16 colunas** |
| **Duplicatas iniciais** | Remoção (`drop_duplicates`) | -201 linhas |
| **Nulos em `Income`** | Remoção (`dropna`) | -24 linhas (1,07%) |
| **Outliers de `Year_Birth`** (< 1920) | Remoção | -3 linhas |
| **`Marital_Status` inválido** (`Absurd`, `YOLO`) | Remoção e unificação (`Alone` → `Single`) | -4 linhas |
| **Duplicatas pós-unificação / pós-drop** | Verificação dupla (`Recency`, `Complain`) | 0 novas duplicatas |
| **Base final limpa** | Pronta para modelagem | **2.008 linhas e 14 colunas** |

2. Análise Exploratória com Storytelling (Principais Insights)

Todas as métricas abaixo foram comprovadas diretamente por meio de tabelas agrupadas (groupby) no código do notebook:

| Variável | Não Comprou Online (`0`) | Comprou Online (`1`) |
| :--- | :---: | :---: |
| **Renda Anual (`Income`)** | 36.790,0 | **63.887,0** |
| **Compras na Loja Física (`NumStorePurchases`)** | 3,0 | **7,0** |
| **Visitas ao Site/Mês (`NumWebVisitsMonth`)** | **6,0** | 5,0 |
| **Gasto com Vinhos (`MntWines`)** | 24,0 | **420,0** |
| **Gasto com Carnes (`MntMeatProducts`)** | 16,0 | **162,0** |

Comportamento Multicanal: quem compra online também é mais frequente na loja física (7 vs. 3 compras). Os canais se complementam em vez de concorrerem entre si.

Visitas ao Site: maior número de visitas não significa conversão. Quem nunca comprou online visita mais o site (possível pesquisa de preço sem fechamento).

Educação (Education): taxa de compra online muito baixa em Basic (6,1%), enquanto níveis superiores lideram: PhD (56,3%), Graduation (52,1%), Master (49,8%) e 2n Cycle (42,5%).

Estado Civil (Marital_Status): taxas relativamente uniformes: Widow (59,4%), Divorced (53,3%), Married (50,8%), Together (50,1%) e Single (48,3%).


3. Análise de Correlação e Seleção de Variáveis

Maiores correlações positivas com WebPurchases: MntWines (+0,544), NumStorePurchases (+0,539) e Income (+0,424).

Maior correlação negativa: Kidhome (-0,411).

Variáveis removidas: Recency (-0,003) e Complain (-0,027), por apresentarem correlação linear praticamente nula com a variável-alvo.

Checagem pós-remoção: após excluir Recency e Complain, foi executado df_model.duplicated().sum(), confirmando 0 novas duplicatas (2.008 linhas e 14 colunas).

| Nível de Educação (`Education`) | Taxa de Compra Online |
| :--- | :---: |
| **PhD** | **56,3%** |
| **Graduation** | 52,1% |
| **Master** | 49,8% |
| **2n Cycle** | 42,5% |
| **Basic** | 6,1% |

| Estado Civil (`Marital_Status`) | Taxa de Compra Online |
| :--- | :---: |
| **Widow** | **59,4%** |
| **Divorced** | 53,3% |
| **Married** | 50,8% |
| **Together** | 50,1% |
| **Single** | 48,3% |

4. Pré-processamento

Codificação Categórica (One-Hot Encoding): aplicado pd.get_dummies() em Education e Marital_Status com drop_first=True para evitar hierarquias numéricas falsas e multicolinearidade, totalizando 20 colunas.

Separação Treino/Teste: divisão estratificada em 80% treino (1.606 linhas) e 20% teste (402 linhas) com random_state=42.

Padronização (StandardScaler): aplicado fit_transform exclusivamente no conjunto de treino e transform no conjunto de teste para colocar as variáveis na mesma escala e evitar vazamento de dados (data leakage).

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

Validação Cruzada (5 Folds com Pipeline)

Para confirmar que o desempenho não dependeu de um único sorteio de treino/teste, foi aplicada validação cruzada (cross_val_score, cv=5) usando Pipeline (StandardScaler + modelo):

| Modelo | CV Média (COM 666.666) | Desvio Padrão | CV Média (SEM 666.666) |
| :--- | :---: | :---: | :---: |
| **Regressão Logística** | 0,8352 | 0,0121 | 0,8331 |
| **Random Forest** | **0,8944** | 0,0210 | **0,8979** |

O Random Forest manteve desempenho sólido e consistente em torno de 89%–91%, além de reduzir drasticamente os falsos negativos (de 39 para apenas 10), minimizando a perda de clientes com real propensão à compra online.

🔍 Análise Crítica e Sensibilidade

Importância das Variáveis (feature_importances_)

As variáveis que mais pesaram na decisão do Random Forest foram:

MntWines (> 0,22)

MntMeatProducts (~0,20)

NumStorePurchases (> 0,10)

Income (~0,10)

⚠️ Alerta de Vazamento Temporal: Os valores de MntWines e MntMeatProducts representam gastos acumulados nos últimos 2 anos e podem incluir compras realizadas no próprio site. Em um cenário real de produção (para prever a primeira compra de um cliente novo), seria necessário garantir que apenas dados históricos anteriores à conversão online fossem utilizados.

Impacto do Outlier de Renda (666.666)

Foi realizada a comparação da validação cruzada (5 folds) com e sem o registro de renda extrema (Income == 666666):

### Impacto do Outlier de Renda (`666.666`)

Foi realizada a comparação da validação cruzada (5 folds) **com** e **sem** o registro de renda extrema (`Income == 666666`):

| Modelo | COM `666.666` | SEM `666.666` | Diferença |
| :--- | :---: | :---: | :---: |
| **Regressão Logística** | 0,8352 | 0,8331 | -0,0021 |
| **Random Forest** | 0,8944 | 0,8979 | +0,0035 |

O impacto foi mínimo nos dois modelos (menos de meio ponto percentual), confirmando que o registro não comprometeu a estabilidade do resultado final.

💡 Recomendações de Negócio

Estratégia Multicanal: aproveitar os clientes fiéis da loja física (por meio de QR Codes ou cupons no caixa) para incentivar a primeira compra online.

Conversão de Visitantes: criar ações de remarketing ou cupons de primeira compra voltados para clientes que visitam o site com frequência, mas ainda não converteram.

Personalização de Campanhas: utilizar as previsões do modelo Random Forest (com atenção ao histórico disponível para clientes novos) para segmentar o orçamento de marketing com maior eficiência.

🚀 Como Executar o Projeto

Clone este repositório:

git clone https://github.com/seu-usuario/nome-do-repositorio.git


Certifique-se de ter o arquivo marketing_campaign.csv na mesma pasta do notebook.

Instale as dependências necessárias:

pip install pandas numpy matplotlib seaborn scikit-learn


Abra o notebook Jupyter e execute as células em ordem.
