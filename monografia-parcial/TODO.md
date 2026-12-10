# STATUS DO PROJETO

A fundamentação teórica é um dump de referências com texto livre. A quantidade de referências está satisfatória para o padrão da instituição. As demais seções não foram revisadas, tendo texto copiado do anteprojeto. A revisão sistemática foi realizada, mas falta trazer seu relato ao texto.

# POLÍTICAS

A escrita de textos por agentes deve seguir diretrizes muito claras. Deve-se ser objetivo e evitar frases anafóricas, repetições e adjetivação excessiva. Priorize a precisão. NÃO use travessões. Utilize estruturação por itens quando fizer sentido, pois aumenta a legibilidade, mas evite quando não fizer sentido. Evite sequências de frases pequenas e desconexas na forma: utilize períodos completos e largamente autossuficientes, e se for ligar períodos, utilize estruturas conectoras como advérbios para tornar a concatenação de ideias boa.

# PLANO

- [x] 1. Fundamentação

    - [x] 1.1 Limpar a fundamentação teórica, removendo o que pertence à introdução e demais seções e reconduzindo esses textos às seções apropriadas.

    - [x] 1.2 Estruturar a fundamentação teórica e demais seções existentes em seções e subseções.

    - [x] 1.1 Referências para fundamentar, está suficiente? Que afirmações seria bom fundamentar com referências?
        * Avaliação: A quantidade e a qualidade das referências cobrem bem os pilares da fundamentação.
        * Afirmações que necessitam de suporte bibliográfico direto e **sugestões de referências**:
          1. **Custos computacionais e limitações sequenciais de RNNs e LSTMs:**
             * *Sugestão de referência:* Hochreiter, S., & Schmidhuber, J. (1997). *Long Short-Term Memory*. Neural Computation, 9(8), 1735–1780. (Ou obra geral de Jurafsky & Martin, *Speech and Language Processing*).
          2. **Taxonomia funcional das três categorias de Transformers (Encoder-Decoder, Decoder, Encoder):**
             * *Sugestão de referência:* Vaswani, A. et al. (2017). *Attention Is All You Need*. NeurIPS; ou Zhao, W. X. et al. (2023). *A Survey of Large Language Models*.
          3. **Vantagens operacionais de modelos Encoder-Only versus LLMs gerativos (imunidade a alucinações em QA extrativo):**
             * *Sugestão de referência:* Devlin, J. et al. (2019). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*. NAACL; combinado com artigos comparativos recentes como Deshpande et al. (2026).
          4. **Impacto do ruído e perda de atenção em janelas de contexto longas ("Lost in the Middle"):**
             * *Sugestão de referência:* Liu, N. F. et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts*. arXiv:2307.03172; e Warner et al. (2024) sobre o ModernBERT.
          5. **Contextualização histórica inicial da evolução do PLN no século 20:**
             * *Sugestão de referência:* Caseli, H. de M., & Nunes, M. das G. V. (Orgs.). (2023). *Processamento de Linguagem Natural: Conceitos, Técnicas e Aplicações em Português* (Livro BPLN).

    - [x] 1.2 Que imagens seria bom coletar para o trabalho para até o referencial teórico? Falta alguma?

    - [x] 1.3 Seção de Revisão Bibliográfica, *ampla e profunda,* para o TCC1, foi realizada.

    - [x] 1.4 Revisão bibiográfica estabeleceu o Estado da Arte e contextualizou o projeto. (N/A)

    - [x] 1.5 Revisão bibliográfica trouxe referências apropriadas (N/A)

    - [x] 1.6 Revisão resultou em trabalhos correlatos (selecionar os trabalhos a serem citados como correlatos)

    - [x] 1.7 Problema de pesquisa bem delineado

    - [x] 1.8 Hipóteses descritas brevemente no texto

    - [x] 1.9 Adicionar ao texto: *benchmarks* públicos (NA)

    - [x] 1.10 Organizacoes e individuos sobre o assunto em questao na introducao, especialmente na pesquisa científica

    - [x] 1.11 Dados estatísticos sobre o tema
        * Avaliação e diretrizes para inserção:
          1. **O que incluir:** Dados analíticos sobre o crescimento do PLN, adoção de Transformers, disparidade de recursos/dados em português versus inglês, e métricas de eficiência/custo entre modelos Encoder-Only e LLMs gerativos.
          2. **O que evitar:** Dados genéricos de mercado sem ligação direta com o problema de pesquisa ou recuperação de informação.
          3. **Como estruturar:** Inserir 1 a 2 parágrafos concisos na Introdução apoiados em relatórios de referência ou surveys recentes (ex: Stanford AI Index ou estudos sobre PLN em português), destacando a relevância quantitativa e o gargalo de recursos no idioma.

    - [x] 1.12 Avaliar se as informações trazidas contém as reflexões relacionadas na medida certa, onde é pertinente.
        * Avaliação: Concluído. Os capítulos de Introdução, Fundamentação Teórica e Metodologia foram revisados e apresentam profundidade conceitual, rigor matemático e alinhamento crítico na medida certa, equilibrando objetividade e clareza analítica exigidas em TCC 1, sem prolixidade excessiva.

    - [x] 1.13 Trazer transparência, com pontos fortes e fracos sobre o que é trazido.

    - [x] 1.14 Embasar o fine-tuning de forma mais apropriada, inclusive sobre tokenizacao

    - [x] 1.15 Avaliar mudanças propostas pelo professor da disciplina (feedback I): questões de pesquisa ao invés de hipóteses

    - [x] 1.16 Evite usar a palavra "conclui-se" na justificativa, so tirar ta bom (Hugo)

    - [x] 1.16 "no âmbito da pesquisa científica" o parágrafo foi basicamente repetido praticamente (Hugo)

    - [x] 1.17 REFERENCIAR AS FIGURAS EM TEXTO É OBRIGATÓRIO (Hugo)

- [x] 2. Relevância

    - [x] 2.1 Referências para trazer relevância, está suficiente?

    - [x] 2.2 A proposta consegue realmente transmitir a relevância?

- [ ] 3. Metodologia

    - [x] 3.1 Tanto Alysson e Cafe seguem o mesmo modelo engessado: identificacao do problema, definicao dos objetivos do artefato, desenvolvimento do artefato, avaliacao do artefato, apresentacao dos resultados obtidos. Assegure que a seção da metodologia contempla todos estes.

    - [ ] 3.1 Diagramas de projeto contemplados

    - [x] 3.1 Descrição do projeto com metodologia: tipo de pesquisa, etc

    - [ ] 3.2 Avaliar se todas as bibliotecas, *frameworks* e tecnologias foram detalhadas no texto metodologicamente

    - [ ] 3.1 Problema de pesquisa + contextualização do tema coerente com o objeto de pesquisa e objetivos do trabalho

    - [x] 3.2 De forma clara, objetivos do trabalho, justificativas e contribuições

    - [ ] 3.3 Requisitos, arquitetura e componentes claros e consistentes

    - [ ] 3.4 Ambiente de experimentação e desenvolvimento alinhado com o objeto da pesquisa

    - [ ] 3.5 Ferramentas de execução, implementação e validação bem estabelecidas, disponíveis e justificadas

    - [ ] 3.6 Pesquisa exploratória ou prova de conceito usando um protótipo, com plano de testes e validação claro e coerente aos objetivos do trabalho.

    - [ ] 3.7 Exequibilidade: metodologia apresentada e adequada, assim como cronograma factível?

    - [x] 3.8 Checar normas ABNT

    - [ ] 3.9 Resultados esperados

    - [ ] 3.10 Resultados preliminares

    - [x] 3.11 Avaliação final de transparência e honestidade intelectual (NA)

- [ ] 4. Ajustes finais

    - [ ] 4.1 Conclusão

    - [ ] 4.2 Resumo e *abstract*

    - [ ] 4.3 Lista de siglas

    - [ ] 4.4 Opiniões finais da IA

    - [ ] 4.5 Avaliar se houve informação perdida, como referências, no processo de limpeza dos textos com IA

- [ ] 4. Dependências

    - [ ] 4.1 Feedback de IAs embasado com contexto (Claude Hugo)

    - [ ] 4.2 Feedback orientador final

    - [x] 4.3 Feedback professor da disciplina
