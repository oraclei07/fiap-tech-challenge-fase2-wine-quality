# Classificação da qualidade de vinhos

**FIAP · Pós Tech em Data Analytics · Tech Challenge — Fase 2**

[Apresentação executiva (PDF)](apresentacao/tech_challenge_fase2_wine_quality.pdf) · [Análise exploratória](notebooks/01_exploracao_dados_vinhos.ipynb) · [Modelagem](notebooks/02_preprocessamento_modelagem.ipynb) · [Resultados](outputs/)

![Classificação da qualidade de vinhos, projeto de Ariel Felix, Bruno Dutra e Thieser Leal](imagens/01_capa.png)

## Quais amostras devem chegar primeiro à degustação?

Investigamos se 11 medições físico-químicas podem ajudar a priorizar vinhos com potencial para receber nota 7 ou mais dos especialistas.

No teste, o modelo indicou **32 dos 204 perfis** para avaliação prioritária. Esse grupo reuniu **18 dos 27 vinhos de alta qualidade**. Os outros nove ficaram fora da seleção. Por isso, recomendamos testar o modelo para organizar a fila de degustação e manter a avaliação sensorial de todas as amostras.

## O que os dados mostram

Partimos dos 1.143 registros do [Wine Quality Dataset](https://www.kaggle.com/datasets/yasserh/wine-quality-dataset). Após retirar o identificador, removemos 125 repetições e mantivemos 1.018 perfis distintos. Preservamos os valores atípicos porque os dados disponíveis não permitiam concluir que fossem erros de medição.

Apenas **137 perfis (13,5%)** receberam nota 7 ou mais. Classificar todos os perfis como de baixa ou média qualidade renderia 86,5% de acerto, mas deixaria passar todos os vinhos que queríamos identificar.

### Três características se destacaram

Comparamos as 11 medições com as notas originais dos especialistas. A tabela mostra as três associações mais fortes em valor absoluto e as medianas em cada grupo.

| Característica | Correlação de Spearman com a nota | Nota abaixo de 7 | Nota 7 ou mais |
|---|---:|---:|---:|
| Teor alcoólico | +0,49 | 10,0% | 11,7% |
| Acidez volátil | −0,40 | 0,55 g/L | 0,36 g/L |
| Sulfatos | +0,39 | 0,60 g/L | 0,74 g/L |

Os grupos apresentaram valores em comum. Por isso, mantivemos as 11 medições na modelagem. As associações observadas não demonstram que alterar a composição do vinho melhore sua nota.

## Como escolhemos o modelo

Reservamos 204 perfis para o teste final e usamos os outros 814 para treinar e comparar três classificadores. Preservamos a proporção das classes na divisão. Excluímos a nota original das entradas porque ela determina a classificação que queremos prever.

Na validação cruzada estratificada em cinco partes, ajustamos a padronização da regressão logística dentro de cada rodada. Usamos o GridSearchCV para comparar configurações pelo F1 médio da classe de alta qualidade.

| Modelo otimizado | Precisão média | Recall médio | F1 médio |
|---|---:|---:|---:|
| **Random Forest** | **50,15%** | 60,00% | **0,5451** |
| Regressão Logística | 38,57% | **82,73%** | 0,5249 |
| Árvore de Decisão | 37,52% | 66,36% | 0,4775 |

A regressão logística encontrou a maior parcela dos vinhos de alta qualidade (*recall*). Já o Random Forest teve a maior proporção de indicações corretas (*precisão*) e o maior F1 médio, critério que combina as duas medidas. Por isso, selecionamos o Random Forest para o teste final.

## O que aconteceu no teste

![O modelo indicou 32 perfis, com 18 acertos e 14 indicações incorretas. Entre os 172 restantes, 9 eram de alta qualidade e 163 tinham nota inferior a 7.](imagens/07_resultados_teste.png)

| Acurácia | Precisão | Recall | F1 | ROC-AUC |
|---:|---:|---:|---:|---:|
| 88,73% | 56,25% | 66,67% | 0,6102 | 0,9138 |

Teor alcoólico, sulfatos e acidez volátil também foram as três variáveis de maior importância no modelo final. A importância mede a contribuição para as decisões do modelo, enquanto a correlação descreve a associação individual com a nota.

## Aplicação e limites

O teste incluiu apenas 27 perfis de alta qualidade. Para avaliar o desempenho em novos lotes, propomos que os especialistas atribuam notas a todas as amostras sem conhecer a previsão. A equipe poderá então verificar quantas indicações se confirmam e quantos vinhos de alta qualidade ficam fora da seleção. Ganhos de tempo e custo ainda precisam ser medidos.

## Como reproduzir no Google Colab

1. Consulte as [instruções da base](data/README.md) e salve o arquivo original em `Meu Drive/Tech_Challenge_Fase2/data/raw/WineQT.csv`.
2. Abra o [Notebook 01 no Colab](https://colab.research.google.com/github/oraclei07/fiap-tech-challenge-fase2-wine-quality/blob/main/notebooks/01_exploracao_dados_vinhos.ipynb), autorize o acesso ao Drive e execute todas as células. Ele gera seis gráficos e a base `data/gold/vinhos_gold.csv`.
3. Abra o [Notebook 02 no Colab](https://colab.research.google.com/github/oraclei07/fiap-tech-challenge-fase2-wine-quality/blob/main/notebooks/02_preprocessamento_modelagem.ipynb) e execute todas as células. Ele gera 19 gráficos e cinco tabelas CSV.

As [dependências](requirements.txt) incluem pandas, Matplotlib, Seaborn e scikit-learn. Os notebooks usam o Google Drive montado em `/content/drive`. Uma nova execução atualiza os arquivos de saída com os mesmos nomes.

## Arquivos para consulta

- [Validação dos modelos iniciais](outputs/01_validacao_baseline.csv)
- [Validação dos modelos otimizados](outputs/02_validacao_otimizados.csv)
- [Evolução do desempenho](outputs/03_evolucao_modelos.csv)
- [Avaliação final](outputs/04_avaliacao_final.csv)
- [Importância das variáveis](outputs/05_importancia_variaveis.csv)

## Integrantes

Ariel Felix · Bruno Dutra · Thieser Leal
