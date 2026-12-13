---
title: "AVALIAÇÃO SOBRE CAPACIDADE DE TRANSFERÊNCIA TRANSLÍNGUE EM INFERÊNCIA DE MODELOS DE LINGUAGEM MODERNBERT"
subtitle: "VOLTADA PARA QA EXTRATIVO DE LONGO CONTEXTO"
author:
  - "TCCI - Victor Hugo Bitencourt"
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

## Contextualização

### Contextualização e motivação

- Os grandes modelos de linguagem generativos (LLMs) predominam na pesquisa em Processamento de Linguagem Natural (PLN), mas demandam **elevado custo computacional e energético** (Deshpande et al., 2026)
- Modelos *encoder-only*, como o BERT (classificam ou extraem informações de um texto, sem gerar texto novo), atendem a tarefas estruturadas com **menor custo e latência**
- A pesquisa em PLN concentra-se no inglês: o português situa-se na **Classe 4** (recursos moderados) da taxonomia de Joshi et al. (2021)
- O ModernBERT amplia a janela de entrada de 512 para **8192 tokens**, o que abre a possibilidade de processar documentos longos

## Problema

### Problema de pesquisa e hipóteses

::: block
#### Problema de pesquisa
Até que ponto o **alinhamento linguístico** (modelos monolíngues em português *versus* multilíngues) e o **tamanho do texto de entrada** influenciam o desempenho de modelos BERT e ModernBERT em *Question Answering* (QA) extrativo em português?
:::

- **H1:** modelos nativos ou fortemente adaptados ao português apresentam desempenho superior ao de modelos multilíngues em *Exact Match* (EM) e F1
- **H2:** janelas de contexto estendidas permitem processar textos mais longos sem perda de precisão na extração de respostas

## Objetivos

### Objetivos

::: block
#### Objetivo geral
Investigar experimentalmente a influência do alinhamento linguístico e do tamanho do texto de entrada no desempenho de modelos baseados em BERT em QA extrativo em português.
:::

**Objetivos específicos**

- Implementar um ambiente experimental de ajuste fino e avaliação
- Selecionar modelos monolíngues e multilíngues da arquitetura ModernBERT
- Variar o tamanho da entrada sob condições controladas
- Avaliar os resultados com EM e F1
- Confrontar os resultados com as lacunas identificadas na literatura

# Fundamentos

## Conceitos

### Transformers e modelos encoder

![Fonte: Dilmegani, 2022](./images/dilmeganifine.png){width=80%}

<!-- IMAGEM (opcional): Figura 5 (pré-treinamento e ajuste fino) ou Figura 1 (arquitetura do transformer).
![Etapas de treinamento](figuras/fig5_treinamento.png){ width=45% }
-->

### Question Answering extrativo

- Subtarefa de compreensão de leitura por máquina: dados um texto e uma pergunta, o modelo **identifica o trecho** que contém a resposta
- Saída: posições de início e fim da resposta no texto
- No SQuAD v2.0, parte das perguntas **não possui resposta** no texto, e o modelo deve indicar essa ausência

::: block
#### Exemplo (SQuAD)
**Texto:** "...precipitação é qualquer produto da condensação do vapor de água atmosférico que cai sob a ação da **gravidade**..."

**Pergunta:** O que faz a precipitação cair? **Resposta:** gravidade
:::

<!-- IMAGEM (recomendada): Figura 6 da monografia, com o trecho da resposta destacado.
![Exemplo de QA extrativo](figuras/fig6_exemplo_qa.png){ width=75% }
-->

### ModernBERT e janela de contexto

- **Janela de contexto:** quantidade máxima de texto processada de uma só vez
- BERT original: **512 tokens**, pois o custo da atenção cresce de forma quadrática com o tamanho da sequência
- ModernBERT (Warner et al., 2024): *Flash Attention*, codificação posicional rotativa (RoPE) e alternância de atenção global e local, chegando a **8192 tokens**
- *Lost in the Middle* (Liu et al., 2023): evidências no meio de contextos longos tendem a ser menos aproveitadas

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

- Taxonomia de Joshi et al. (2021): seis classes de disponibilidade de recursos, com o português na **Classe 4**
- Modelos multilíngues dividem capacidade entre muitos idiomas (a chamada "maldição da multilingualidade")
- Modelos nativos, como NorBERTo e BERTomelo, concentram vocabulário e parâmetros no português (Silva et al., 2026; Oliveira et al., 2026)
- **Lacuna:** faltam avaliações de **longo contexto em português**

# Revisão

## RSL

### Revisão sistemática: método

:::::: columns
::: column
**Questões de pesquisa**

- QP1: estado da arte em QA extrativo
- QP2: efeito do alinhamento entre pré-treinamento e ajuste fino
- QP3: desempenho de encoders monolíngues e multilíngues em português
- QP4: influência do tamanho do texto
:::
::: column
**Procedimento**

- Framework **PICOC**
- Bases: Springer Link e ACL Anthology
- Três strings de busca
- Critérios de inclusão e exclusão
- Leitura integral com cinco perguntas de qualidade
:::
::::::

### Revisão sistemática: seleção e achados

:::::: columns
::: column
| Etapa | Artigos |
|:--------------------------|--:|
| Registros identificados | 394 |
| Sem duplicatas | 389 |
| Após título e resumo | 39 |
| **Incluídos** | **16** |
:::
::: column
**Achados**

- Encoders mantêm desempenho superior em QA extrativo, com menor custo
- O alinhamento entre idioma de pré-treinamento e de teste é determinante
- Contextos longos podem degradar a extração
:::
::::::

<!-- IMAGEM (recomendada): Figura 8 (fluxograma de seleção) no lugar da tabela, ou Figura 7 (gráfico por base).
![Fluxograma de seleção dos estudos](figuras/fig8_fluxograma.png){ width=60% }
-->

# Metodologia

## DSR

### Design Science Research

Pesquisa **aplicada, exploratória e descritiva**, conduzida segundo a *Design Science Research* (Dresch et al., 2015):

\small

| Etapa | Atividade neste trabalho |
|:---------------------|:--------------------------------------|
| 1. Identificação do problema | Revisão da literatura e identificação da lacuna |
| 2. Objetivos do artefato | Ambiente experimental controlado |
| 3. Desenvolvimento | Dados, infraestrutura, treinamento e inferência |
| 4. Avaliação | EM e F1 em subconjunto de validação isolado |
| 5. Apresentação | Tabelas, gráficos e discussão crítica |

\normalsize

# Projeto

## Artefato

### Arquitetura do artefato

\begin{center}
Dados $\rightarrow$ Pré-processamento $\rightarrow$ Ajuste fino $\rightarrow$ Avaliação
\end{center}

- **Dados:** QA extrativo em português, em esquema único
- **Pré-processamento:** tokenização e divisão de contextos longos em janelas sobrepostas
- **Ajuste fino:** NorBERTo e mmBERT, com os mesmos hiperparâmetros
- **Avaliação:** seleção do melhor trecho entre as janelas; cálculo de EM e F1

**Tecnologias:** Python, PyTorch, Hugging Face (Transformers, Datasets, Evaluate) e GPU NVIDIA A100 (Google Colab Pro).

### Dados e métricas

**Dados:** versão em português do SQuAD v2 (com perguntas sem resposta).

- Verificação das posições das respostas
- Divisão **por contexto**, com partições fixas, para evitar vazamento de dados entre treino, validação e teste

**Métricas** (biblioteca *Evaluate*):

- ***Exact Match* (EM):** proporção de respostas idênticas à referência
- **F1:** sobreposição de tokens entre a resposta prevista e a referência

### Desenho experimental

\small

| | Q1: alinhamento linguístico | Q2: janela de contexto |
|:-----------|:--------------------|:--------------------|
| Comparação | NorBERTo (nativo) e mmBERT (multilíngue) | NorBERTo com 512, 2048 e 8192 tokens |
| Fator variado | Pré-treinamento | Comprimento máximo da entrada |
| Mantido fixo | Dados, partições e hiperparâmetros | Modelo, dados, partições e hiperparâmetros |
| Medida | EM e F1 no conjunto de teste | EM e F1 no conjunto de teste |

\normalsize

**Hiperparâmetros:** taxa de aprendizado $2\times10^{-5}$, 3 épocas, lote efetivo de 128, *bfloat16*, **sobreposição de janelas de 128 tokens**

# Resultados

## Piloto

### Experimento piloto

\small

| Parâmetro | Especificação |
|:--------------------|:---------------------------------|
| Modelo base | jhu-clsp/mmBERT-base |
| Dados de ajuste fino | SQuAD v2.0 em inglês (130.319 exemplos) |
| Comprimento máximo | 8.192 tokens |
| Ambiente | GPU NVIDIA A100 (Google Colab) |
| Publicação | jidoren/mmbert-squad-v2 (Hugging Face Hub) |

\normalsize

**Objetivo:** validar a viabilidade técnica do pipeline com sequências longas

### Experimento piloto

![Fonte: o autor (2026)](./images/mmbert.png)

# Conclusão

## Fechamento

### Conclusões e limitações

**Etapa concluída (TCC I)**

- Fundamentação teórica e revisão sistemática (16 estudos, a partir de 394 registros)
- Delineamento metodológico (DSR) e protocolo experimental
- Piloto com viabilidade técnica comprovada

**Limitações**

- Piloto não fez particionamento cuidadoso do dataset, a fim de evitar vazamento de dados
- Piloto ter somente utilizado modelo mmBERT
- Piloto sem métricas formais

### Cronograma (TCC II)


\begin{center}
\scriptsize
\def\bu{$\bullet$}
\setlength{\tabcolsep}{2pt}
\setbox0=\hbox{%
\begin{tabular}{l*{10}{c}}
\hline
\textbf{Atividade} & \textbf{Set} & \textbf{Out} & \textbf{Nov} & \textbf{Dez} & \textbf{Jan} & \textbf{Fev} & \textbf{Mar} & \textbf{Abr} & \textbf{Mai} & \textbf{Jun} \\
 & \textbf{26} & \textbf{26} & \textbf{26} & \textbf{26} & \textbf{27} & \textbf{27} & \textbf{27} & \textbf{27} & \textbf{27} & \textbf{27} \\
\hline
Revisão bibliográfica & \bu & \bu & \bu &  &  &  &  &  &  &  \\[0.5ex]
\vtop{\hbox{Definição de modelos,}\hbox{\textit{datasets} e tecnologias}} &  & \bu & \bu &  &  &  &  &  &  &  \\[0.5ex]
\vtop{\hbox{Escrita e defesa da}\hbox{monografia parcial}} &  &  & \bu & \bu &  &  &  &  &  &  \\[0.5ex]
\vtop{\hbox{Preparação dos dados em}\hbox{português e \textit{pipeline}}\hbox{definitivo}} &  &  &  & \bu & \bu &  &  &  &  &  \\[0.5ex]
\vtop{\hbox{Avaliação da transferência}\hbox{translingue: NorBERTo}\hbox{vs. mmBERT (Q1)}} &  &  &  &  & \bu & \bu & \bu &  &  &  \\[0.5ex]
\vtop{\hbox{Avaliação do impacto da}\hbox{janela de contexto (Q2)}} &  &  &  &  &  & \bu & \bu & \bu &  &  \\[0.5ex]
\vtop{\hbox{Análise dos resultados e}\hbox{consolidação}} &  &  &  &  &  &  & \bu & \bu &  &  \\[0.5ex]
Escrita da monografia final &  &  &  &  &  &  & \bu & \bu & \bu &  \\[0.5ex]
\vtop{\hbox{Apresentação e defesa da}\hbox{monografia final}} &  &  &  &  &  &  &  &  & \bu & \bu \\[0.5ex]
\hline
\end{tabular}}
\ifdim\wd0>\textwidth
  \resizebox{\textwidth}{!}{\box0}%
\else
  \box0%
\fi
\par\vspace{0.8ex}
\tiny Fonte: o autor (2026).
\end{center}

### Considerações finais

\begin{center}
\Large Obrigado!

\end{center}
