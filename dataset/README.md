# Dataset

Imagens dos 151 Pokémon originais (Gen I) para treinar a CNN da Pokédex.

## Disponibilidade

O dataset está publicamente disponível no Kaggle:

[kaggle.com/datasets/karlloscosta/pokemontcg151](https://www.kaggle.com/datasets/karlloscosta/pokemontcg151)

Você pode:
- Usar como input direto em um notebook Kaggle
- Baixar localmente (~XXX MB)
- Fazer fork e adicionar mais imagens

## Estatísticas

| Métrica | Valor |
|---|---|
| Total de imagens | 12.080 |
| Classes (Pokémon) | 151 |
| Imagens por classe | 80 |
| Resolução | 96×96 RGB |
| Formato | JPEG |
| Split sugerido | 80% treino / 20% validação |

## Estrutura

```
gen1_todos_sets_augmentation/
├── Abra/
│   ├── img_0001.jpg
│   ├── img_0002.jpg
│   └── ... (80 imagens)
├── Aerodactyl/
├── Alakazam/
├── ...
└── Zubat/
```

Cada subpasta contém 80 imagens do Pokémon correspondente, prontas para treino.

## Como usar

### Em um notebook Kaggle

```python
from tensorflow.keras.utils import image_dataset_from_directory

DATA_DIR = '/kaggle/input/pokemontcg151/gen1_todos_sets_augmentation'

train_ds = image_dataset_from_directory(
    DATA_DIR,
    image_size       = (96, 96),
    batch_size       = 64,
    label_mode       = 'categorical',
    validation_split = 0.2,
    subset           = 'training',
    seed             = 42,
)

val_ds = image_dataset_from_directory(
    DATA_DIR,
    image_size       = (96, 96),
    batch_size       = 64,
    label_mode       = 'categorical',
    validation_split = 0.2,
    subset           = 'validation',
    seed             = 42,
)
```

### Localmente

Baixe pelo Kaggle CLI:

```bash
pip install kaggle
kaggle datasets download -d karlloscosta/pokemontcg151
unzip pokemontcg151.zip
```

## Composição

As imagens vêm de múltiplas fontes para cobrir os diferentes domínios visuais que a Pokédex precisa reconhecer:

| Fonte | Tipo |
|---|---|
| PokeAPI sprites | Sprites de 5 gerações de jogos (Gen I-V) |
| Official Artwork | Ilustrações oficiais HD |
| pokemontcg.io | Cartas TCG modernas |
| TCGdex | Cartas TCG (cobertura ampla) |
| PokemonDB | Artwork alternativo |

Todas redimensionadas para 96×96 e aumentadas (rotação, brilho, contraste, ruído) para chegar a 80 imagens por classe.

## Licença

As imagens originais são propriedade de **Nintendo / Game Freak / The Pokémon Company**.
Este dataset é redistribuído **apenas para fins educacionais e de pesquisa**, sob princípios de uso justo (fair use).

Não use comercialmente.


