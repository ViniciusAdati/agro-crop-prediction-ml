# Análise e Previsão de Produtos Agrícolas

Qual cultura plantar, dadas as condições do solo e do clima? Este notebook explora uma base de 2.200 registros e treina cinco modelos de Machine Learning para recomendar a cultura certa.

Trabalho em grupo da **FIAP** (Tecnólogo em Inteligência Artificial, Fase 3, Capítulo 10). A equipe está listada no início do notebook.

## Tecnologias

Python · Jupyter Notebook · pandas · matplotlib · seaborn · scikit-learn

## Dados

`Atividade_Cap10_produtos_agricolas.csv`: 2.200 linhas, sem valores nulos, com 22 culturas (arroz, milho, café, algodão, banana, manga e outras).

| Coluna | O que é |
|---|---|
| `N`, `P`, `K` | Nitrogênio, fósforo e potássio no solo |
| `temperature` | Temperatura (°C) |
| `humidity` | Umidade relativa do ar (%) |
| `ph` | pH do solo |
| `rainfall` | Chuva (mm) |
| `label` | Cultura (alvo da previsão) |

## O que o notebook faz

1. **Análise exploratória** com 5 gráficos: distribuição das culturas, temperatura × chuva, nitrogênio por cultura, distribuição do pH e matriz de correlação.
2. **Perfil ideal de solo e clima**: compara a média geral da base com a média de cada cultura (por exemplo, o café pede o dobro de nitrogênio da média, e o arroz, muito mais chuva).
3. **Modelagem preditiva**: divisão 80/20, padronização com `StandardScaler` e cinco classificadores.

## Gráficos

| Temperatura × chuva por cultura | Nitrogênio por cultura |
|:---:|:---:|
| ![Temperatura vs precipitação](docs/temperatura-chuva.png) | ![Nitrogênio por cultura](docs/nitrogenio.png) |
| **Matriz de correlação** | **Distribuição do pH** |
| ![Matriz de correlação](docs/correlacao.png) | ![Distribuição do pH](docs/ph.png) |

## Resultados

| Modelo | Acurácia no teste |
|---|---|
| Random Forest | **99,32%** |
| Decision Tree | 98,64% |
| SVM | 96,82% |
| Regressão Logística | 96,36% |
| KNN | 95,68% |

O Random Forest foi o melhor, por lidar bem com as várias variáveis ao mesmo tempo. Limitação: a base assume condições ideais e não considera pragas, secas fora do padrão nem problemas de logística da fazenda.

## Como rodar

```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook ViniciusSeitiAdati_RMrm568948_fase3_cap10.ipynb
```

O CSV precisa estar na mesma pasta do notebook.
