# Detec-o_Fraldes
# Detecção de Fraudes em Cartões de Crédito com Machine Learning

Este projeto desenvolve um pipeline completo de ciência de dados para identificar transações financeiras fraudulentas, abrangendo análise exploratória, pré-processamento, comparação de algoritmos, ajuste de hiperparâmetros e explicabilidade com SHAP.

---

## 1. O Problema e o Impacto do Desbalanceamento

Em problemas de detecção de fraude, a classe positiva (fraude) representa uma fração mínima do volume total de transações — neste conjunto de dados, aproximadamente **0,17%** (98 fraudes contra 56.864 transações legítimas na amostra de teste de 56.962 registros).

Esse desbalanceamento extremo invalida métricas tradicionais como a **Acurácia**: como visto nos relatórios, todos os modelos atingiram **1.00 (99,8%+)** de acurácia, pois um modelo que simplesmente classificasse todas as transações como legítimas já acertaria quase tudo, falhando em 100% do objetivo de negócio. Por isso, a avaliação deste projeto foca na **Curva Precision-Recall** e no equilíbrio entre:
* **Recall (Revocação):** Capacidade de capturar o máximo de fraudes reais (evitando prejuízo financeiro direto).
* **Precision (Precisão):** Capacidade de evitar falsos alarmes (evitando bloquear cartões de clientes legítimos).


## 2. Preparação dos Dados

Para garantir a integridade estatística e evitar vazamento de dados (*data leakage*), foram aplicadas as seguintes etapas:
* **Transformação Logarítmica (`np.log1p`):** Aplicada à variável de valor da transação (`Amount`) para suavizar valores extremos (*outliers*) e aproximar a distribuição da normalidade.
* **Divisão Estratificada (`stratify=y`):** Separação entre treino (80%) e teste (20%) mantendo exatamente a mesma proporção rara de fraudes em ambos os conjuntos.
* **Padronização (`StandardScaler`):** Ajustada (`fit`) exclusivamente nos dados de treino e aplicada aos dados de teste, garantindo que todas as variáveis fiquem na mesma escala.

---

## 3. Comparação entre os Modelos (Classe Fraude)

Abaixo estão os resultados obtidos no conjunto de teste (56.962 transações, sendo 98 fraudes) para a classe minoritária (Fraude = `1`) utilizando o limiar padrão (`0.5`):

| Modelo | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: |
| **Regressão Logística (Baseline)** | 0.83 | 0.65 | 0.73 |
| **Random Forest (`class_weight='balanced'`)** | 0.96 | 0.76 | 0.85 |
| **XGBoost (`scale_pos_weight`)** | 0.88 | 0.84 | 0.86 |

**Análise Comparativa:**
* **Regressão Logística:** Serviu como linha de base (*baseline*) sólida em precisão (0.83), mas deixou passar 35% das fraudes reais (Recall de 0.65).
* **Random Forest:** Obteve a maior precisão entre todos os algoritmos (**0.96**), gerando pouquíssimos alarmes falsos e capturando 76% das fraudes.
* **XGBoost:** Apresentou o melhor equilíbrio geral (**F1-Score de 0.86**) e a maior taxa de captura no limiar padrão (**Recall de 0.84**, detectando ~82 das 98 fraudes) mantendo alta precisão (0.88).


## 4. Limiar de Decisão, Otimização e Explicabilidade (SHAP)

* **Otimização via `GridSearchCV`:** Ao buscar hiperparâmetros com foco exclusivo em `recall`, o algoritmo selecionou `max_depth=5` e `n_estimators=100`.
* **Ajuste do Limiar (`0.5` $\rightarrow$ `0.3`):** No conjunto de teste (56.962 transações, sendo 98 fraudes), o modelo ajustado atingiu:
  * **Recall (Fraude):** **0.90** (capturou 88 de 98 fraudes reais).
  * **Precision (Fraude):** **0.08** (F1-Score de **0.15**).
  * **Análise de Trade-off:** A combinação de `class_weight='balanced'`, profundidade limitada (`max_depth=5`) e limiar reduzido para `0.3` tornou o modelo altamente sensível. Na prática, ele minimiza perdas financeiras diretas por fraude (apenas 10% passam), mas exige uma camada secundária de verificação (como autenticação em dois fatores ou revisão automatizada), pois gera cerca de 11 alertas falsos para cada fraude confirmada.
* **Insights do SHAP:** A análise dos valores SHAP permitiu abrir a "caixa-preta" das decisões, identificando quais componentes principais (`V14`, `V10`, `V17`, `V12`, entre outros) e o valor logarítmico (`Log_Amount`) mais empurraram a probabilidade de cada transação acima do corte de `0.3`.


---

## 5. O que foi aprimorado em relação ao roteiro base (Expert)

Além de reproduzir o fluxo proposto originalmente, este projeto implementou melhorias práticas de engenharia de Machine Learning:
1. **[Ex: Prevenção rigorosa de Data Leakage]:** Encapsulamento do `StandardScaler` dentro de um `Pipeline` antes da validação cruzada (`GridSearchCV`), evitando que a média e o desvio padrão dos folds de validação contaminassem o treino.
2. **[Ex: Tratamento de desbalanceamento no XGBoost]:** Adição do parâmetro `scale_pos_weight` calculado dinamicamente pela razão entre transações legítimas e fraudulentas, tornando a comparação com o Random Forest balanceado mais justa.
3. **[Ex: Trade-off documentado]:** Inclusão da análise explícita de quantos falsos positivos extras foram gerados ao baixar o limiar para `0.3`, conectando a métrica técnica ao impacto no negócio.
