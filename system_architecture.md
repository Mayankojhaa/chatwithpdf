# Sentiment Analysis ML System - Architecture Documentation

## System Overview

This sentiment analysis system performs aspect-based sentiment analysis on product reviews. It extracts features from reviews, classifies sentiments at the sentence level, and provides detailed insights through a REST API.

## High-Level Architecture

```mermaid
graph TB
    Client[Client Application]
    API[Flask REST API Server]
    Main[Main Orchestrator]
    Preprocess[Preprocessing Module]
    FeatureExt[Feature Extraction Module]
    Train[Training Module]
    Classify[Classification Module]
    FastText[FastText Model]
    LogReg[Logistic Regression Model]
    SpaCy[spaCy NLP Pipeline]
    Data[CSV Data Files]
    Models[Trained Models Storage]
    
    Client -->|POST Request| API
    API --> Main
    Main --> Preprocess
    Main --> FeatureExt
    Main --> Train
    Main --> Classify
    
    Preprocess --> SpaCy
    FeatureExt --> SpaCy
    FeatureExt --> FastText
    Classify --> LogReg
    Classify --> SpaCy
    
    Train --> Data
    Train --> SpaCy
    Train --> FastText
    Train --> Models
    
    FastText -.->|Load/Save| Models
    LogReg -.->|Load/Save| Models
    Main -.->|Read| Data
```

## Component Architecture

### 1. API Layer (server.py)
- **Responsibility**: HTTP endpoint management and request/response handling
- **Technology**: Flask web framework
- **Input**: CSV filename via POST request
- **Output**: JSON with features, classifications, and sentiment counts

### 2. Orchestration Layer (main.py)
- **Responsibility**: Coordinate ML pipeline execution
- **Components**:
  - spaCy NLP pipeline initialization
  - FastText model loading
  - Logistic Regression model loading
  - Pipeline orchestration

### 3. Data Processing Pipeline

#### 3.1 Preprocessing Module (preprocess.py)
- Text normalization (lowercase, lengthening reduction)
- Tokenization using spaCy
- Apostrophe normalization
- Special character handling
- spaCy object construction for downstream processing

#### 3.2 Feature Extraction Module (feature_extraction.py)
- Noun extraction from reviews
- Noun phrase identification using pattern matching
- Association rule mining for feature grouping
- Cosine similarity-based feature clustering
- Top feature selection (top 5% of nouns)
- Feature bucket creation with related terms

#### 3.3 Training Module (train.py)
- Single-aspect review filtering
- Stopword removal and postprocessing
- TF-IDF vectorization (1-3 grams)
- Logistic Regression model training
- 5-fold cross-validation
- Model persistence using joblib

#### 3.4 Classification Module (classifiation.py)
- Reverse lookup table construction
- Sentence-level feature mapping
- Sentiment prediction per sentence
- Multi-category filtering
- Result aggregation

### 4. Model Layer

#### 4.1 FastText Model (ft.py)
- **Type**: Unsupervised CBOW model
- **Purpose**: Word embeddings for semantic similarity
- **Training Data**: fasttext_data.txt
- **Storage**: models/fasttext_model_cbow.bin

#### 4.2 Sentiment Classifier (train.py)
- **Type**: Logistic Regression with TF-IDF features
- **Hyperparameters**:
  - Solver: lbfgs
  - Max iterations: 175
  - TF-IDF min_df: 0.00006
  - N-gram range: (1, 3)
- **Storage**: models/model.joblib

### 5. NLP Pipeline (spaCy)
- **Model**: en_core_web_sm
- **Components**:
  - Tokenizer
  - Sentencizer
  - POS Tagger
  - Parser
  - NER (Named Entity Recognition)

## Data Flow Architecture

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Main
    participant Preprocess
    participant FeatureExt
    participant Classify
    participant Models
    
    Client->>API: POST /classify {filename}
    API->>Main: get_features_and_classification(filename)
    Main->>Main: Load CSV file
    Main->>Preprocess: preprocess(df)
    Preprocess->>Preprocess: Text normalization
    Preprocess->>Preprocess: Tokenization
    Preprocess-->>Main: Cleaned DataFrame
    
    Main->>Preprocess: construct_spacy_obj(df)
    Preprocess-->>Main: DataFrame with spaCy objects
    
    Main->>FeatureExt: feature_extraction(df)
    FeatureExt->>FeatureExt: Extract nouns
    FeatureExt->>FeatureExt: Find noun phrases
    FeatureExt->>FeatureExt: Apply association rules
    FeatureExt->>FeatureExt: Similarity clustering
    FeatureExt-->>Main: Feature buckets
    
    Main->>Classify: classify(df, features, model)
    Classify->>Classify: Map sentences to features
    Classify->>Models: Predict sentiment
    Models-->>Classify: Sentiment predictions
    Classify-->>Main: Classification results
    
    Main-->>API: Features + Results
    API->>API: Format JSON response
    API-->>Client: JSON {features, classification, productID}
```

## Deployment Architecture

```mermaid
graph TB
    subgraph "Runtime Environment"
        subgraph "Conda Environment"
            Python[Python Runtime]
            Flask[Flask Server]
            SpaCy[spaCy Library]
            SKLearn[scikit-learn]
            FastText[FastText Library]
            Pandas[Pandas/NumPy]
        end
        
        subgraph "File System"
            CSV[csv_files/]
            Models[models/]
            Code[Python Modules]
        end
        
        subgraph "Process"
            Server[Flask App Process]
        end
    end
    
    Server --> Flask
    Server --> Code
    Code --> CSV
    Code --> Models
    Flask --> Python
    Code --> SpaCy
    Code --> SKLearn
    Code --> FastText
    Code --> Pandas
```

## Model Training vs Inference Architecture

### Training Mode
```mermaid
graph LR
    TrainData[training.csv] --> Preprocess
    Preprocess --> FeatureExt
    FeatureExt --> FilterReviews[Single-Aspect Filter]
    FilterReviews --> Postprocess[Stopword Removal]
    Postprocess --> TFIDF[TF-IDF Vectorizer]
    TFIDF --> LR[Logistic Regression]
    LR --> CrossVal[5-Fold CV]
    CrossVal --> SaveModel[Save to models/]
```

### Inference Mode
```mermaid
graph LR
    InputCSV[Input CSV] --> Preprocess
    Preprocess --> SpaCyObj[spaCy Objects]
    LoadedModels[Loaded Models] --> Classify
    SpaCyObj --> FeatureExt
    FeatureExt --> Features
    Features --> Classify
    SpaCyObj --> Classify
    Classify --> Results[Classification Results]
```

## Technology Stack

| Layer | Technology | Version/Model |
|-------|-----------|---------------|
| Web Framework | Flask | Latest |
| NLP Processing | spaCy | en_core_web_sm |
| Word Embeddings | FastText | CBOW |
| ML Model | scikit-learn | Logistic Regression |
| Feature Engineering | TF-IDF | 1-3 grams |
| Data Processing | Pandas/NumPy | Latest |
| Model Persistence | joblib | Latest |
| Similarity Matching | spaCy Matcher | Pattern-based |
| Text Vectorization | sklearn TfidfVectorizer | Latest |

## Design Patterns

### 1. Pipeline Pattern
- Sequential data processing through preprocessing → feature extraction → classification

### 2. Strategy Pattern
- Different preprocessing strategies for training vs inference
- Configurable model selection (Logistic Regression vs Random Forest)

### 3. Factory Pattern
- Model factory functions: `get_model()`, `get_ft_model()`
- Lazy loading with persistence check

### 4. Singleton Pattern
- Single instance of spaCy pipeline
- Single instance of trained models

## Performance Considerations

### 1. Model Caching
- Pre-trained models loaded once at startup
- Avoids retraining on every request

### 2. spaCy Pipeline Optimization
- Selective pipe disabling for faster processing
- Batch processing with `nlp.pipe()`

### 3. Feature Extraction Optimization
- Top 5% feature selection reduces dimensionality
- Cosine similarity threshold (0.62-0.64) for clustering

### 4. Memory Management
- DataFrame operations with in-place modifications
- Efficient data structures (OrderedDict for features)

## Scalability Considerations

### Current Limitations
- Single-threaded Flask server
- In-memory data processing
- File-based model storage

### Potential Improvements
- Multi-worker WSGI server (Gunicorn, uWSGI)
- Batch processing for large datasets
- Database integration for results storage
- Model versioning system
- Caching layer (Redis) for frequent requests
- Microservices architecture for independent scaling

## Security Considerations

- Input validation for filename parameter
- CSV file path sanitization
- Error handling with try-except blocks
- No authentication/authorization (future enhancement)

## Error Handling Strategy

1. **Data Validation**: NaN removal, empty review filtering
2. **Model Loading**: Fallback to training if model not found
3. **Classification**: Skip invalid sentences (no features, multiple categories)
4. **API Level**: Default filename handling on KeyError

## Monitoring & Observability

### Current Implementation
- Console logging for model loading status
- Training metrics output (accuracy, precision, recall)
- Cross-validation scores display

### Recommended Additions
- Request/response logging
- Performance metrics (latency, throughput)
- Model prediction confidence scores
- Error rate tracking
- Resource utilization monitoring
