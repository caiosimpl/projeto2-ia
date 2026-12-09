# Diagramas UML do Projeto — Detecção Contextual de Discurso de Ódio no Reddit

Este arquivo reúne os **4 diagramas UML** em formato **Mermaid** (também exportados em vetor **SVG** na pasta `docs/diagramas_svg/` para inserção direta nos slides da apresentação):

- **No PDF de 2 páginas (entrega 10/12):** Diagrama de Classes + Diagrama de Sequência.
- **Nos slides da apresentação (11/12):** Todos os 4 diagramas (Classes, Sequência, Casos de Uso e Componentes).

---

## 1. Diagrama de Classes (com Responsável por Pacote)

> Atende diretamente à exigência do enunciado: *"No momento da apresentação dos diagramas, deverá ser indicado o nome do aluno responsável por implementar cada conjunto de classes ou funcionalidades."*

```mermaid
classDiagram
    direction TB

    namespace ingestion_Joao_Guilherme {
        class RedditDataSource {
            <<interface>>
            +fetch_post(url: str, limit: int) RedditPost
            +fetch_subreddit(name: str, limit: int) List~RedditPost~
        }
        class PrawRedditClient {
            -client_id: str
            -user_agent: str
            +fetch_post(url: str, limit: int) RedditPost
            +fetch_subreddit(name: str, limit: int) List~RedditPost~
        }
        class JsonFallbackClient {
            -timeout_sec: int
            +fetch_post(url: str, limit: int) RedditPost
            +fetch_subreddit(name: str, limit: int) List~RedditPost~
        }
        class CsvUploadReader {
            +read_csv(file_bytes: bytes) List~RedditPost~
        }
        class RedditPost {
            +post_id: str
            +subreddit: str
            +title: str
            +body: str
            +comments: List~RedditComment~
        }
        class RedditComment {
            +comment_id: str
            +raw_text: str
            +score: int
            +created_utc: datetime
        }
    }

    namespace nlp_baseline_Caio {
        class TextPreprocessor {
            +anonymize_users(text: str) str
            +clean_markdown_urls(text: str) str
            +normalize(text: str) str
        }
        class CaddDatasetLoader {
            -csv_path: str
            +load_splits() Tuple~DataFrame, DataFrame, DataFrame~
            +map_to_three_classes(l1_label: int) str
        }
        class BaselineClassifier {
            -vectorizer: TfidfVectorizer
            -model: LogisticRegression
            +train(texts: List~str~, labels: List~int~) void
            +predict_batch(items: List~Tuple~) List~PredictionResult~
        }
        class ModelEvaluator {
            +compute_metrics(y_true: List~int~, y_pred: List~int~) EvaluationReport
            +run_ablation(with_ctx: List, no_ctx: List) dict
        }
        class EvaluationReport {
            +macro_f1: float
            +per_class_f1: dict
            +confusion_matrix: List~List~int~~
        }
    }

    namespace ai_model_Alexandre {
        class HateSpeechClassifier {
            <<interface>>
            +predict_batch(items: List~Tuple~) List~PredictionResult~
        }
        class ContextualInputFormatter {
            -max_tokens: int
            +format_pair(comment: str, title: str, body: str) str
        }
        class HateBertTrainer {
            -base_model: str
            -learning_rate: float
            -epochs: int
            +fine_tune(train_df: DataFrame, val_df: DataFrame) str
        }
        class HateBertClassifier {
            -checkpoint_path: str
            -device: str
            +load_model() void
            +predict_batch(items: List~Tuple~) List~PredictionResult~
        }
        class PredictionResult {
            +label: str
            +confidence: float
            +probabilities: dict
        }
    }

    namespace backend_Davi_Falsao {
        class AnalysisController {
            +post_reddit_analysis(req: AnalysisRequest) AnalysisResponse
            +post_csv_analysis(file: UploadFile) AnalysisResponse
            +get_history() List~AnalysisSummary~
            +get_analysis(job_id: str) AnalysisResponse
        }
        class AnalysisService {
            -primary_source: RedditDataSource
            -fallback_source: RedditDataSource
            -preprocessor: TextPreprocessor
            -classifier: HateSpeechClassifier
            -repository: AnalysisRepository
            +run_reddit_analysis(req: AnalysisRequest) AnalysisJob
            +run_csv_analysis(file_bytes: bytes) AnalysisJob
        }
        class AnalysisRepository {
            -session: DatabaseSession
            +save(job: AnalysisJob) AnalysisJob
            +find_by_id(job_id: str) AnalysisJob
            +list_all() List~AnalysisJob~
        }
        class AnalysisJob {
            +id: str
            +source_type: str
            +source_target: str
            +post_title: str
            +model_used: str
            +created_at: datetime
            +comments: List~ClassifiedComment~
        }
        class ClassifiedComment {
            +id: str
            +cleaned_text: str
            +predicted_label: str
            +confidence: float
            +probabilities: dict
        }
    }

    namespace frontend_LaFrancesco {
        class ApiClient {
            -base_url: str
            +submitRedditAnalysis(payload: dict) Promise
            +submitCsvAnalysis(file: File) Promise
            +fetchHistory() Promise
            +fetchAnalysisById(id: str) Promise
        }
        class AnalysisForm {
            +sourceType: string
            +targetInput: string
            +onSubmit() void
        }
        class AnalysisDashboard {
            +activeJob: AnalysisJob
            +selectedFilter: string
            +renderSummaryCards() JSX
        }
        class ClassDistributionChart {
            +counts: dict
            +renderChart() JSX
        }
        class CommentTable {
            +comments: List~ClassifiedComment~
            +filterByLabel(label: string) List
        }
        class HistoryView {
            +jobs: List~AnalysisJob~
            +onSelectJob(id: str) void
        }
    }

    %% Realizations & Compositions
    RedditDataSource <|.. PrawRedditClient
    RedditDataSource <|.. JsonFallbackClient
    RedditPost *-- RedditComment
    CsvUploadReader ..> RedditPost : creates

    HateSpeechClassifier <|.. BaselineClassifier
    HateSpeechClassifier <|.. HateBertClassifier
    HateBertClassifier --> ContextualInputFormatter : uses
    HateBertTrainer ..> CaddDatasetLoader : consumes
    HateBertTrainer ..> HateBertClassifier : produces weights
    BaselineClassifier ..> CaddDatasetLoader : consumes
    ModelEvaluator ..> EvaluationReport : returns
    HateSpeechClassifier ..> PredictionResult : returns

    AnalysisController --> AnalysisService
    AnalysisService --> RedditDataSource
    AnalysisService --> CsvUploadReader
    AnalysisService --> TextPreprocessor
    AnalysisService --> HateSpeechClassifier
    AnalysisService --> AnalysisRepository
    AnalysisJob *-- ClassifiedComment
    AnalysisRepository ..> AnalysisJob : persists in SQLite

    AnalysisForm --> ApiClient
    HistoryView --> ApiClient
    AnalysisDashboard --> ClassDistributionChart
    AnalysisDashboard --> CommentTable
    ApiClient ..> AnalysisController : HTTP/JSON
```

---

## 2. Diagrama de Sequência (Fluxo Ponta a Ponta de Análise)

```mermaid
sequenceDiagram
    autonumber
    actor Usuario as Usuário
    participant UI as Dashboard React (LaFrancesco)
    participant API as FastAPI Service (Davi Falsão)
    participant Coleta as RedditDataSource (João Guilherme)
    participant Prep as TextPreprocessor (Caio)
    participant AI as HateBertClassifier (Alexandre)
    participant DB as SQLite Repository (Davi Falsão)

    Usuario->>UI: Informa URL de post/subreddit e escolhe modelo
    UI->>API: POST /api/analyses/reddit
    API->>Coleta: fetch_post(url, limit)

    alt PRAW disponível (OAuth OK)
        Coleta-->>API: RedditPost (title, body, comments[])
    else Rate-limit / Falha PRAW
        Coleta->>Coleta: Fallback para JsonFallbackClient (.json)
        Coleta-->>API: RedditPost (title, body, comments[])
    end

    API->>Prep: anonimizar u/user e normalizar textos
    Prep-->>API: lista de pares (comment_limpo, title + body)
    API->>AI: predict_batch(pares contextuais)
    AI->>AI: Formatar [Comment] [SEP] [Title + Body] (<=512 tokens)
    AI-->>API: List[PredictionResult] (label + probabilidades)
    API->>DB: save(AnalysisJob + ClassifiedComments)
    DB-->>API: job_id persistido
    API-->>UI: 200 OK (JSON com métricas e comentários rotulados)
    UI-->>Usuario: Exibe gráficos (Hate/Offensive/Neutral) e tabela filtrável
```

---

## 3. Diagrama de Casos de Uso (Para Slides da Apresentação)

```mermaid
flowchart LR
    Usuario((Usuário / Moderador))
    Pesquisador((Pesquisador / Equipe))
    RedditAPI[[Reddit API / .json]]

    subgraph Sistema["Sistema de Detecção de Discurso de Ódio no Reddit"]
        UC1([UC01: Analisar Post por URL])
        UC2([UC02: Analisar Subreddit])
        UC3([UC03: Importar CSV para Análise])
        UC4([UC04: Visualizar Dashboard e Gráficos])
        UC5([UC05: Filtrar Comentários por Classe/Confiança])
        UC6([UC06: Consultar Histórico de Análises])
        UC7([UC07: Treinar e Avaliar Modelos no CADD])
        UC8([UC08: Comparar HateBERT vs Baseline])
    end

    Usuario --> UC1
    Usuario --> UC2
    Usuario --> UC3
    Usuario --> UC4
    Usuario --> UC5
    Usuario --> UC6
    UC1 -.->|«include»| UC4
    UC2 -.->|«include»| UC4
    UC1 --> RedditAPI
    UC2 --> RedditAPI
    Pesquisador --> UC7
    Pesquisador --> UC8
```

---

## 4. Diagrama de Componentes / Arquitetura (Para Slides da Apresentação)

```mermaid
flowchart TB
    subgraph Client["Camada de Apresentação — LaFrancesco"]
        React["SPA React (Vite + TypeScript)<br/>Dashboard, Gráficos, Filtros, Histórico"]
    end

    subgraph Server["Camada de Aplicação — Davi Falsão"]
        FastAPI["API REST FastAPI<br/>Controller + AnalysisService"]
        SQLite[("SQLite DB<br/>analysis_jobs & classified_comments")]
    end

    subgraph DataLayer["Coleta & Pré-processamento"]
        Ingestion["Módulo de Coleta — João Guilherme<br/>PRAW / Fallback .json / CSV Reader"]
        NLP["Módulo NLP & Baseline — Caio<br/>TextPreprocessor + CADD + TF-IDF/LogReg"]
    end

    subgraph AILayer["Motor de IA — Alexandre"]
        HateBERT["HateBERT Contextual (PyTorch/HF)<br/>[Comment] [SEP] [Title + Body]"]
        Weights[("Checkpoint Fine-tuned<br/>(treinado em GPU no CADD)")]
    end

    Reddit(("Reddit<br/>OAuth API / .json"))

    React <-->|HTTPS / JSON| FastAPI
    FastAPI <--> SQLite
    FastAPI --> Ingestion
    Ingestion <--> Reddit
    FastAPI --> NLP
    FastAPI --> HateBERT
    HateBERT --- Weights
    NLP -.->|Modo comparativo| FastAPI
```
