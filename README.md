# Detecção de Fraudes em Cartões de Crédito — Notebook

Este repositório contém um notebook Jupyter com um fluxo completo para detecção de fraudes em cartão de crédito usando técnicas de balanceamento, seleção de atributos, modelagem, tuning e ensemble. O notebook principal é:
- [cartao_credito_fraude.ipynb](cartao_credito_fraude.ipynb)

## Requisitos

- Python 3.10+
- Dependências listadas em [requirements.txt](requirements.txt)

Instalação:
```bash
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\activate   # Windows (PowerShell)
pip install -r requirements.txt
```

## Dados

- CSV esperado: `creditcard - menor balanceado.csv` (na raiz do projeto).
- No notebook, o caminho padrão aponta para o Colab (`/content/creditcard - menor balanceado.csv`). Se estiver executando localmente no VS Code/Jupyter, altere para o caminho relativo:
```python
df = pd.read_csv('creditcard - menor balanceado.csv')
```

## O que o notebook faz

O fluxo no [cartao_credito_fraude.ipynb](cartao_credito_fraude.ipynb) inclui:

1) Carregar os dados
- Leitura do CSV em um DataFrame pandas.

2) Análise exploratória e pré-processamento
- Distribuição de classes e checagem de valores ausentes.
- Padronização de Time e Amount com StandardScaler.

3) Divisão dos dados
- Split estratificado treino/teste com `test_size=0.3` e `random_state=42`.

4) Balanceamento (SMOTE)
- Aplica SMOTE somente no conjunto de treino para lidar com desbalanceamento.

5) Seleção de atributos
- SelectKBest com ANOVA (f_classif) para ranquear features e transformar X.

6) Treinamento do modelo base
- RandomForestClassifier inicial.

7) Tuning de hiperparâmetros
- GridSearchCV (cv=5, scoring='f1_macro') para otimizar a Random Forest.

8) Ensemble de modelos
- VotingClassifier (soft) combinando: RandomForest (com melhores hiperparâmetros), DecisionTree, LogisticRegression.

9) Avaliação
- Métricas: Acurácia e F1-Score Macro.
- Matriz de confusão e visualizações de distribuição de classes.

Saída esperada (exemplo observado no notebook):
- Accuracy ≈ 0.9527
- Macro Avg F1-Score ≈ 0.9405
- Matriz de confusão com baixos FNs e FPs.

## Como executar o notebook

No VS Code:
- Abra o projeto no VS Code.
- Instale a extensão “Jupyter”.
- Abra [cartao_credito_fraude.ipynb](cartao_credito_fraude.ipynb).
- Ajuste o caminho do CSV (se necessário).
- Execute célula a célula.

No Google Colab:
- Faça upload do CSV para `/content`.
- Execute o notebook conforme os passos.

Dicas:
- Reprodutibilidade: já usamos `random_state=42` onde aplicável.
- Ajuste de performance: reduza o espaço de busca do GridSearchCV ou a quantidade de features (k do SelectKBest) se o tempo de execução estiver alto.

## Estrutura relevante

- Notebook: [cartao_credito_fraude.ipynb](cartao_credito_fraude.ipynb)
- Dados: `creditcard - menor balanceado.csv`

## Observações

- Aplique SMOTE somente no treino (já contemplado no notebook).
- Use F1 Macro para cenários desbalanceados.
- Ajuste k no SelectKBest conforme o tamanho do dataset e validação.
