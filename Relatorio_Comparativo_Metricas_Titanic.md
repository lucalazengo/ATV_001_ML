# Relatório Comparativo de Métricas — Projeto Titanic

## Resumo Executivo
- Foram executados e analisados dois notebooks: o original e o melhorado.
- O notebook melhorado apresenta métricas abrangentes (Accuracy, ROC-AUC, F1), enquanto o original reporta apenas Accuracy.
- Em Accuracy, os resultados são muito próximos: Original ≈ 0.8284 vs Melhorado ≈ 0.8268.
- O melhorado se destaca por ROC-AUC ≈ 0.8708 e F1 ≈ 0.7704, indicando melhor capacidade de ranking e balanço entre precisão e recall.
- Conclusão: apesar de a Accuracy ser praticamente igual, o pipeline melhorado oferece avaliação mais robusta e consistente, favorecendo o uso em produção e generalização.

## Artefatos Analisados
- Notebook original: `Residência_em_TI_TJGO_Aprendizagem_de_Máquina_Notebook_1_Titanic.ipynb`
  - Executado: `Residencia_Titanic_Original_executed.ipynb`
- Notebook melhorado: `Notebook_Titanic_ML_Melhorado.ipynb`
  - Executado: `Notebook_Titanic_ML_Melhorado_executed.ipynb`

## Metodologia (visão de alto nível)
- Original:
  - Modelo: `RandomForestClassifier(random_state=1)`.
  - Métrica reportada: `accuracy_score(y_test, y_pred)` ≈ 0.8284.
  - Não há report de ROC-AUC ou F1 no output do notebook executado.
- Melhorado:
  - Feature engineering: `Title`, `FamilySize`, `IsAlone`, `CabinDeck`.
  - Imputações informadas: median para numéricos; most_frequent para categóricos.
  - Pipeline com `ColumnTransformer` (numéricos + categóricos), `OneHotEncoder`, `StandardScaler`.
  - Modelos: `LogisticRegression` e `RandomForest` com `GridSearchCV`, seleção por `roc_auc`.
  - Métricas reportadas no teste: Accuracy, ROC-AUC e F1; além de `classification_report`.

## Métricas — Valores Observados
- Notebook melhorado (melhor estimador: LogisticRegression)
  - Parâmetros: `{'clf__C': 0.5, 'clf__penalty': 'l2', 'clf__solver': 'lbfgs'}`
  - Accuracy: 0.8268156424581006
  - ROC-AUC: 0.8707509881422925
  - F1: 0.7703703703703704
  - `classification_report` indica `accuracy ≈ 0.83` em `support = 179` amostras de teste
- Notebook original (RandomForestClassifier)
  - Accuracy: 0.8283582089552238
  - Demais métricas (ROC-AUC, F1): não reportadas no notebook executado

## Análise Comparativa
- Accuracy
  - Diferença mínima: Original ≈ 0.8284 e Melhorado ≈ 0.8268 (delta ≈ -0.0016).
  - Considerando a variação do split e a natureza do problema, essa diferença é irrelevante.
- ROC-AUC
  - Melhorado: ≈ 0.8708, evidenciando boa capacidade de rankear sobreviventes vs não sobreviventes.
  - Original: não reportado, impedindo comparação direta.
- F1
  - Melhorado: ≈ 0.7704, sugerindo bom balanço precisão/recall.
  - Original: não reportado.
- Interpretação
  - A escolha do melhor modelo por `roc_auc` no pipeline melhorado tende a privilegiar modelos que separam melhor as classes em probabilidade, o que é especialmente útil quando se deseja calibrar ou ajustar limiares.
  - Métricas adicionais (F1) reduzem risco de decisões baseadas apenas em Accuracy, que pode ser enganosa em cenários com desbalanceamento.

## Implicações Práticas
- O pipeline melhorado fornece:
  - Estrutura reproduzível (pré-processamento, tuning, persistência do melhor modelo).
  - Métricas consistentes para decisões (ROC-AUC e F1 além de Accuracy).
  - Base pronta para deploy e para submissões no Kaggle (melhor generalização esperada).
- O notebook original, embora simples, mostra desempenho similar em Accuracy, mas carece de avaliação completa.

## Recomendações
- Curva de decisão e ajuste de limiar: avaliar trade-off precisão/recall e otimizar F1 ou recall conforme objetivo do negócio.
- Validação cruzada estratificada: relatar médias e desvios de Accuracy, ROC-AUC e F1.
- Calibração de probabilidades: `CalibratedClassifierCV` (Platt/Isotônico) para melhores decisões baseadas em probabilidade.
- Interpretação: incluir `coef_` da logística ou `feature_importances_` do RF e/ou SHAP para explicar contribuições das features.
- Benchmark externo: submeter ao Kaggle e comparar posição/score público.

## Reprodutibilidade
- Dependências: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `joblib`, `nbconvert`, `ipykernel`.
- Execução (exemplo):
  - `jupyter nbconvert --execute --inplace Notebook_Titanic_ML_Melhorado.ipynb`
  - `jupyter nbconvert --execute --inplace Residência_em_TI_TJGO_Aprendizagem_de_Máquina_Notebook_1_Titanic.ipynb`

## Conclusão
- Em termos de Accuracy, ambos são equivalentes.
- O notebook melhorado é superior por oferecer ROC-AUC e F1, o que traz maior confiança e robustez ao processo de modelagem e decisão.