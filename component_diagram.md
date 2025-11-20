# UML Component Diagram - Sentiment Analysis System

## High-Level Component Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Client[REST Client]
    end
    
    subgraph "Presentation Layer"
        API[Flask REST API]
        Router[Request Router]
        Formatter[Response Formatter]
    end
    
    subgraph "Application Layer"
        Orchestrator[Main Orchestrator]
        ErrorHandler[Error Handler]
    end
    
    subgraph "Business Logic Layer"
        subgraph "Data Processing"
            Preprocessor[Preprocessing Component]
            TextNorm[Text Normalizer]
            Tokenizer[Tokenization Service]
        end
        
        subgraph "Feature Engineering"
            FeatureExtractor[Feature Extraction Component]
            NounExtractor[Noun Extractor]
            PhraseExtractor[Phrase Extractor]
            AssociationMiner[Association Rule Miner]
            SimilarityClustering[Similarity Clustering]
        end
        
        subgraph "Model Training"
            Trainer[Training Component]
            DataPrep[Data Preparation]
            ModelBuilder[Model Builder]
            Validator[Cross Validator]
        end
        
        subgraph "Classification"
            Classifier[Classification Component]
            SentenceValidator[Sentence Validator]
            CategoryMapper[Category Mapper]
            SentimentPredictor[Sentiment Predictor]
        end
    end
    
    subgraph "ML Model Layer"
        FastTextModel[FastText CBOW Model]
        LRModel[Logistic Regression Model]
        TFIDFVectorizer[TF-IDF Vectorizer]
        SpaCyPipeline[spaCy NLP Pipeline]
    end
    
    subgraph "Data Access Layer"
        FileReader[CSV File Reader]
        ModelPersistence[Model Persistence]
        DataLoader[Data Loader]
    end
    
    subgraph "External Resources"
        CSVFiles[(CSV Files)]
        ModelStorage[(Model Storage)]
        Constants[(Constants)]
    end
    
    Client -->|HTTP POST| API
    API --> Router
    Router --> Orchestrator
    Orchestrator --> ErrorHandler
    
    Orchestrator --> Preprocessor
    Orchestrator --> FeatureExtractor
    Orchestrator --> Trainer
    Orchestrator --> Classifier
    
    Preprocessor --> TextNorm
    Preprocessor --> Tokenizer
    Preprocessor --> SpaCyPipeline
    
    FeatureExtractor --> NounExtractor
    FeatureExtractor --> PhraseExtractor
    FeatureExtractor --> AssociationMiner
    FeatureExtractor --> SimilarityClustering
    FeatureExtractor --> SpaCyPipeline
    FeatureExtractor --> FastTextModel
    
    Trainer --> DataPrep
    Trainer --> ModelBuilder
    Trainer --> Validator
    Trainer --> FeatureExtractor
    Trainer --> SpaCyPipeline
    Trainer --> FastTextModel
    
    Classifier --> SentenceValidator
    Classifier --> CategoryMapper
    Classifier --> SentimentPredictor
    Classifier --> SpaCyPipeline
    Classifier --> LRModel
    
    ModelBuilder --> TFIDFVectorizer
    ModelBuilder --> LRModel
    SentimentPredictor --> LRModel
    SimilarityClustering --> FastTextModel
    
    Preprocessor --> FileReader
    Trainer --> FileReader
    Orchestrator --> FileReader
    
    FileReader --> CSVFiles
    ModelPersistence --> ModelStorage
    Trainer --> ModelPersistence
    Classifier --> ModelPersistence
    
    Preprocessor --> Constants
    Trainer --> Constants
    
    Classifier --> Formatter
    Formatter --> API
    API -->|HTTP JSON| Client
```

## Detailed Component Breakdown

### 1. Presentation Layer Components

```mermaid
graph TB
    subgraph "Presentation Layer"
        API[Flask REST API Component]
        
        subgraph "Request Processing"
            ReqHandler[Request Handler]
            ParamExtractor[Parameter Extractor]
            Validator[Input Validator]
        end
        
        subgraph "Response Processing"
            RespBuilder[Response Builder]
            JSONFormatter[JSON Formatter]
            ErrorFormatter[Error Formatter]
        end
        
        subgraph "Routing"
            Router[Route Manager]
            EndpointMapper[Endpoint Mapper]
        end
    end
    
    API --> ReqHandler
    ReqHandler --> ParamExtractor
    ParamExtractor --> Validator
    
    API --> Router
    Router --> EndpointMapper
    
    API --> RespBuilder
    RespBuilder --> JSONFormatter
    RespBuilder --> ErrorFormatter
```

**Responsibilities:**
- HTTP request/response handling
- Input validation and parameter extraction
- JSON response formatting
- Error response generation
- Route management

**Interfaces Provided:**
- `POST /classify` - Main classification endpoint

**Interfaces Required:**
- Main Orchestrator interface for processing

**Technologies:**
- Flask web framework
- JSON serialization
- HTTP protocol handling

---

### 2. Application Layer Components

```mermaid
graph TB
    subgraph "Application Layer"
        Orchestrator[Main Orchestrator Component]
        
        subgraph "Initialization"
            NLPLoader[NLP Pipeline Loader]
            ModelLoader[Model Loader]
            ConfigManager[Configuration Manager]
        end
        
        subgraph "Pipeline Management"
            WorkflowManager[Workflow Manager]
            StateManager[State Manager]
        end
        
        subgraph "Error Management"
            ErrorHandler[Error Handler]
            Logger[Logger]
        end
    end
    
    Orchestrator --> NLPLoader
    Orchestrator --> ModelLoader
    Orchestrator --> ConfigManager
    Orchestrator --> WorkflowManager
    Orchestrator --> StateManager
    Orchestrator --> ErrorHandler
    ErrorHandler --> Logger
```

**Responsibilities:**
- Coordinate ML pipeline execution
- Initialize and manage models
- Handle workflow state
- Error propagation and logging
- Resource lifecycle management

**Interfaces Provided:**
- `get_features_and_classification(filename)` - Main processing interface

**Interfaces Required:**
- Preprocessing interface
- Feature extraction interface
- Classification interface
- Model loading interface

---

### 3. Preprocessing Component

```mermaid
graph TB
    subgraph "Preprocessing Component"
        PreprocessMain[Preprocessing Facade]
        
        subgraph "Text Normalization"
            LowerCase[Lowercase Converter]
            LengthReducer[Length Reducer]
            ApostropheNorm[Apostrophe Normalizer]
            SpecialCharCleaner[Special Character Cleaner]
        end
        
        subgraph "Tokenization"
            Tokenizer[Tokenizer Service]
            TokenValidator[Token Validator]
        end
        
        subgraph "spaCy Integration"
            SpaCyConstructor[spaCy Object Constructor]
            PipelineManager[Pipeline Manager]
        end
        
        subgraph "Data Management"
            DFCleaner[DataFrame Cleaner]
            NANHandler[NaN Handler]
        end
    end
    
    PreprocessMain --> LowerCase
    PreprocessMain --> LengthReducer
    PreprocessMain --> ApostropheNorm
    PreprocessMain --> SpecialCharCleaner
    
    PreprocessMain --> Tokenizer
    Tokenizer --> TokenValidator
    
    PreprocessMain --> SpaCyConstructor
    SpaCyConstructor --> PipelineManager
    
    PreprocessMain --> DFCleaner
    DFCleaner --> NANHandler
```

**Responsibilities:**
- Text cleaning and normalization
- Tokenization and validation
- spaCy document object creation
- Data quality management

**Interfaces Provided:**
- `preprocess(df, nlp)` - Main preprocessing interface
- `construct_spacy_obj(df, nlp)` - spaCy object creation
- `preprocess_text(txt, nlp)` - Single text preprocessing

**Interfaces Required:**
- spaCy NLP pipeline
- Constants (apostrophe mappings)

**Data Flow:**
- Input: Raw DataFrame with review text
- Output: Cleaned DataFrame with spaCy objects

---

### 4. Feature Extraction Component

```mermaid
graph TB
    subgraph "Feature Extraction Component"
        FeatExtMain[Feature Extraction Facade]
        
        subgraph "Noun Processing"
            NounExtractor[Noun Extractor]
            NounCounter[Noun Frequency Counter]
            NounFilter[Noun Filter]
        end
        
        subgraph "Phrase Processing"
            PatternMatcher[Pattern Matcher]
            PhraseExtractor[Phrase Extractor]
            PhraseCounter[Phrase Counter]
        end
        
        subgraph "Association Mining"
            RuleMiner[Rule Miner]
            ConfidenceCalculator[Confidence Calculator]
            FeatureGrouper[Feature Grouper]
        end
        
        subgraph "Similarity Analysis"
            EmbeddingRetriever[Embedding Retriever]
            SimilarityCalculator[Similarity Calculator]
            Clusterer[Feature Clusterer]
        end
        
        subgraph "Feature Selection"
            TopSelector[Top Feature Selector]
            FrequencySorter[Frequency Sorter]
            BucketBuilder[Bucket Builder]
        end
    end
    
    FeatExtMain --> NounExtractor
    NounExtractor --> NounCounter
    NounCounter --> NounFilter
    
    FeatExtMain --> PatternMatcher
    PatternMatcher --> PhraseExtractor
    PhraseExtractor --> PhraseCounter
    
    FeatExtMain --> RuleMiner
    RuleMiner --> ConfidenceCalculator
    ConfidenceCalculator --> FeatureGrouper
    
    FeatExtMain --> EmbeddingRetriever
    EmbeddingRetriever --> SimilarityCalculator
    SimilarityCalculator --> Clusterer
    
    FeatExtMain --> TopSelector
    TopSelector --> FrequencySorter
    FrequencySorter --> BucketBuilder
```

**Responsibilities:**
- Extract nouns from reviews
- Identify noun phrases
- Apply association rule mining
- Cluster similar features using embeddings
- Select and rank top features

**Interfaces Provided:**
- `feature_extraction(df, ft_model, nlp)` - Main extraction interface

**Interfaces Required:**
- spaCy NLP pipeline for POS tagging
- FastText model for embeddings
- spaCy Matcher for pattern matching

**Algorithms:**
- Top 5% feature selection
- Association confidence threshold: 0.4
- Cosine similarity thresholds: 0.62-0.64

---

### 5. Training Component

```mermaid
graph TB
    subgraph "Training Component"
        TrainMain[Training Facade]
        
        subgraph "Model Management"
            ModelChecker[Model Existence Checker]
            ModelLoader[Model Loader]
            ModelSaver[Model Saver]
        end
        
        subgraph "Data Preparation"
            DataLoader[Training Data Loader]
            DataPreprocessor[Data Preprocessor]
            ReviewFilter[Single-Aspect Filter]
            Postprocessor[Postprocessor]
        end
        
        subgraph "Pipeline Building"
            VectorizerBuilder[TF-IDF Builder]
            ClassifierBuilder[Classifier Builder]
            PipelineBuilder[Pipeline Builder]
        end
        
        subgraph "Model Evaluation"
            CrossValidator[Cross Validator]
            MetricCalculator[Metric Calculator]
            ScoreReporter[Score Reporter]
        end
        
        subgraph "Label Processing"
            RatingConverter[Rating to Label Converter]
            LabelValidator[Label Validator]
        end
    end
    
    TrainMain --> ModelChecker
    ModelChecker --> ModelLoader
    ModelChecker --> DataLoader
    
    DataLoader --> DataPreprocessor
    DataPreprocessor --> ReviewFilter
    ReviewFilter --> Postprocessor
    
    TrainMain --> VectorizerBuilder
    TrainMain --> ClassifierBuilder
    VectorizerBuilder --> PipelineBuilder
    ClassifierBuilder --> PipelineBuilder
    
    PipelineBuilder --> CrossValidator
    CrossValidator --> MetricCalculator
    MetricCalculator --> ScoreReporter
    
    DataPreprocessor --> RatingConverter
    RatingConverter --> LabelValidator
    
    PipelineBuilder --> ModelSaver
```

**Responsibilities:**
- Load or train sentiment classification model
- Prepare training data
- Filter single-aspect reviews
- Build TF-IDF + Logistic Regression pipeline
- Perform cross-validation
- Persist trained models

**Interfaces Provided:**
- `get_model(nlp, ft_model)` - Model retrieval/training interface

**Interfaces Required:**
- Feature extraction interface
- spaCy NLP pipeline
- FastText model
- File I/O for model persistence

**Configuration:**
- TF-IDF: min_df=0.00006, ngram_range=(1,3)
- Logistic Regression: solver='lbfgs', max_iter=175
- Cross-validation: 5 folds

---

### 6. Classification Component

```mermaid
graph TB
    subgraph "Classification Component"
        ClassifyMain[Classification Facade]
        
        subgraph "Feature Mapping"
            LookupBuilder[Reverse Lookup Builder]
            FeatureMapper[Feature Mapper]
        end
        
        subgraph "Sentence Processing"
            SentIterator[Sentence Iterator]
            TokenValidator[Token Validator]
            POSFilter[POS Filter]
        end
        
        subgraph "Category Assignment"
            CategoryDetector[Category Detector]
            MultiCatFilter[Multi-Category Filter]
            NoCatFilter[No-Category Filter]
        end
        
        subgraph "Sentiment Prediction"
            TextPreprocessor[Text Preprocessor]
            ModelPredictor[Model Predictor]
            ResultCollector[Result Collector]
        end
        
        subgraph "Result Building"
            DFBuilder[DataFrame Builder]
            ResultSplitter[Result Splitter]
        end
    end
    
    ClassifyMain --> LookupBuilder
    LookupBuilder --> FeatureMapper
    
    ClassifyMain --> SentIterator
    SentIterator --> TokenValidator
    TokenValidator --> POSFilter
    
    ClassifyMain --> CategoryDetector
    CategoryDetector --> MultiCatFilter
    CategoryDetector --> NoCatFilter
    
    ClassifyMain --> TextPreprocessor
    TextPreprocessor --> ModelPredictor
    ModelPredictor --> ResultCollector
    
    ResultCollector --> DFBuilder
    DFBuilder --> ResultSplitter
```

**Responsibilities:**
- Map sentences to product features
- Validate sentence structure
- Filter invalid sentences
- Predict sentiment per sentence
- Build result DataFrames

**Interfaces Provided:**
- `classify(df, features, model)` - Main classification interface

**Interfaces Required:**
- Sentiment model (Logistic Regression)
- spaCy NLP pipeline
- Feature extraction results

**Filtering Rules:**
- Minimum 2 valid tokens (exclude PRON, AUX, DET)
- Single category per sentence
- Feature must exist in lookup table

---

### 7. Model Layer Components

```mermaid
graph TB
    subgraph "ML Model Layer"
        subgraph "FastText Component"
            FTMain[FastText Facade]
            FTLoader[Model Loader]
            FTTrainer[Model Trainer]
            EmbeddingProvider[Embedding Provider]
        end
        
        subgraph "Sentiment Model Component"
            SMMain[Sentiment Model Facade]
            TFIDFVec[TF-IDF Vectorizer]
            LogReg[Logistic Regression]
            PipelineWrapper[Pipeline Wrapper]
        end
        
        subgraph "spaCy Component"
            SpaCyMain[spaCy Facade]
            TokenizerPipe[Tokenizer Pipe]
            TaggerPipe[POS Tagger Pipe]
            ParserPipe[Parser Pipe]
            NERPipe[NER Pipe]
            SentencizerPipe[Sentencizer Pipe]
        end
    end
    
    FTMain --> FTLoader
    FTMain --> FTTrainer
    FTMain --> EmbeddingProvider
    
    SMMain --> TFIDFVec
    SMMain --> LogReg
    TFIDFVec --> PipelineWrapper
    LogReg --> PipelineWrapper
    
    SpaCyMain --> TokenizerPipe
    SpaCyMain --> TaggerPipe
    SpaCyMain --> ParserPipe
    SpaCyMain --> NERPipe
    SpaCyMain --> SentencizerPipe
```

**FastText Component:**
- Provides word embeddings
- CBOW model architecture
- Semantic similarity calculation

**Sentiment Model Component:**
- TF-IDF feature extraction
- Logistic Regression classification
- Pipeline management

**spaCy Component:**
- Tokenization
- POS tagging
- Dependency parsing
- Named entity recognition
- Sentence segmentation

---

### 8. Data Access Layer Components

```mermaid
graph TB
    subgraph "Data Access Layer"
        subgraph "File I/O"
            CSVReader[CSV Reader]
            ModelReader[Model Reader]
            ModelWriter[Model Writer]
        end
        
        subgraph "Data Validation"
            SchemaValidator[Schema Validator]
            DataCleaner[Data Cleaner]
        end
        
        subgraph "Caching"
            ModelCache[Model Cache]
            DataCache[Data Cache]
        end
    end
    
    CSVReader --> SchemaValidator
    SchemaValidator --> DataCleaner
    
    ModelReader --> ModelCache
    ModelWriter --> ModelCache
```

**Responsibilities:**
- Read CSV files
- Load/save models
- Validate data schemas
- Cache frequently accessed data

## Component Dependencies

```mermaid
graph LR
    API[API Layer] --> App[Application Layer]
    App --> BL[Business Logic Layer]
    BL --> ML[ML Model Layer]
    BL --> DAL[Data Access Layer]
    ML --> DAL
    DAL --> Storage[Storage Layer]
    
    App -.->|Configuration| ML
    BL -.->|Logging| App
    ML -.->|Metrics| App
```

## Component Interfaces Summary

| Component | Provides | Requires |
|-----------|----------|----------|
| Flask API | HTTP endpoints | Main Orchestrator |
| Main Orchestrator | Pipeline coordination | All processing components |
| Preprocessing | Text normalization | spaCy, Constants |
| Feature Extraction | Feature identification | spaCy, FastText, Matcher |
| Training | Model training/loading | Feature Extraction, spaCy, FastText |
| Classification | Sentiment prediction | Sentiment Model, spaCy |
| FastText Model | Word embeddings | File I/O |
| Sentiment Model | Sentiment classification | TF-IDF, Logistic Regression |
| spaCy Pipeline | NLP processing | None (external library) |
| Data Access | File operations | File system |

## Deployment Component View

```mermaid
graph TB
    subgraph "Deployment Architecture"
        subgraph "Process: Flask Server"
            RuntimeEnv[Python Runtime Environment]
            FlaskApp[Flask Application]
            MLPipeline[ML Pipeline]
        end
        
        subgraph "File System"
            CSVDir[csv_files/]
            ModelDir[models/]
            CodeBase[Python Modules]
        end
        
        subgraph "Libraries"
            FlaskLib[Flask]
            SpaCyLib[spaCy]
            SKLearnLib[scikit-learn]
            FastTextLib[FastText]
            PandasLib[Pandas/NumPy]
        end
    end
    
    FlaskApp --> RuntimeEnv
    MLPipeline --> RuntimeEnv
    
    FlaskApp --> FlaskLib
    MLPipeline --> SpaCyLib
    MLPipeline --> SKLearnLib
    MLPipeline --> FastTextLib
    MLPipeline --> PandasLib
    
    MLPipeline --> CSVDir
    MLPipeline --> ModelDir
    FlaskApp --> CodeBase
```

## Component Quality Attributes

| Component | Performance | Scalability | Maintainability |
|-----------|------------|-------------|-----------------|
| API Layer | Fast (< 100ms overhead) | Horizontal scaling | High |
| Preprocessing | Medium (regex intensive) | Batch processing | High |
| Feature Extraction | Slow (complex algorithms) | CPU-bound | Medium |
| Training | Very slow (ML training) | GPU acceleration possible | High |
| Classification | Fast (pre-trained model) | Parallel processing | High |
| FastText Model | Fast (vector lookup) | Memory-bound | High |
| Sentiment Model | Fast (inference) | Stateless | High |
