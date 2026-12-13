---
title: "AVALIAÇÃO SOBRE CAPACIDADE DE TRANSFERÊNCIA TRANSLÍNGUE EM INFERÊNCIA DE MODELOS DE LINGUAGEM MODERNBERT"
subtitle: "VOLTADA PARA QA EXTRATIVO DE LONGO CONTEXTO"
author:
  - "Victor Hugo Bitencourt"
institute: "Universidade do Estado da Bahia - UNEB"
date: "15 de Dezembro de 2026"
theme: "Berkeley"
fonttheme: "structuresmallcapsserif"
navigation: "empty"
slide-level: 3
section-titles: false
classoption:
  - xcolor=dvipsnames
header-includes:
  - \usecolortheme[named=NavyBlue]{structure}
  - \uselanguage{brazil}
  - \languagepath{brazil}
  - \deftranslation[to=brazil]{Section}{Seção}
  - \deftranslation[to=brazil]{Subsection}{Subseção}
  - \renewcommand{\figurename}{Figura}
  - |
    \setbeamertemplate{footline}{%
      \leavevmode%
      \hbox{%
        \begin{beamercolorbox}[wd=.45\paperwidth,ht=2.25ex,dp=1ex,right]{author in head/foot}%
          \usebeamerfont{author in head/foot}\insertshortauthor~~(\insertshortinstitute)\hspace*{2ex}
        \end{beamercolorbox}%
        \begin{beamercolorbox}[wd=.45\paperwidth,ht=2.25ex,dp=1ex,left]{title in head/foot}%
          \usebeamerfont{title in head/foot}\hspace*{2ex}\insertshorttitle
        \end{beamercolorbox}%
        \begin{beamercolorbox}[wd=.10\paperwidth,ht=2.25ex,dp=1ex,right]{title in head/foot}%
          \usebeamerfont{title in head/foot}\insertframenumber{} / \inserttotalframenumber\hspace*{2ex}
        \end{beamercolorbox}%
      }%
      \vskip0pt%
    }
---

# Introdução

## Contexto

### Contexto e motivação

- LLMs dominam o debate, mas têm **alto custo computacional e ambiental** ("IA Verde")
- Encoders da família BERT: menor latência e custo, ótimos em tarefas estruturadas como o **QA extrativo**
- Viés para o inglês: o português está na **Classe 4** (recursos moderados) da taxonomia de Joshi et al.
- **ModernBERT**: contexto de até **8192 tokens** (BERT original: 512)

### Problema de pesquisa e hipóteses

::: block
#### Problema
Até que ponto o **alinhamento linguístico** (monolíngue vs. multilíngue) e o **tamanho do texto de entrada** influenciam o desempenho de modelos ModernBERT em QA extrativo em português?
:::

- **H1:** modelos nativos em português superam os multilíngues em Exact Match e F1
- **H2:** janelas estendidas permitem compreender textos longos sem perda de precisão

## Objetivos

### Objetivos

**Geral:** investigar experimentalmente a influência do alinhamento linguístico e do tamanho da entrada em QA extrativo em português.

**Específicos:**

- Implementar um ambiente experimental de ajuste fino e avaliação
- Selecionar modelos monolíngues e multilíngues da família ModernBERT
- Variar o tamanho da entrada sob condições controladas
- Avaliar com Exact Match (EM) e token-level F1
- Confrontar os resultados com as lacunas da literatura

# Fundamentação

## Modelos

### Transformers e modelos encoder

- Transformers (Vaswani et al., 2017) trocam recorrência por **autoatenção**:

$$\text{Attention}(Q,K,V)=\text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

- Três famílias: encoder-decoder, **decoder** (LLMs) e **encoder** (classificação e extração)
- BERT: pré-treino com *Masked Language Modeling* + ajuste fino supervisionado

<!-- IMAGEM (opcional): Figura 1 (arquitetura do transformer) ou Figura 4 (linha do tempo dos transformers).
![Arquitetura do transformer original](figuras/fig1_transformer.png){ width=45% }
-->

### ModernBERT e contexto longo

- BERT limita-se a 512 tokens: atenção custa $\mathcal{O}(n^2 \cdot d)$ em tempo e $\mathcal{O}(n^2)$ em espaço
- **ModernBERT** (Warner et al., 2024): Flash Attention, RoPE e camadas de atenção global/local alternadas, chegando a **8192 tokens**
- *Lost in the Middle* (Liu et al., 2023): a retenção degrada quando a evidência está no meio de contextos longos
- Hipótese de partida: a bidirecionalidade dos encoders pode mitigar esse efeito

## Idioma

### Fatores linguísticos

\small

| Classe | Exemplos | Nº de idiomas |
|:--:|:------------------------|--:|
| 0 | Dahalo, Warlpiri, Bora | 2191 |
| 1 | Cherokee, Navajo, Fijian | 222 |
| 2 | Zulu, Lao, Irish | 19 |
| 3 | Indonésio, Ucraniano, Hebraico | 28 |
| **4** | **Português**, Russo, Holandês | **18** |
| 5 | Inglês, Espanhol, Alemão | 7 |

\normalsize

- "Maldição da multilingualidade": parâmetros compartilhados limitam o desempenho por idioma
- Modelos nativos (NorBERTo, BERTomelo) dedicam toda a capacidade ao português

## QA extrativo

### QA extrativo

:::::: columns
::: column
- O modelo **extrai do contexto** o trecho que responde à pergunta
- Entrada: `[CLS] Pergunta [SEP] Contexto [SEP]`
- Vetores de início e fim dão a probabilidade de cada token delimitar a resposta
- SQuAD v2.0: sem resposta é modelado pelo `[CLS]` e um limiar $\tau$
:::
::: column
::: block
#### Exemplo (SQuAD)
*Contexto:* "...A precipitação se forma quando pequenas gotículas se aglutinam..."

*Pergunta:* O que faz a precipitação cair?

*Resposta:* **gravidade**
:::
:::
::::::

# Revisão

## RSL

### Revisão sistemática da literatura

:::::: columns
::: column
**Questões de pesquisa**

- QP1: estado da arte em QA extrativo
- QP2: alinhamento entre pré-treino e ajuste fino
- QP3: desempenho de encoders em português
- QP4: influência do tamanho do texto
:::
::: column
**Método**

- Framework **PICOC**
- Bases: Springer Link e ACL Anthology
- 3 strings de busca
- Critérios de inclusão e exclusão
- Leitura integral com 5 perguntas de qualidade
:::
::::::

### Seleção dos estudos

:::::: columns
::: column
| Etapa | Nº |
|:-------------------------|--:|
| Identificados | 394 |
| Sem duplicatas | 389 |
| Após título/resumo | 39 |
| **Incluídos** | **16** |
:::
::: column
| Busca | Achados | Lidos | Aceitos |
|:----------|--:|--:|--:|
| Springer 1 | 98 | 25 | 10 |
| ACL | 46 | 4 | 2 |
| Springer 2 | 250 | 10 | 4 |
:::
::::::

<!-- IMAGEM (recomendada): Figura 8 (fluxograma de seleção), no lugar das tabelas acima, ou Figura 7 (gráfico por base).
![Fluxograma de seleção dos estudos](figuras/fig8_fluxograma.png){ width=60% }
-->

### Principais achados da literatura

- Encoders mantêm **superioridade em QA extrativo** com menor latência, menor custo e maior robustez contra alucinações
- O **alinhamento entre o idioma de pré-treino e o de teste** é determinante para a precisão
- Janelas longas sofrem com *Lost in the Middle*, mas a bidirecionalidade pode mitigar
- **Lacuna:** poucas avaliações empíricas de ModernBERT em QA de **longo contexto em português**

# Metodologia

## DSR

### Design Science Research

Pesquisa **aplicada, exploratória e descritiva**, estruturada em DSR:

1. **Identificação do problema:** revisão da literatura e lacuna
2. **Objetivos do artefato:** ambiente experimental controlado
3. **Desenvolvimento:** dados, infraestrutura, treino e inferência
4. **Avaliação:** EM e token-level F1 (biblioteca *evaluate*)
5. **Apresentação dos resultados:** tabelas, gráficos e discussão crítica

# Projeto

## Artefato

### Pipeline experimental

\small

| 1. Dados | 2. Pré-processamento | 3. Ajuste fino | 4. Avaliação |
|:--------------|:--------------|:--------------|:--------------|
| QA extrativo em português, esquema único | Tokenização, janelas com *stride*, mapeamento caractere para token | NorBERTo e mmBERT com camada de início e fim | Melhor trecho entre janelas; EM e F1 |

\normalsize

**Stack:** Python, PyTorch, Hugging Face (Transformers, Datasets, Evaluate), Google Colab Pro (GPU A100) e Git.

<!-- IMAGEM (opcional): Figura 9 (pipeline experimental), no lugar da tabela acima.
![Pipeline experimental do projeto](figuras/fig9_pipeline.png){ width=90% }
-->

### Modelos avaliados

\small

| | NorBERTo-base | mmBERT-base |
|:----------------------|:-------------|:-------------|
| Arquitetura | ModernBERT | ModernBERT |
| Camadas / dim. / cabeças | 22 / 768 / 12 | 22 / 768 / 12 |
| Parâmetros totais | +/- 150 mi | 307 mi |
| Vocabulário | 50.368 | 256.000 |
| Contexto máximo | 8192 tokens | 8192 tokens |
| Cobertura | Português (BR) | 1800+ idiomas |

\normalsize

Mesma estrutura interna: a diferença de parâmetros vem quase toda do vocabulário.

## Experimentos

### Desenho experimental

:::::: columns
::: column
::: block
#### Q1: modelo nativo vs. multilíngue
NorBERTo (T1) e mmBERT (T2), ambos ajustados e avaliados em português, com 512 tokens
:::
:::
::: column
::: block
#### Q2: janela de contexto
NorBERTo com **512**, **2048** e **8192** tokens; janelas sobrepostas (`doc_stride` = 128)
:::
:::
::::::

**Hiperparâmetros (iguais em todas as configurações):** taxa de aprendizado $2\times10^{-5}$, 3 épocas, lote efetivo 128, *weight decay* 0,01, bfloat16; checkpoint de menor perda de validação.

### Dados e métricas

- SQuAD v2 em português (com perguntas sem resposta); verificação dos *spans* de resposta
- Divisão **por contexto**, com partições fixas e verificação de ausência de vazamento
- Janelas geradas **depois** da divisão

$$\text{EM}=\frac{1}{N}\sum_{k=1}^{N}\max_r \mathbb{1}\left[\text{norm}(\hat a_k)=\text{norm}(a_k^{(r)})\right]$$

$$P=\frac{n_\cap}{n_{\hat a}},\quad R=\frac{n_\cap}{n_a},\quad F_1=\frac{2PR}{P+R}$$

# Resultados

## Piloto

### Experimento piloto

\small

| Parâmetro | Especificação |
|:--------------------|:---------------------------------|
| Modelo base | jhu-clsp/mmBERT-base |
| Dados | SQuAD v2.0 em **inglês** (130.319 exemplos) |
| Comprimento máximo | 8.192 tokens |
| Ambiente | GPU NVIDIA A100 (Google Colab) |
| Artefato publicado | jidoren/mmbert-squad-v2 (Hugging Face Hub) |

\normalsize

Objetivo: validar a viabilidade técnica do pipeline e conhecer o mmBERT.

### Diagnóstico do piloto

- Pipeline **estável**: sequências de 8192 tokens sem estouro de memória
- **Transferência zero-shot** (inglês para português): spans incompletos ou imprecisos
- Observação **qualitativa**: ainda sem EM e F1 em português
- O piloto antecedeu a RSL, então não usou modelos nem dados nativos em português

**Consequência:** redirecionamento para modelos e dados em português e comparação controlada.

<!-- IMAGEM (recomendada): print de um exemplo de inferência do modelo jidoren/mmbert-squad-v2 com pergunta e contexto em português mostrando o span impreciso.
![Exemplo de inferência em português com span impreciso](figuras/piloto_inferencia.png){ width=70% }
-->

# Conclusão

## Fechamento

### Conclusões do TCC I

- Fundamentação teórica consolidada (Transformers, ModernBERT, QA extrativo)
- RSL com PICOC: **16 estudos** a partir de 394 registros
- Metodologia DSR e protocolo experimental definidos
- Piloto: pipeline estável e indício de que o **alinhamento nativo importa**

### Limitações

- NorBERTo e mmBERT diferem em corpus, vocabulário e tokenizador: a comparação não isola o efeito de ser multilíngue
- Tokenização mais segmentada em idiomas menos representados
- Possível ruído, caso o conjunto precise de tradução automática
- Execução única por configuração: diferenças pequenas exigem cautela
- Resultados válidos para os dados e variantes avaliados

### Próximos passos (TCC II)

1. Preparar e particionar os dados em português
2. Configurar NorBERTo e mmBERT sob condições controladas
3. Executar Q1 (nativo vs. multilíngue) e Q2 (512, 2048, 8192)
4. Analisar EM, F1, memória e latência
5. Redigir a monografia final e defender (Jan a Jun de 2027)

<!-- IMAGEM (recomendada): print da Tabela 11 (cronograma de Set/2026 a Jun/2027).
![Cronograma](figuras/tab11_cronograma.png){ width=85% }
-->

### Obrigado!

\begin{center}
\Large Perguntas?

\normalsize
Victor Hugo Bitencourt
\end{center}
