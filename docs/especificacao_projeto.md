# Especificação Técnica do Projeto — Entrega Nota 02

> **Aviso antes do envio por e-mail (10/12/2026):** confirme e substitua eventuais apelidos/nomes abreviados pelos nomes completos oficiais dos integrantes (`João Guilherme`, `Caio`, `Alexandre`, `Davi Falsão`, `LaFrancesco`) no documento final e nos slides.

---

## 1. Identificação do Projeto

- **Título:** Detecção Contextual de Discurso de Ódio em Comentários do Reddit
- **Disciplina:** Inteligência Artificial — UFCG
- **Entrega Nota 02 (Projeto e Modelagem):**
  - Documento PDF (máx. 2 páginas) por e-mail até **10 de dezembro de 2026**
  - Apresentação em sala (25 minutos) em **11 de dezembro de 2026**
- **Escopo da Nota 02:** Modelagem arquitetural, diagramas UML com atribuição nominal de classes/funcionalidades, divisão de tarefas e embasamento científico. A implementação completa do código será entregue na **Nota 03**.
- **Equipe (5 integrantes — todos com atividades de implementação):**
  1. **João Guilherme** — Coleta de Dados do Reddit
  2. **Caio** — Pré-processamento NLP, Pipeline CADD, Baseline Clássico e Avaliação
  3. **Alexandre** — Modelo Principal Contextual (HateBERT) e Inferência
  4. **Davi Falsão** — Backend REST API (FastAPI) e Persistência (SQLite)
  5. **LaFrancesco** — Frontend Web e Dashboard (React)

---

## 2. Problema e Escopo do Sistema

### 2.1 Motivação
Moderação automatizada no Reddit enfrenta dois desafios clássicos de Processamento de Linguagem Natural (PLN):
1. **Confusão entre linguagem ofensiva e discurso de ódio:** gírias e palavrões são frequentes em comunidades do Reddit sem necessariamente configurar ataque a grupos protegidos (*Davidson et al., 2017*).
2. **Dependência de contexto:** comentários curtos só revelam caráter odioso quando interpretados junto ao tema e ao alvo discutidos no post original (*Song et al., 2021*).

### 2.2 Escopo Funcional
Aplicação web (**React + FastAPI + SQLite**) em **inglês** na qual o usuário:
1. Informa a **URL de um post do Reddit**, o **nome de um subreddit** (ex.: `r/news`, com limite de posts/comentários), ou faz **upload de um arquivo CSV** contendo posts/comentários.
2. O sistema coleta o título/corpo do post e seus comentários (via **PRAW**, com fallback automático para **endpoint `.json` público** ou **CSV**).
3. Cada comentário é anonimizado, limpo e combinado com o contexto do post no formato `[Comment] [SEP] [Title + Body]`.
4. O classificador contextual (**HateBERT** com fine-tuning) atribui uma das 3 classes (**`Hate Speech`**, **`Offensive`**, **`Neutral`**) e o vetor de probabilidades.
5. Os resultados são persistidos em **SQLite** (histórico de análises) e exibidos em um **Dashboard React** com distribuição por classe, filtros por rótulo/confiança e tabela de comentários classificados.

### 2.3 Limitação Assumida (Trabalho Futuro)
O contexto considerado é o **contexto do post** (`Title + Body` + `Comment`), respeitando o limite de 512 tokens do BERT/HateBERT. Sub-threads profundas (comentários que mudam completamente de assunto em relação ao título do post ao responderem um comentário intermediário) são assumidas como limitação conhecida e trabalho futuro (podendo ser exploradas futuramente com datasets de árvore completa como o **CAD** — *Vidgen et al., 2021*).

---

## 3. Dataset e Conformidade Ética

### 3.1 Dataset Principal: CADD (*Song et al., CoNLL 2021*)
- **Fonte:** *A Large-scale Comprehensive Abusiveness Detection Dataset with Multifaceted Labels from Reddit* (`nlpcl-lab/CADD_dataset`).
- **Estrutura:** 24.506 comentários em inglês do Reddit acompanhados dos campos `Title`, `Body` e `Comment`, com splits oficiais de treino (70%), validação (10%) e teste (20%).
- **Mapeamento da camada `L1 (Type)` para as 3 classes do projeto:**

| Classe do Sistema | Origem no CADD (`L1`) | Treino (70%) | Validação (10%) | Teste (20%) | Total | Proporção |
|---|---|---:|---:|---:|---:|---:|
| **Neutral** | `Non-abusive` | 8.412 | 1.190 | 2.297 | **11.899** | **48,6%** |
| **Offensive** | `Derogatory` (2.367) + `Profanity` (6.565) | 6.227 | 872 | 1.833 | **8.932** | **36,4%** |
| **Hate Speech** | `Hate speech` | 2.515 | 388 | 772 | **3.675** | **15,0%** |
| **Total** | — | **17.154** | **2.450** | **4.902** | **24.506** | **100,0%** |

> **Plano B (Backup):** Caso o acesso ao CADD sofra qualquer restrição operacional, o pipeline é compatível com o **CAD — Contextual Abuse Dataset** (*Vidgen et al., NAACL 2021*, disponível no Zenodo/ConvoKit), mapeando `Identity-directed` → `Hate Speech`, `Person/Affiliation-directed` → `Offensive` e `Neutral/Counter-speech/Non-hateful Slurs` → `Neutral`.

### 3.2 Conformidade com as Diretrizes Éticas do CADD
O projeto segue rigorosamente os termos de uso do repositório `nlpcl-lab/CADD_dataset`:
1. **Sem contato:** nenhuma tentativa de contatar usuários presentes no dataset.
2. **Sem desanonimização:** remoção sistemática de menções `u/<username>` no pré-processamento; nenhum dado de identificação de autores é armazenado.
3. **Sem vinculação externa:** nenhum cruzamento de contas ou metadados com outras plataformas.
4. **Sem redistribuição de dados brutos:** arquivos CSV do CADD permanecem apenas localmente (listados no `.gitignore`), e **nenhum excerto real do dataset** é incluído no PDF, nos slides ou no repositório público (exemplos exibidos na documentação são sintéticos).

---

## 4. Arquitetura de Inteligência Artificial

### 4.1 Estratégia Comparativa (Baseline vs. Modelo Contextual)
Para validar cientificamente o ganho de modelos pré-treinados no domínio do Reddit e do contexto do post, serão implementados dois modelos avaliados sob o mesmo split de teste do CADD:

1. **Baseline Clássico (Caio — `BaselineClassifier`):**
   - Representação **TF-IDF** (unigramas/bigramas de palavras e n-gramas de caracteres) + **Regressão Logística** com `class_weight="balanced"` (opcionalmente comparado com `LinearSVC`), seguindo a formulação de três classes de *Davidson et al. (2017)*.
   - Serve como referência rápida, interpretável e de baixo custo computacional.

2. **Modelo Principal Contextual (Alexandre — `HateBertClassifier`):**
   - Backbone **`GroNLP/hateBERT`** (*Caselli et al., 2021*), um `bert-base-uncased` re-treinado por *Masked Language Modeling* sobre o corpus **RAL-E** (~1,5 milhão de comentários de comunidades banidas do Reddit).
   - **Entrada contextual:** `[CLS] <Comment> [SEP] <Title + Body truncado> [SEP]`, com `max_length = 512` tokens (priorizando a preservação integral do comentário e truncando o corpo do post quando necessário).
   - **Treinamento (Nota 03 — Google Colab / Kaggle GPU):** fine-tuning com `CrossEntropyLoss` ponderada por frequência inversa das classes (`class weights` para compensar os 15% de `Hate Speech`), otimizador `AdamW`, *warmup* linear e *early stopping* monitorando **Macro-F1** na validação.
   - **Estudo de ablação:** comparar `HateBERT (apenas comentário)` vs. `HateBERT (comentário + título/corpo)` para quantificar o ganho real do contexto do post.

### 4.2 Métricas de Avaliação (`ModelEvaluator`)
- **Métrica principal:** **Macro-F1** (evita viés pela classe majoritária `Neutral`).
- **Métricas secundárias:** Precision, Recall e F1 individuais para `Hate Speech`, `Offensive` e `Neutral`, além da **Matriz de Confusão** (avaliando especificamente erros cruzados entre `Hate Speech` e `Offensive`).

---

## 5. Divisão de Tarefas e Responsabilidades (5 Integrantes)

| Integrante | Frente | Pacote UML & Principais Classes | Entregáveis de Implementação (Nota 03) | Embasamento Científico |
|---|---|---|---|---|
| **João Guilherme** | **Frente 1 — Coleta Reddit** | `ingestion`: `RedditDataSource` (interface), `PrawRedditClient`, `JsonFallbackClient`, `CsvUploadReader`, `RedditPost`, `RedditComment` | Coleta de posts/comentários via PRAW (OAuth), fallback via endpoint `.json` público, leitura de CSV, tratamento de *rate limit* e testes unitários com mocks. | Song et al. (2021) — estrutura `Title + Body + Comment` do Reddit |
| **Caio** | **Frente 2 — Pré-processamento, CADD & Baseline** | `nlp_baseline`: `TextPreprocessor`, `CaddDatasetLoader`, `BaselineClassifier`, `ModelEvaluator`, `EvaluationReport` | Anonimização (`u/user`), normalização de URLs/markdown, carregamento e mapeamento 3-classes do CADD, treino TF-IDF + Regressão Logística e módulo de métricas/ablação. | **Song et al. (2021 — CADD)** & **Davidson et al. (2017)** |
| **Alexandre** | **Frente 3 — Modelo Principal (HateBERT)** | `ai_model`: `HateSpeechClassifier` (interface), `ContextualInputFormatter`, `HateBertTrainer`, `HateBertClassifier`, `PredictionResult` | Formatação `[Comment] [SEP] [Title+Body]` (≤512 tokens), fine-tuning do HateBERT no CADD em GPU, ablação com/sem contexto, serialização de pesos e inferência em lote. | **Caselli et al. (2021 — HateBERT)** |
| **Davi Falsão** | **Frente 4 — Backend API & Persistência** | `backend`: `AnalysisController`, `AnalysisService`, `AnalysisRepository`, `DatabaseSession`, `AnalysisJob`, `ClassifiedComment` | API REST em **FastAPI** (`/api/analyses`, `/api/analyses/{id}`, `/api/analyses/upload`), orquestração do pipeline, persistência em **SQLite** (SQLAlchemy), validação Pydantic e testes de integração. | Domínio geral dos 3 artigos (foco no contrato de inferência e contexto) |
| **LaFrancesco** | **Frente 5 — Frontend Web & Dashboard** | `frontend`: `ApiClient`, `AnalysisForm`, `AnalysisDashboard`, `ClassDistributionChart`, `CommentTable`, `HistoryView` | SPA em **React**: formulário (URL do post / subreddit / CSV), cards de resumo, gráfico de distribuição das 3 classes, tabela com filtros por rótulo/confiança e tela de histórico. | Domínio geral dos 3 artigos (foco na taxonomia de 3 classes e métricas exibidas) |

---

## 6. Embasamento Científico (Artigos Oficiais)

1. **Song, H., Ryu, S. H., Lee, H., & Park, J. (2021).** *A Large-scale Comprehensive Abusiveness Detection Dataset with Multifaceted Labels from Reddit.* Proceedings of the 25th Conference on Computational Natural Language Learning (CoNLL), ACL Anthology.  
   - **Link:** https://aclanthology.org/2021.conll-1.43/
2. **Davidson, T., Warmsley, D., Macy, M., & Weber, I. (2017).** *Automated Hate Speech Detection and the Problem of Offensive Language.* Proceedings of the 11th International AAAI Conference on Web and Social Media (ICWSM).  
   - **Link:** https://arxiv.org/abs/1703.04009
3. **Caselli, T., Basile, V., Mitrović, J., & Granitzer, M. (2021).** *HateBERT: Retraining BERT for Abusive Language Detection in English.* Proceedings of the 5th Workshop on Online Abuse and Harms (WOAH), ACL Anthology.  
   - **Link:** https://aclanthology.org/2021.woah-1.3/

---

## 7. Stack Tecnológica e Contratos Principais (Nota 03)

- **Linguagem Backend/IA:** Python 3.11+
- **IA / NLP:** PyTorch, Hugging Face `transformers` (`GroNLP/hateBERT`), `scikit-learn`, `pandas`
- **Coleta Reddit:** `praw` + `httpx`/`requests` (fallback `.json`)
- **Backend & Banco:** FastAPI, Pydantic v2, SQLAlchemy 2.0, SQLite
- **Frontend:** React (Vite + TypeScript), Recharts/Chart.js para gráficos, TailwindCSS

### 7.1 Endpoints REST (Davi Falsão)
- `POST /api/analyses/reddit` — Recebe `{ "source_type": "post_url" | "subreddit", "target": "...", "limit": 50, "model": "hatebert" | "baseline" }`, executa o pipeline e retorna o `AnalysisJob` completo.
- `POST /api/analyses/csv` — Recebe upload CSV (`title, body, comment`) para análise offline/fallback.
- `GET /api/analyses` — Lista o histórico de análises armazenadas no SQLite.
- `GET /api/analyses/{job_id}` — Retorna detalhes, distribuição de classes e comentários classificados de uma análise.

### 7.2 Esquema Relacional SQLite (Davi Falsão)
- **`analysis_jobs`**: `id (PK)`, `source_type`, `source_target`, `post_title`, `model_used`, `created_at`, `total_comments`, `hate_count`, `offensive_count`, `neutral_count`.
- **`classified_comments`**: `id (PK)`, `job_id (FK → analysis_jobs.id)`, `comment_hash`, `cleaned_text`, `predicted_label`, `confidence`, `prob_hate`, `prob_offensive`, `prob_neutral`.
