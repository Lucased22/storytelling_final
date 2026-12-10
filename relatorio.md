# Storytelling com dados — Grupo 


## 1. Identificação
- Membros: Karen Juliana Báez González (22551695), Lucas Eduardo Siqueira dos Santos (22251137), Luna Veiga Horta Braga (22551154), Samuel Davi Silva de Lima Chagas (22352935)
- Tema da base: relação entre o orçamento de produção de filmes e sua recepção (bilheteria, nota do público e da crítica). Base `cinema_orcamento_recepcao` (TMDB + OMDb + Letterboxd).
- Houve ampliação da base? Não.
- Link do vídeo (não listado): https://youtu.be/a_KLmF0VQGI?si=FCT4VVkQRUBpqUH5


## 2. Pergunta, persona e Big Idea

- Pergunta norteadora: com as informações disponíveis antes da estreia, é possível prever quanto um filme vai faturar e se ele será bem avaliado? E em qual dessas previsões o orçamento ajuda mais?
- Persona: Carla, 38 anos, sócia de uma produtora audiovisual em Manaus, que precisa decidir quanto investir em seu primeiro longa-metragem. Conhece direção e gestão de orçamento, mas não análise de dados.
- Big Idea (uma frase): dinheiro compra bilheteria, não aplauso: entre os grandes sucessos, o orçamento ajuda a prever o faturamento, mas quase nada a nota do público.
- ABT:
  - E: os estúdios investem orçamentos cada vez maiores, esperando bilheteria e boa avaliação,
  - MAS: entre os maiores sucessos, os filmes baratos são os mais bem avaliados (68% contra 54% dos caros),
  - PORTANTO: faturamento e avaliação são problemas distintos, e o orçamento só ajuda a prever o primeiro.


# 3. Storyboard

| # | Tempo | Ato | O que é dito (resumo) | Gráfico | Origem |
|---|---|---|---|---|---|
| 1 | 0:00–0:10 | Gancho | O grupo se apresenta e anuncia o tema: orçamento, bilheteria e avaliação de filmes. | Sem gráfico (capa) | — |
| 2 | 0:10–0:30 | Gancho | A ideia surgiu numa conversa do grupo que chegou ao Letterboxd, onde cada um comparou os filmes que já viu. | Sem gráfico (ilustração do grupo e logo do Letterboxd) | — |
| 3 | 0:30–0:52 | Gancho | Toy Story custou US$ 30 mi e tem nota 8,3; Avatar: O Caminho da Água custou US$ 460 mi e tem nota 7,5. Mais dinheiro faz um filme melhor? | Sem gráfico (dois pôsteres com orçamento e nota) | — |
| 4 | 0:52–1:08 | Contexto | Apresenta a Carla, sócia de uma produtora em Manaus, que decide quanto investir no primeiro longa. | Sem gráfico (cartão da persona) | — |
| 5 | 1:08–1:25 | Contexto | A dúvida da Carla: prever faturamento e nota, e saber em qual das duas o orçamento ajuda mais. | Sem gráfico (perguntas) | — |
| 6 | 1:25–1:55 | Contexto | Cerca de mil filmes de maior faturamento, de 1939 a 2026, todos acima de US$ 200 mi; metade fatura até US$ 351 mi. | Histograma do faturamento: "72% dos sucessos faturaram menos de US$ 500 mi; só 7% passam de US$ 1 bi". | `figures/h1_distribuicao_faturamento.png` (`02_modelagem.ipynb`, seção 11, célula 39) |
| 7 | 1:55–2:32 | Contexto | Filmes baratos (até US$ 50 mi) têm mediana de US$ 274 mi; caros (acima de US$ 150 mi), US$ 654 mi: 2,4 vezes mais. | Histogramas do faturamento, baratos × caros, em % do grupo. | `figures/v1_orcamento_faturamento.png` (`02_modelagem.ipynb`, seção 11, célula 41) |
| 8 | 2:32–3:05 | Tensão | Bem avaliado é nota IMDb 6,8 ou mais: 68% dos baratos e 54% dos caros. Orçamento maior acompanha bilheteria, não avaliação. | Histogramas da nota IMDb, baratos × caros: "Mas gastar mais não compra aplauso: os filmes baratos têm notas mais altas". | `figures/v2_orcamento_aclamacao.png` (`02_modelagem.ipynb`, seção 11, célula 41) |
| 9 | 3:05–3:30 | Resolução | Dois modelos, programas que aprendem com exemplos: um estima o faturamento, o outro prevê se o filme será bem avaliado. Treino com cerca de 780 filmes, teste com quase 200. | Sem gráfico (cartões "Faturamento" e "Aclamação"). | `02_modelagem.ipynb`, seções 1, 2 e 6 |
| 10 | 3:30–3:57 | Resolução | Orçamento pesa 67% no faturamento e 6% na nota; duração e gênero acompanham a nota. É associação, não receita. | Barras de importância das variáveis nos dois modelos: "Orçamento pesa muito na bilheteria e quase nada na nota". | `figures/v3_peso_orcamento.png` (`02_modelagem.ipynb`, seção 11, célula 43) |
| 11 | 3:57–4:24 | Resolução | Faturamento: erro típico de cerca de 37% (uns US$ 94 mi), contra US$ 131 mi só com a média. Aclamação: acerta 7 em 10, contra 5 no acaso. | Dispersão do faturamento previsto × real: "O modelo acerta a tendência, mas erra bastante filme a filme". | `figures/v4_previsto_real.png` (`02_modelagem.ipynb`, seção 11, célula 45) |
| 12 | 4:24–4:47 | Resolução | Big Idea: dinheiro acompanha bilheteria, não aplauso. Faturamento e aclamação são problemas distintos. | Sem gráfico (E / MAS / PORTANTO). | — |
| 13 | 4:47–5:00 | Desfecho | Para a Carla: usar o orçamento para estimar a bilheteria, não para garantir aplauso. Cautela: conhecer os limites dos dados. | Sem gráfico (recomendação). | — |
| 14 | 5:00–5:33 | Desfecho | Limitações: só grandes sucessos, sem correção da inflação, associação e não causa, sem franquia, elenco ou diretor. | Sem gráfico (lista de limitações). | — |


## 4. Resultado e limitações

- Modelo que foi para o vídeo e por quê: os dois modelos supervisionados foram para o vídeo, um de regressão (faturamento) e um de classificação (nota IMDb ≥ 6,8, a mediana da base). Juntos mostram o contraste da história: o orçamento pesa muito em um e quase nada no outro. Ambos usam só informações conhecidas antes da estreia: orçamento, duração, gênero, idioma e data de lançamento. 
- Resultado em linguagem leiga (mesmos números do notebook):
  - Faturamento: o modelo erra, em média, cerca de 37% para mais ou para menos, o que equivale a uns US$ 94 milhões num filme típico. Usando só a média, o erro seria de US$ 131 milhões. O orçamento responde por 67% do peso da previsão.
  - Avaliação: o modelo acerta 7 em cada 10 filmes, contra 5 de uma escolha aleatória. O orçamento responde por apenas 6% do peso; duração e gênero acompanham mais a nota (dramas e filmes longos tendem a notas maiores, terror a menores).
  - Na EDA: 68% dos filmes baratos e 54% dos caros são bem avaliados; o faturamento típico dos caros é 2,4 vezes o dos baratos.
- Limitações:
  - A base reúne apenas grandes sucessos (acima de US$ 200 mi): não mostra filmes caros que fracassaram nem filmes do porte do da Carla.
  - Os valores não foram corrigidos pela inflação, e os filmes antigos da base são os clássicos que se mantiveram relevantes.
  - Os modelos mostram associação, não causa: aumentar a duração ou reduzir o orçamento não melhora a nota.
  - O modelo de faturamento subestima filmes acima de US$ 1 bilhão.
  - Os modelos não consideram franquia, elenco ou diretor.


## 5. Contribuições individuais

| Membro | O que fez |
|---|---|
| Karen | Participou da construção do notebook de EDA (`01_eda.ipynb`), revisão dos notebooks anteriores, apoio na elaboração dos slides, redigiu o relatório e realizou a publicação do vídeo no YouTube. |
| Lucas | Participou da construção do notebook de EDA (`01_eda.ipynb`) e dos ajustes nos gráficos da EDA, revisão dos notebooks anteriores e reestruturação do notebook de modelagem (`02_modelagem.ipynb`). |
| Luna | Participou da construção do notebook de EDA (`01_eda.ipynb`), elaboração dos slides da apresentação e gravação/narração do vídeo. |
| Samuel | Participou da construção do notebook de EDA (`01_eda.ipynb`), elaboração dos rascunhos dos notebooks de EDA e de modelagem e apoio na elaboração do roteiro do vídeo. |

**Narração do vídeo:** Luna Veiga Horta Braga.
