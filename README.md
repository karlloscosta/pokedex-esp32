# Pokédex ESP32-S3

Pokédex embarcada que identifica os 151 Pokémon originais (Gen I) usando uma rede neural rodando localmente em um ESP32-S3. Suporta reconhecimento de **cartas TCG**, **sprites** e **ilustrações**.

![status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![board](https://img.shields.io/badge/board-ESP32--S3%20N16R8-blue)
![model](https://img.shields.io/badge/model-MobileNetV2-orange)
![accuracy](https://img.shields.io/badge/accuracy-80%25-green)

## Visão geral

| Item | Detalhe |
|---|---|
| Modelo | MobileNetV2 α=0.5 @ 96×96 |
| Classes | 151 Pokémon (Gen I) |
| Acurácia (validação) | 81.64% FP32 / 80.08% FP16 |
| Top-3 | 94.00% |
| Tamanho do modelo | 1.7 MB (FP16) |
| Hardware | ESP32-S3 N16R8 + câmera + display GMT020-02-7p |
| Framework | TensorFlow Lite Micro |

## Como funciona

1. Câmera captura uma imagem (carta, sprite, foto, desenho)
2. Imagem é redimensionada para 96×96 e normalizada
3. Modelo TFLite Micro roda inferência (~500ms-1s)
4. Display mostra: sprite do Pokémon + nome + tipo + barra de confiança
5. (Opcional) Áudio com a descrição da Pokédex

## Estrutura do repositório

```
pokedex-esp32/
├── dataset/              # Scripts e info do dataset
│   ├── collector.py      # Baixa imagens de múltiplas fontes
│   └── README.md         # Instruções de coleta
├── training/             # Notebook de treino
│   └── pokedex_train.ipynb
├── firmware/             # Código Arduino do ESP32
│   └── pokedex/
│       ├── pokedex.ino
│       ├── pokedex_model.h
│       ├── labels.h
│       └── ...
├── scripts/              # Utilitários (gerador de sprites, etc.)
└── docs/                 # Documentação adicional
```

## Roadmap

- [x] Coleta de dataset (sprites + cartas TCG)
- [x] Treinamento da CNN (MobileNetV2)
- [x] Conversão para TFLite FP16
- [ ] Firmware ESP32-S3 (em andamento)
- [ ] Interface no display
- [ ] Áudio com descrições

## Começando rápido

Veja os READMEs específicos:

- [Dataset](dataset/README.md) — como montar/expandir o dataset
- [Treinamento](training/README.md) — como treinar/retreinar o modelo
- [Firmware](firmware/README.md) — como compilar e gravar no ESP32

## Resultados

Modelo final treinado em ~12.000 imagens (80 por classe), 80 épocas no total dividas em 3 fases:

| Fase | Configuração | Val Acc |
|---|---|---|
| 1 — Cabeça | Base congelada, LR=1e-3 | 43.67% |
| 2 — Fine-tuning | 30 camadas, LR=1e-5 | 52.59% |
| 3 — Fine-tuning expandido | 60 camadas, LR=3e-5 | **81.64%** |

## Licença

Código sob MIT. Imagens de Pokémon são propriedade da Nintendo/Game Freak/The Pokémon Company — uso restrito a fins educacionais e não comerciais.

## Créditos

- Sprites e dados via [PokeAPI](https://pokeapi.co)
- Cartas TCG via [pokemontcg.io](https://pokemontcg.io) e [TCGdex](https://tcgdex.dev)
- Arquitetura base [MobileNetV2](https://arxiv.org/abs/1801.04381) — Google
