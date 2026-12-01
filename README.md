# 📊 Análise Exploratória de Dados e Pré-processamento — Airbnb Rio de Janeiro

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/leovenzel/eda-mvp/blob/main/eda_mvp.ipynb)
![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![License: CC0-1.0](https://img.shields.io/badge/Data%20License-CC0%201.0-lightgrey.svg)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen.svg)

> **MVP de Pós-Graduação em Ciência de Dados e Analytics — PUC-Rio**  
> **Autor:** Leonardo Venzel Lira  
> **Fonte dos Dados:** Inside Airbnb — Rio de Janeiro (`listings.csv.gz`, coleta de 22 de setembro de 2026)

---

## 🎯 Contexto e Objetivo

Este projeto conduz uma **Análise Exploratória de Dados (EDA)** orientada por hipóteses e um fluxo rigoroso de **pré-processamento sem vazamento de dados (*data leakage*)** sobre o mercado de hospedagem por temporada no município do Rio de Janeiro (`48.247` anúncios e `90` atributos brutos, consolidados em um recorte analítico de `29` variáveis).

O objetivo é duplo:
1. **Diagnosticar a dinâmica estrutural, espacial e reputacional** das diárias no Rio de Janeiro por meio de quatro hipóteses empíricas (`H1` a `H4`).
2. **Preparar bases auditáveis e reproduzíveis (`X_train_prep`, `X_test_prep`, `y_train_prep`, `y_test_prep`)** prontas para futuros modelos preditivos de precificação, respeitando o agrupamento por anfitrião (`host_id`) e aprendendo todos os parâmetros exclusivamente no conjunto de treino.

---

## 🗂️ Estrutura do Repositório

* **`data/listings.csv.gz`** — Base pública comprimida do Inside Airbnb (Rio de Janeiro — 22/09/2026).
* **`eda_mvp.ipynb`** — Notebook completo com diagnóstico estatístico, gráficos e pré-processamento.
* **`README.md`** — Documentação executiva do projeto.

---

## 🔍 Principais Achados da Análise Exploratória (H1–H4)

| Hipótese | Veredito | Evidências Empíricas Principais |
| :--- | :---: | :--- |
| **H1 — Estrutura Física e Assimetria Tarifária** | **Confirmada** | A diária apresenta forte assimetria à direita (`mediana = BRL 450,00` vs. `média = BRL 860,70`; `skewness = 90,31`). Em escala `log10`, a correlação de Pearson com capacidade (`accommodates`) e quartos (`bedrooms`) mais que triplica (subindo de `0,15` e `0,16` para `0,49` e `0,50`). |
| **H2 — Perfil Operacional e Liquidez** | **Parcialmente Confirmada** | *Superhosts* registram menor ociosidade em 30 dias (`mediana = 17,00` vs. `24,00` dias) e `15x` mais avaliações recentes (`15,00` vs. `1,00` em `number_of_reviews_ltm`); estadias mínimas longas (`8+ noites`) caem para mediana `0,00` avaliação recente. |
| **H3 — Reputação e Contraste Territorial** | **Confirmada** | Forte efeito teto (`moda = 5,00`) em todas as notas. Na **Zona Sul** (`28.520` anúncios; mediana `BRL 501,00`), a avaliação de localização (`4,91`) supera o custo-benefício (`4,74`) em `+0,17`, enquanto no **Centro** (`-0,02`) e em **Outros** (`-0,08`) o sinal se inverte. |
| **H4 — Mecanismo Estrutural de Dados Ausentes** | **Confirmada** | Rejeita-se ausência completamente ao acaso (MCAR): `100,00%` dos `9.058` anúncios com `number_of_reviews == 0` possuem `review_scores_rating` nulo, e `92,29%` dos anúncios com calendário totalmente bloqueado (`availability_365 == 0`) não possuem `price` informado. |

---

## ⚙️ Pipeline de Pré-processamento e Prevenção de Vazamento

O fluxo de preparação foi estruturado sob protocolo *cleanroom* com semente fixa (`SEED = 42`):

1. **Higienização Determinística (`df_clean_base`):** Remoção exclusiva dos `4.100` registros sem `price` válido, limpeza monetária (`BRL`) e descarte de 3 colunas 100% nulas na coleta (`instant_bookable`, `host_response_rate`, `host_acceptance_rate`), resultando em `44.147 × 26`.
2. **Particionamento Agrupado (`GroupShuffleSplit`):** Divisão `80/20` agrupada por `host_id` **antes** de qualquer cálculo estatístico, garantindo **zero interseção de anfitriões** entre treino (`35.657` anúncios; `21.660` anfitriões) e teste (`8.490` anúncios; `5.416` anfitriões).
3. **Decisões Metodológicas Comparadas (`D1`–`D3`):**
   * **D1 (Imputação Estrutural):** Criação da flag binária `has_reviews`, atribuição determinística de `0,0` em `reviews_per_month` quando `number_of_reviews == 0` e imputação pela mediana do treino nas demais variáveis.
   * **D2 (Assimetria e Extremos na Variável-Alvo):** Winsorização suave no percentil `P99.5` do treino (`BRL 10.871,11`) combinada à transformação `np.log1p(price)`, retendo **100,00% da amostra** e reduzindo a assimetria de `93,87` para `0,79`.
   * **D3 (Macrozonas e Escalonamento Robusto):** Consolidação dos `156` bairros em `5` macrozonas geográficas (`Zona Sul`, `Zona Oeste`, `Centro`, `Zona Norte`, `Outros`), codificação *One-Hot* e padronização via `RobustScaler` ajustado exclusivamente no treino.
4. **Matrizes Finais:** `X_train_prep` (`35.657 × 28`) e `X_test_prep` (`8.490 × 28`) com **zero valores ausentes** e colunas 100% alinhadas.

---

## ⚠️ Limitações e Próximos Passos

* **Limitações do escopo atual:** A base representa um retrato transversal (`22/09/2026`), não distinguindo reservas pagas de bloqueios manuais no calendário nem capturando a elasticidade sazonal (Réveillon e Carnaval); além disso, a agregação em 5 macrozonas não captura o prêmio microgeográfico de distância exata à praia ou ao metrô.
* **Próximos passos:**
  1. **Engenharia de atributos geoespaciais e textuais:** Calcular distância Haversine até a orla e extrair indicadores binários das principais comodidades em `amenities` (ajustados exclusivamente no conjunto de treino).
  2. **Modelagem preditiva comparativa:** Treinar regressores regularizados (`Ridge`/`ElasticNet`) e baseados em árvores (`LightGBM`/`CatBoost`) sobre `X_train_prep` e `y_train_prep`, avaliando o erro em BRL em `X_test_prep` (com correção de Smearing).
  3. **Monitoramento longitudinal:** Incorporar *snapshots* trimestrais subsequentes para separar ocupação real de bloqueios operacionais e monitorar *drift* tarifário.

---

## 🚀 Como Reproduzir

* **Execução direta na nuvem (recomendado):** Clique no selo **[Open In Colab](https://colab.research.google.com/github/leovenzel/eda-mvp/blob/main/eda_mvp.ipynb)** no topo desta página e selecione **Ambiente de execução → Executar tudo**. O notebook baixa automaticamente a base diretamente deste repositório (`raw.githubusercontent.com/leovenzel/eda-mvp/main/data/listings.csv.gz`), sem necessidade de configuração manual.
* **Execução local:** Clone o repositório (`git clone https://github.com/leovenzel/eda-mvp.git`), instale as dependências (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `scikit-learn` e `jupyter`) e execute o arquivo `eda_mvp.ipynb`.

---

## 🔗 Continuidade no Portfólio (Ecossistema Inside Airbnb Rio de Janeiro)

Este trabalho integra uma trilha completa de Ciência e Engenharia de Dados aplicada ao mesmo domínio:
* **Engenharia de Dados (Pipeline Medallion & Star Schema):** [`leovenzel/data-engineering-mvp`](https://github.com/leovenzel/data-engineering-mvp)
* **Análise Exploratória e Pré-processamento (este repositório):** [`leovenzel/eda-mvp`](https://github.com/leovenzel/eda-mvp)
* **Modelagem Preditiva (Regressão de Diárias):** [`leovenzel/ml-mvp`](https://github.com/leovenzel/ml-mvp)
