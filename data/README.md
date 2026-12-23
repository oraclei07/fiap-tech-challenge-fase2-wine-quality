# Base de dados

## Origem dos dados

O projeto utiliza o Wine Quality Dataset, disponibilizado
na plataforma Kaggle e indicado no enunciado do Tech Challenge
da Fase 2 da Pós Tech em Data Analytics da FIAP.

- **Dataset:** Wine Quality Dataset
- **Arquivo:** WineQT.csv
- **Fonte:** [Kaggle](https://www.kaggle.com/datasets/yasserh/wine-quality-dataset)
- **Registros originais:** 1.143
- **Variáveis originais:** 13

## Características da base

A base reúne características físico-químicas dos vinhos e
as respectivas notas de qualidade atribuídas por especialistas.

| Variável | Descrição |
|---|---|
| fixed acidity | Acidez fixa |
| volatile acidity | Acidez volátil |
| citric acid | Ácido cítrico |
| residual sugar | Açúcar residual |
| chlorides | Cloretos |
| free sulfur dioxide | Dióxido de enxofre livre |
| total sulfur dioxide | Dióxido de enxofre total |
| density | Densidade |
| pH | Potencial hidrogeniônico |
| sulphates | Sulfatos |
| alcohol | Teor alcoólico |
| quality | Nota de qualidade |
| Id | Identificador do registro |

## Organização dos dados

Os arquivos de dados devem ser organizados no Google Drive,
considerando a seguinte estrutura:

```text
Tech_Challenge_Fase2/
└── data/
    ├── raw/
    │   └── WineQT.csv
    └── gold/
        └── vinhos_gold.csv
```

### Camada Raw

Contém o arquivo original, sem alterações,
obtido diretamente na plataforma Kaggle.

### Camada Gold

Contém a base tratada e preparada para a modelagem,
gerada automaticamente pelo Notebook 01.

| Indicador | Resultado |
|---|---:|
| Registros | 1.018 |
| Variáveis preditoras | 11 |
| Variável-alvo | alta_qualidade |
| Valores ausentes | 0 |
| Registros duplicados | 0 |

## Definição da variável-alvo

A variável original `quality` foi transformada em uma
variável binária denominada `alta_qualidade`.

| Classe | Critério | Registros |
|---|---|---:|
| 0 — Baixa ou média qualidade | quality < 7 | 881 |
| 1 — Alta qualidade | quality ≥ 7 | 137 |

## Instruções para reprodução

1. Acesse o dataset disponibilizado no Kaggle.
2. Faça o download do arquivo WineQT.csv.
3. Crie a pasta Tech_Challenge_Fase2 no Meu Drive.
4. Armazene o arquivo original em data/raw/.
5. Execute o Notebook 01 para gerar a base tratada.
6. Execute o Notebook 02 para realizar a modelagem.

Os arquivos de dados originais e tratados não estão
armazenados neste repositório e podem ser obtidos
ou reproduzidos seguindo as instruções acima.
