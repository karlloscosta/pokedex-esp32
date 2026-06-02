# Treinamento

Notebook Jupyter para treinar a CNN no Kaggle (GPU gratuita) ou Colab.

## Como rodar no Kaggle

1. Acesse [kaggle.com](https://www.kaggle.com) e crie um Notebook
2. **Settings → Accelerator → GPU T4 x2** (ou P100)
3. **Add Data** → suba seu dataset (compactado em ZIP)
4. **File → Import Notebook** → suba o `pokedex_train.ipynb`
5. Ajuste `KAGGLE_INPUT` na célula 2 para o caminho do seu dataset
6. **Run All**

Tempo estimado: 45-60 minutos na T4.

## Arquitetura

- **Base:** MobileNetV2 α=0.5 (pré-treinada no ImageNet)
- **Input:** 96×96×3
- **Cabeça:** GAP → Dropout(0.25) → Dense(128, ReLU) → Dropout(0.3) → Dense(151, softmax)
- **Total parâmetros:** ~700k

## Estratégia de treino

O treinamento é dividido em 3 fases progressivas:

### Fase 1 — Cabeça (base congelada)
- Apenas as camadas Dense finais são treinadas
- LR alto (1e-3) para convergência rápida
- ~25 épocas, EarlyStopping com paciência 6

### Fase 2 — Fine-tuning conservador
- Descongela últimas 30 camadas da MobileNetV2
- **BatchNorm permanece congelado** (crítico — sem isso o treino quebra)
- LR baixo (1e-5)

### Fase 3 — Fine-tuning expandido
- Descongela últimas 60 camadas
- LR=3e-5
- BatchNorm ainda congelado

## Por que BatchNorm congelado?

Quando descongelamos a base pré-treinada com `base_model.trainable = True`, as camadas BatchNorm também voltam a treinar e suas estatísticas (running mean/variance) são atualizadas com mini-batches pequenos do nosso dataset. Isso **destrói os pesos aprendidos no ImageNet**.

A solução, documentada pelo TensorFlow oficial:

```python
for layer in base_model.layers:
    if isinstance(layer, layers.BatchNormalization):
        layer.trainable = False
```

Sem isso, a acurácia de treino cai de 41% para 14% e nunca recupera.

## Quantização

Tentamos 3 abordagens, em ordem de complexidade:

| Método | Acurácia | Tamanho | Status |
|---|---|---|---|
| INT8 PTQ (padrão) | 66.41% | 1.1 MB | Bug do MobileNet — perda inaceitável |
| INT8 PTQ (calibração melhorada) | 62.70% | 1.1 MB | Pior ainda |
| **FP16** | **80.08%** | **1.7 MB** | **Escolhido** |

O FP16 mantém os pesos em meia precisão (16 bits) e converte input/output em float32. Perda mínima (~1.5%), modelo cabe na flash do ESP32-S3 (16MB), e o firmware fica simples.

QAT (Quantization-Aware Training) seria o caminho para INT8 com alta precisão, mas requer `tensorflow_model_optimization` que não suporta Keras 3 ainda.

## Arquivos gerados

| Arquivo | Para que serve |
|---|---|
| `pokedex_fp16.tflite` | Modelo principal (1.7 MB) |
| `pokedex_model.h` | Mesmo modelo em formato C para o firmware |
| `labels.txt` | Lista dos 151 nomes em ordem |
| `pokedex_keras.keras` | Backup do modelo Keras (não vai no ESP32) |
