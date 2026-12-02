# Análise Estatística Operacional e de Faturamento — NYC Yellow Taxi (AV3)

Trabalho avaliativo desenvolvido para a disciplina **Análises de Negócios com Uso de Big Data**.

## Integrante

- **Paulo Mateus Santana de Sousa**

## Objetivo e Problema de Negócio

Investigar como fatores operacionais — **distância percorrida**, **horário de embarque** e **método de pagamento** — influenciam o faturamento total e o registro de gorjetas nas corridas de táxi amarelo da cidade de Nova York.

## Fonte dos Dados e Volumetria

- **Origem:** NYC Taxi and Limousine Commission (TLC) — Trip Record Data
- **Link específico do dataset original:** [https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- **Arquivo utilizado:** `yellow_tripdata_2024-01.parquet` (Yellow Taxi Trip Records — Janeiro de 2024)
- **Link direto para download do arquivo:** [https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet)
- **Data de acesso:** 01/12/2026
- **Tamanho do arquivo bruto:** 47,65 MB (formato Apache Parquet)
- **Volume bruto:** 2.964.624 registros e 19 variáveis originais
- **Volume efetivamente processado (após limpeza):** 2.869.614 registros (96,80% da base original; 95.010 registros inconsistentes removidos) e 9 variáveis (7 originais selecionadas + 2 derivadas)

## Organização dos Arquivos

```text
├── data/                             # Pasta local para os arquivos .parquet (ignorada no Git)
├── notebooks/
│   ├── 01_exploracao_e_limpeza.ipynb # Ingestão, auditoria de qualidade, limpeza e exportação
│   └── 02_analise_estatistica.ipynb  # Normalidade, testes estatísticos e geração de gráficos
├── results/                          # Tabelas (.csv) e gráficos (.png) gerados pelos notebooks
├── .gitignore                        # Ignora arquivos pesados de dados e caches locais
├── requirements.txt                  # Dependências e versões mínimas do ambiente Python
└── README.md                         # Documentação completa do projeto
```

## Ambiente de Execução e Ordem de Execução

- **Linguagem:** Python 3.14+
- **Bibliotecas principais (definidas em `requirements.txt`):** `pandas>=2.2.0`, `numpy>=2.0.0`, `pyarrow>=18.0.0`, `matplotlib>=3.9.0`, `seaborn>=0.13.0`, `scipy>=1.14.0`.

### Passo a passo para reproduzir o projeto:

1. Clone este repositório e acesse a pasta do projeto:
   ```bash
   git clone https://github.com/PauloMateusSousa/av3-big-data-nyc-taxi.git
   cd av3-big-data-nyc-taxi
   ```
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Baixe o arquivo `yellow_tripdata_2024-01.parquet` pelo link direto informado acima e salve-o dentro da pasta `data/`.
4. Execute os notebooks **nesta ordem exata**:
   1. `notebooks/01_exploracao_e_limpeza.ipynb` — realiza a auditoria de qualidade, aplica os filtros de limpeza, gera `results/tabela1_qualidade_dados.csv` e exporta a base tratada `data/nyc_taxi_clean.parquet`.
   2. `notebooks/02_analise_estatistica.ipynb` — executa a análise descritiva, o teste de normalidade, a correlação de Spearman ($\rho = 0,9019$), o teste de Mann-Whitney e exporta os resultados finais para a pasta `results/`.

## Relação entre Código e Resultados (`results/`)

- `tabela1_qualidade_dados.csv`: Diagnóstico de valores nulos (`passenger_count`), datas fora de janeiro/2024, valores zerados/negativos e distâncias inválidas antes da limpeza (gerada na Célula 1 do Notebook `01_exploracao_e_limpeza.ipynb`).
- `tabela2_estatistica_descritiva.csv`: Contagem, média, mediana, desvio padrão, quartis, mínimos, máximos e coeficiente de assimetria das variáveis numéricas após a limpeza (gerada na Célula 1 do Notebook `02_analise_estatistica.ipynb`).
- `grafico1_limpeza.png`: Comparação visual da distribuição do valor total antes e depois da remoção de anomalias extremas (gerado na Célula 2 do Notebook `02_analise_estatistica.ipynb`).
- `grafico2_horarios.png`: Volume de corridas e mediana de faturamento por hora de embarque (gerado na Célula 2 do Notebook `02_analise_estatistica.ipynb`).
- `grafico3_pagamento.png`: Boxplot comparando a distribuição do valor total entre Cartão de Crédito e Dinheiro (gerado na Célula 2 do Notebook `02_analise_estatistica.ipynb`).
