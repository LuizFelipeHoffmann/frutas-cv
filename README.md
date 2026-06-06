# Inspeção Visual de Frutas — Fresh vs Rotten

Sistema de visão computacional para classificação automática de laranjas frescas e podres
usando segmentação, extração de features manuais e classificadores clássicos.

## Estrutura do Repositório

```
notebooks/
    01_segmentacao.ipynb    # Segmentação HSV vs Otsu
    02_features.ipynb       # Extração e análise de features
    03_classificacao.ipynb  # Random Forest + SVM, métricas, erros
outputs/
    figuras/                # Visualizações geradas pelos notebooks
    matrizes_confusao/      # Confusion matrices (PNG)
    metricas/               # CSVs de métricas e importâncias
    erros/                  # Análise de imagens classificadas incorretamente
X.csv                       # Vetor de features (gerado pelo NB02 com dados reais)
y.csv                       # Labels correspondentes (gerado pelo NB02)
README.md
requirements.txt
```

> **Nota:** O `X.csv` incluído no repositório contém dados **sintéticos de demonstração**
> (400 amostras, 200 por classe) para permitir rodar os notebooks sem o dataset real.
> Execute o NB02 com as imagens reais para sobrescrevê-lo com features verdadeiras.

## Dataset

**Fruit Quality Detection** — Kaggle  
Link: <https://www.kaggle.com/datasets/shashwatwork/fruitnet-indian-fruits-dataset-with-quality>

Classes utilizadas: `fresh_orange` e `rotten_orange`  
Número de imagens por classe utilizado: **200 (mínimo exigido pelo projeto)**

Após baixar, organize assim:
```
data/
    fresh_orange/    ← imagens .jpg ou .png  (≥ 200 arquivos)
    rotten_orange/   ← imagens .jpg ou .png  (≥ 200 arquivos)
```

## Pipeline

```
Imagens → Segmentação HSV → Extração de Features → Classificação → Avaliação
```

| Etapa | Técnica |
|-------|---------|
| Segmentação | Threshold em HSV (S > 30, V > 30) + morfologia + maior componente |
| **Forma** | área, perímetro, circularidade, eccentricity, solidity, extent |
| **Momentos** | 7 Momentos de Hu (transformação log padrão) |
| **Cor** | médias e desvios de H, S, V nos pixels da máscara |
| **Textura** | GLCM (4 ângulos): contrast, homogeneity, energy, correlation |
| Classificador 1 | Random Forest (200 árvores, `class_weight='balanced'`) |
| Classificador 2 | SVM com kernel RBF (`C=10`, `gamma='scale'`) |

## Como Executar

```bash
# 1. Instalar dependências
pip install -r frutas_cv\requirements.txt

# 2. Baixar dataset e organizar em data/

# 3. Executar notebooks em ordem
jupyter notebook notebooks/01_segmentacao.ipynb
jupyter notebook notebooks/02_features.ipynb
jupyter notebook notebooks/03_classificacao.ipynb
```

## Divisão dos Dados

| Conjunto | Proporção | Amostras (c/ 400 total) |
|----------|-----------|------------------------|
| Treino | 60% | 240 |
| Validação | 20% | 80 |
| Teste | 20% | 80 |

`random_state=42` fixado em **todas** as etapas para reprodutibilidade total.  
`StandardScaler` é ajustado **apenas no conjunto de treino** (sem data leakage).

## Resultados Esperados

Com o dataset real do Kaggle (fresh vs rotten orange):

| Modelo | Acurácia esperada | F1-Score esperado |
|--------|-----------------|------------------|
| Random Forest | 90–96% | 90–96% |
| SVM (RBF) | 88–94% | 88–94% |

> Valores de **100% de acurácia** indicam dados sintéticos (X.csv de demonstração)
> ou dataset com separação trivial — não são esperados com imagens reais.

## Integridade do Pipeline

- ✅ Sem vazamento de dados (verificado por célula dedicada no NB03)
- ✅ Split estratificado em treino/validação/teste
- ✅ Scaler ajustado somente no treino via `Pipeline`
- ✅ `random_state=42` em todos os pontos aleatórios

## Autores

Luiz — Computação, Universidade Positivo  
Curso: Visão Computacional
