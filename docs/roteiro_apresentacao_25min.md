# Roteiro de Apresentação (25 minutos) — Entrega Nota 02

- **Data:** 11 de dezembro de 2026
- **Duração máxima:** 25 minutos (planejado para **22 minutos de fala + 3 minutos de margem/perguntas**)
- **Regra de ouro da banca:** deixar explícito (1) **quem implementa cada conjunto de classes nos diagramas UML**, (2) que **todos os 5 participam da implementação**, e (3) que os responsáveis por IA **explicam claramente os artigos científicos** (e todo o grupo domina os conceitos centrais).
- **Lembrete ético (CADD):** **NÃO** coloquem exemplos reais copiados do CSV do CADD nos slides — usem apenas exemplos sintéticos/ilustrativos!

---

## Cronograma Geral (22 min + 3 min de margem)

| Bloco | Tempo | Duração | Responsável | Conteúdo |
|---|---:|---:|---|---|
| 1. Abertura, Problema & Visão Geral | 00:00 – 03:00 | 3 min | **João Guilherme** | Título, equipe, problema no Reddit, visão geral do produto e Casos de Uso |
| 2. Coleta Reddit & Arquitetura de Dados | 03:00 – 06:30 | 3,5 min | **João Guilherme** | Pacote `ingestion` (UML), PRAW + fallback `.json`/CSV, cuidados éticos |
| 3. CADD, Pré-processamento & Baseline | 06:30 – 11:30 | 5 min | **Caio** | Artigo **Song et al. (CADD)** + Artigo **Davidson et al. (2017)** + Pacote `nlp_baseline` (UML) e protocolo de métricas/ablação |
| 4. Modelo Principal Contextual (HateBERT) | 11:30 – 16:00 | 4,5 min | **Alexandre** | Artigo **Caselli et al. (HateBERT)** + entrada `[Comment] [SEP] [Title+Body]` + Pacote `ai_model` (UML) e estratégia de treino em GPU |
| 5. Backend FastAPI + SQLite & Sequência | 16:00 – 19:00 | 3 min | **Davi Falsão** | Pacote `backend` (UML), Diagrama de Sequência completo, endpoints REST e banco SQLite |
| 6. Frontend React, Componentes & Cronograma | 19:00 – 22:00 | 3 min | **LaFrancesco** | Pacote `frontend` (UML), Diagrama de Componentes, fluxo do Dashboard e plano da Nota 03 |
| 7. Margem / Perguntas da Banca | 22:00 – 25:00 | 3 min | **Todos** | Respostas coordenadas pela equipe |

---

## Roteiro Slide a Slide (14 Slides)

### Slide 1 — Capa (00:00 – 00:30 | João Guilherme)
- **Visual:** Título (*Detecção Contextual de Discurso de Ódio em Comentários do Reddit*), nome completo dos 5 integrantes, disciplina IA - UFCG.
- **Fala:** Apresentar o tema e o objetivo: construir uma aplicação web que coleta comentários de posts/subreddits do Reddit em inglês e os classifica em 3 categorias considerando o contexto do post.

### Slide 2 — Motivação e Escopo (00:30 – 02:00 | João Guilherme)
- **Visual:** 2 problemas centrais + fluxo resumido em 3 passos (Entrada URL/Subreddit/CSV → IA Contextual → Dashboard).
- **Fala:**
  1. Por que **3 classes** (`Hate Speech`, `Offensive`, `Neutral`)? No Reddit, palavrões/gírias são comuns sem configurar discurso de ódio contra grupos protegidos.
  2. Por que **contexto do post**? Comentários curtos só ficam claros quando lidos junto ao título e corpo do post.
  3. Por que **inglês**? Maior disponibilidade de datasets contextuais do próprio Reddit e modelos pré-treinados específicos do domínio.

### Slide 3 — Diagrama de Casos de Uso + Visão da Divisão de Tarefas (02:00 – 03:00 | João Guilherme)
- **Visual:** Inserir `docs/diagramas_svg/03_casos_de_uso.svg` + mini-tabela das 5 frentes (deixando claro que **todos implementam código**).
- **Fala:** Mostrar os 2 atores (Usuário/Moderador e Pesquisador/Equipe) e apresentar as 5 frentes de implementação.

### Slide 4 — Frente 1: Coleta de Dados do Reddit (03:00 – 06:30 | João Guilherme)
- **Visual:** Recorte do pacote **`ingestion` (João Guilherme)** do Diagrama de Classes (`RedditDataSource`, `PrawRedditClient`, `JsonFallbackClient`, `CsvUploadReader`, `RedditPost`, `RedditComment`).
- **Fala:**
  - Explicar o padrão de interface `RedditDataSource`: permite trocar a fonte sem quebrar o restante do sistema.
  - Coleta primária via **PRAW** (API oficial OAuth do Reddit) e fallback automático via endpoint **`.json` público** + **upload de CSV** para garantir resiliência contra *rate limits*.
  - Mencionar a estrutura de dados coletada (`title`, `body`, lista de `comments`) alinhada ao dataset CADD e a preocupação ética de **não armazenar identidades de autores**.

### Slide 5 — Embasamento Teórico 1: Dataset CADD (*Song et al., CoNLL 2021*) (06:30 – 08:30 | Caio)
- **Visual:** Tabela de distribuição das 3 classes mapeadas (11.899 Neutral / 8.932 Offensive / 3.675 Hate Speech = 24.506 comentários) + exemplo **sintético** de `Title + Body + Comment`.
- **Fala (explicação do artigo):**
  - Song et al. (2021) criaram o **CADD**, um dataset de 24.506 comentários do Reddit com contexto explícito (`Title` + `Body` + `Comment`) e 6 níveis hierárquicos de rótulos (`L1` a `L6`).
  - Explicar o mapeamento da camada `L1` para nossas 3 classes (`Non-abusive` → `Neutral`; `Derogatory + Profanity` → `Offensive`; `Hate speech` → `Hate Speech`).
  - Justificar a escolha do CADD (melhor balanceamento — 48,6% / 36,4% / 15,0% — e rótulo explícito de `Hate speech`) e citar o cumprimento estrito das diretrizes éticas (sem redistribuição de trechos reais, sem desanonimização).

### Slide 6 — Embasamento Teórico 2: *Davidson et al. (ICWSM 2017)* (08:30 – 10:00 | Caio)
- **Visual:** Diagrama simples `Texto → TF-IDF (word/char n-grams) → Regressão Logística → 3 Classes`.
- **Fala (explicação do artigo):**
  - Davidson et al. (2017) mostraram que abordagens lexicais simples falham porque confundem **linguagem ofensiva** (xingamentos/palavrões) com **discurso de ódio** (ataque dirigido a grupos por raça, gênero, religião etc.).
  - Eles propuseram a separação em **3 classes** usando um classificador supervisionado com *n-gramas* TF-IDF e regressão logística.
  - Esse artigo embasa tanto nossa taxonomia de 3 classes quanto nosso **baseline clássico** (`BaselineClassifier`), que servirá de régua científica para provar o ganho real do HateBERT.

### Slide 7 — Frente 2: Pacote `nlp_baseline` no UML (10:00 – 11:30 | Caio)
- **Visual:** Recorte do pacote **`nlp_baseline` (Caio)** (`TextPreprocessor`, `CaddDatasetLoader`, `BaselineClassifier`, `ModelEvaluator`, `EvaluationReport`).
- **Fala:**
  - `TextPreprocessor`: anonimiza `u/username`, remove URLs/markdown preservando sinais relevantes.
  - `CaddDatasetLoader`: aplica os splits oficiais (70/10/20) e o mapeamento de `L1`.
  - `BaselineClassifier`: implementa a interface `HateSpeechClassifier` com TF-IDF + Regressão Logística (`class_weight="balanced"`).
  - `ModelEvaluator`: calcula **Macro-F1** (métrica principal), F1 por classe, matriz de confusão e compara modelos no estudo de ablação.

### Slide 8 — Embasamento Teórico 3: *HateBERT (Caselli et al., WOAH/ACL 2021)* (11:30 – 13:30 | Alexandre)
- **Visual:** Fluxo `BERT-base-uncased` → Re-treino MLM no corpus **RAL-E** (~1,5M comentários de comunidades banidas do Reddit) → **HateBERT** → Fine-tuning no **CADD**.
- **Fala (explicação do artigo):**
  - Caselli et al. (2021) mostraram que o BERT genérico (treinado em Wikipedia/BooksCorpus) não captura bem gírias, ironias e vocabulário tóxico de redes sociais.
  - Eles criaram o corpus **RAL-E** (~1,5 milhão de comentários de subreddits banidos por abuso/ódio) e re-treinaram o `bert-base-uncased` com *Masked Language Modeling*, gerando o **HateBERT**.
  - Nos experimentos do artigo, o HateBERT superou consistentemente o BERT genérico em múltiplos benchmarks de detecção de abuso e ódio — e é especialmente aderente ao nosso trabalho por ter sido treinado **no próprio Reddit**.

### Slide 9 — Frente 3: Pacote `ai_model` e Estratégia Contextual (13:30 – 16:00 | Alexandre)
- **Visual:** Recorte do pacote **`ai_model` (Alexandre)** (`HateSpeechClassifier`, `ContextualInputFormatter`, `HateBertTrainer`, `HateBertClassifier`, `PredictionResult`) + esquema `[CLS] Comment [SEP] Title + Body [SEP] (≤512 tokens)`.
- **Fala:**
  - Mostrar por que `[Comment]` vem **antes** de `[Title + Body]` na formatação: se o post for muito longo e estourar 512 tokens, o truncamento corta apenas o final do corpo do post, preservando 100% do comentário analisado.
  - Explicar o uso de `class weights` na `CrossEntropyLoss` para compensar os 15% de `Hate Speech`, otimizador `AdamW` e *early stopping* por Macro-F1 em GPU (Colab/Kaggle).
  - Explicar o **estudo de ablação**: treinar com e sem contexto do post para provar numericamente o ganho de usar `Title + Body`.

### Slide 10 — Diagrama de Classes Completo (Visão Integrada) (16:00 – 17:00 | Davi Falsão)
- **Visual:** Inserir `docs/diagramas_svg/01_diagrama_classes.svg` em tela cheia!
- **Fala:** Mostrar rapidamente como os 5 pacotes nomeados se conectam por interfaces limpas (`RedditDataSource`, `HateSpeechClassifier`) e introduzir o papel do Backend como orquestrador central.

### Slide 11 — Frente 4: Backend FastAPI + SQLite e Diagrama de Sequência (17:00 – 19:00 | Davi Falsão)
- **Visual:** Inserir `docs/diagramas_svg/02_diagrama_sequencia.svg` + destaque das classes do pacote **`backend` (Davi Falsão)** (`AnalysisController`, `AnalysisService`, `AnalysisRepository`, `AnalysisJob`, `ClassifiedComment`).
- **Fala:**
  - Percorrer o Diagrama de Sequência passo a passo: requisição do React → FastAPI → coleta com bloco `alt` (PRAW vs fallback `.json`) → pré-processamento → inferência em lote no HateBERT (ou Baseline) → persistência no SQLite → retorno JSON.
  - Explicar os endpoints REST (`/api/analyses/reddit`, `/api/analyses/csv`, `/api/analyses`, `/api/analyses/{id}`) e as 2 tabelas do SQLite (`analysis_jobs` e `classified_comments`).

### Slide 12 — Frente 5: Frontend React & Diagrama de Componentes (19:00 – 21:00 | LaFrancesco)
- **Visual:** Inserir `docs/diagramas_svg/04_diagrama_componentes.svg` + destaque das classes/componentes do pacote **`frontend` (LaFrancesco)** (`ApiClient`, `AnalysisForm`, `AnalysisDashboard`, `ClassDistributionChart`, `CommentTable`, `HistoryView`).
- **Fala:**
  - Explicar a arquitetura da SPA em React comunicando via HTTP/JSON com a FastAPI.
  - Descrever as telas que serão implementadas na Nota 03: formulário de entrada (URL de post, subreddit ou CSV + seletor de modelo HateBERT/Baseline), cards de contagem por classe, gráfico de distribuição (`Hate Speech` / `Offensive` / `Neutral`), tabela filtrável por classe e nível de confiança, e histórico de análises anteriores.

### Slide 13 — Limitações Conhecidas e Plano para a Nota 03 (21:00 – 22:00 | LaFrancesco)
- **Visual:** 3 bullets de limitações + cronograma curto de implementação paralela para a Nota 03.
- **Fala:**
  - Assumir transparentemente a limitação de sub-threads profundas (comentário respondendo comentário que muda de assunto — trabalho futuro com datasets como CAD).
  - Apresentar o plano de integração entre as 5 frentes para a entrega da Nota 03 (contratos já fechados permitem desenvolvimento paralelo desde o dia 1).

### Slide 14 — Referências & Encerramento (22:00 | Todos)
- **Visual:** Referências completas com links oficiais dos 3 artigos + espaço para perguntas.

---

## Cola Rápida de Perguntas Difíceis da Banca (Q&A)

1. **"Por que usar 3 classes em vez de apenas binário (Ódio vs. Não-Ódio)?"**
   - *Resposta (Caio / qualquer um):* Como demonstrado por *Davidson et al. (2017)*, no Reddit palavrões e xingamentos informais são muito comuns sem configurar discurso de ódio dirigido a grupos protegidos. A classe intermediária `Offensive` reduz drasticamente falsos positivos na detecção de `Hate Speech`.
2. **"Por que escolheram o dataset CADD e não outro como CAD ou HateXplain?"**
   - *Resposta (Caio):* O HateXplain é de Twitter/Gab e não tem contexto de post do Reddit. Entre os datasets contextuais do Reddit, comparamos o CAD (~81% Neutral, muito desbalanceado e multi-label) com o CADD (24.506 comentários, ~49% Neutral / 36% Offensive / 15% Hate Speech, rótulos `L1` mutuamente exclusivos e campos `Title + Body + Comment`). O CADD tem melhor balanceamento e encaixa direto no limite de 512 tokens do HateBERT.
3. **"O que acontece se o post + comentário passar de 512 tokens?"**
   - *Resposta (Alexandre):* No `ContextualInputFormatter`, colocamos `[Comment]` primeiro e `[Title + Body]` depois (`truncation="only_second"` no tokenizer do Hugging Face). Assim, o comentário analisado é preservado integralmente e apenas o excesso do corpo do post é truncado.
4. **"Como vocês vão lidar com o desbalanceamento (15% de Hate Speech) no treino?"**
   - *Resposta (Alexandre / Caio):* Usaremos `class weights` inversamente proporcionais à frequência de cada classe tanto na `LogisticRegression(class_weight="balanced")` quanto na `CrossEntropyLoss` do HateBERT, e avaliaremos principalmente por **Macro-F1** e F1 individual da classe `Hate Speech` (nunca apenas acurácia).
5. **"E se a API do Reddit (PRAW) bloquear ou limitar vocês no dia da apresentação da Nota 03?"**
   - *Resposta (João Guilherme / Davi Falsão):* Por isso projetamos a interface `RedditDataSource` com `PrawRedditClient` como fonte principal, `JsonFallbackClient` (endpoint `.json` público) como fallback automático e `CsvUploadReader` para análise offline. A demonstração nunca fica refém de indisponibilidade da API.
6. **"O Davi Falsão e o LaFrancesco não estão fazendo IA — eles dominam os artigos?"**
   - *Resposta (Davi Falsão / LaFrancesco):* Sim! Todos os 5 implementam partes essenciais do sistema e todos dominam os 3 artigos: o contrato da API do Backend foi desenhado especificamente para carregar o par contextual do CADD e suportar comparação entre Baseline (Davidson) e HateBERT (Caselli), e o Dashboard foi projetado em torno da taxonomia de 3 classes e probabilidades retornadas pelos modelos.
7. **"Por que não usar apenas um LLM pronto (ChatGPT/Gemini) em vez de treinar o HateBERT?"**
   - *Resposta (Alexandre):* Fine-tuning do HateBERT garante controle total do experimento científico, custo zero por requisição na inferência local/acadêmica, reprodutibilidade completa no split oficial do CADD, baixa latência em lote e aderência direta ao domínio do Reddit (RAL-E) sem depender de APIs proprietárias pagas.
8. **"Como vocês garantem que não violaram a privacidade dos usuários do Reddit?"**
   - *Resposta (João Guilherme / Caio):* Seguimos integralmente as diretrizes éticas do CADD: não contatamos nem desanonimizamos usuários, removemos menções `u/username` no `TextPreprocessor`, não subimos o CSV bruto no Git e não exibimos trechos reais do dataset na documentação/slides.
