# UML Use Case Diagram - Sentiment Analysis System

## System Use Case Overview

```mermaid
graph TB
    subgraph "Sentiment Analysis System"
        UC1[Classify Product Reviews]
        UC2[Extract Product Features]
        UC3[Train Sentiment Model]
        UC4[Predict Sentiment]
        UC5[Load Trained Models]
        UC6[Preprocess Text Data]
        UC7[Generate Analysis Report]
        UC8[Manage Training Data]
        UC9[Configure System]
        UC10[Monitor System Performance]
    end
    
    subgraph "Actors"
        EndUser[End User]
        DataScientist[Data Scientist]
        SystemAdmin[System Administrator]
        APIClient[API Client Application]
    end
    
    EndUser -->|Initiates| UC1
    APIClient -->|Calls| UC1
    
    DataScientist -->|Executes| UC3
    DataScientist -->|Manages| UC8
    DataScientist -->|Reviews| UC7
    
    SystemAdmin -->|Performs| UC9
    SystemAdmin -->|Monitors| UC10
    
    UC1 -.->|includes| UC6
    UC1 -.->|includes| UC2
    UC1 -.->|includes| UC4
    UC1 -.->|includes| UC5
    UC1 -.->|includes| UC7
    
    UC3 -.->|includes| UC6
    UC3 -.->|includes| UC2
    UC3 -.->|includes| UC8
    
    UC4 -.->|requires| UC5
```

## Detailed Use Cases

### 1. Primary Use Cases

#### UC1: Classify Product Reviews

```mermaid
graph LR
    Actor[End User / API Client]
    UC[UC1: Classify Product Reviews]
    
    subgraph "Preconditions"
        P1[CSV file with reviews exists]
        P2[Models are trained/loaded]
        P3[System is running]
    end
    
    subgraph "Main Flow"
        S1[1. Submit CSV filename]
        S2[2. System loads CSV data]
        S3[3. Preprocess reviews]
        S4[4. Extract features]
        S5[5. Classify sentiments]
        S6[6. Generate report]
        S7[7. Return JSON response]
    end
    
    subgraph "Postconditions"
        Post1[Sentiments classified]
        Post2[Features identified]
        Post3[Report generated]
    end
    
    subgraph "Alternative Flows"
        A1[File not found: Return error]
        A2[Invalid format: Return error]
        A3[No features found: Return empty results]
    end
    
    Actor --> UC
    UC --> P1
    UC --> P2
    UC --> P3
    
    UC --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> S6
    S6 --> S7
    
    S7 --> Post1
    S7 --> Post2
    S7 --> Post3
    
    S2 -.->|Error| A1
    S3 -.->|Error| A2
    S4 -.->|No features| A3
```

**Use Case: Classify Product Reviews**

| Element | Description |
|---------|-------------|
| **ID** | UC1 |
| **Name** | Classify Product Reviews |
| **Actors** | End User, API Client Application |
| **Preconditions** | - CSV file exists in csv_files/ directory<br>- Models are trained or available<br>- Flask server is running |
| **Trigger** | User sends POST request to /classify endpoint |
| **Main Flow** | 1. User provides CSV filename (or uses default)<br>2. System loads CSV file from csv_files/ directory<br>3. System preprocesses review text (normalization, tokenization)<br>4. System extracts product features from reviews<br>5. System maps sentences to features<br>6. System predicts sentiment for each sentence<br>7. System generates classification report<br>8. System returns JSON response with features and sentiments |
| **Postconditions** | - All valid sentences classified<br>- Features extracted and counted<br>- Positive/negative counts calculated<br>- JSON report returned to client |
| **Alternative Flows** | **A1**: CSV file not found → Return error message<br>**A2**: Invalid CSV format → Return error message<br>**A3**: No features found → Return empty feature list<br>**A4**: Model not trained → Trigger model training first |
| **Business Rules** | - Only sentences with single feature category are classified<br>- Sentences must have minimum 2 valid tokens<br>- Ratings 4-5 = Positive, 1-3 = Negative |

---

#### UC2: Extract Product Features

```mermaid
graph TB
    Actor[Data Scientist / System]
    UC[UC2: Extract Product Features]
    
    subgraph "Process Steps"
        S1[Extract all nouns from reviews]
        S2[Extract noun phrases]
        S3[Filter invalid nouns]
        S4[Select top 5% features]
        S5[Apply association rule mining]
        S6[Cluster similar features]
        S7[Sort by frequency]
        S8[Return feature buckets]
    end
    
    Actor --> UC
    UC --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> S6
    S6 --> S7
    S7 --> S8
```

**Use Case: Extract Product Features**

| Element | Description |
|---------|-------------|
| **ID** | UC2 |
| **Name** | Extract Product Features |
| **Actors** | System (automated), Data Scientist (manual trigger) |
| **Preconditions** | - Reviews are preprocessed<br>- spaCy objects created<br>- FastText model loaded |
| **Trigger** | Called during classification or training process |
| **Main Flow** | 1. Extract all nouns from spaCy documents<br>2. Extract noun phrases using pattern matching<br>3. Filter nouns (length >= 3, no numbers)<br>4. Select top 5% most frequent nouns<br>5. Apply association rule mining (confidence > 0.4)<br>6. Cluster similar features using cosine similarity (threshold 0.62-0.64)<br>7. Sort features by frequency<br>8. Return ordered dictionary of feature buckets |
| **Postconditions** | - Product features identified<br>- Related features grouped<br>- Features ranked by importance |
| **Business Rules** | - Minimum noun length: 3 characters<br>- Top features: 5% of all nouns<br>- Association confidence: > 0.4<br>- Similarity threshold: 0.62-0.64 |

---

#### UC3: Train Sentiment Model

```mermaid
graph TB
    Actor[Data Scientist]
    UC[UC3: Train Sentiment Model]
    
    subgraph "Training Process"
        S1[Load training.csv]
        S2[Preprocess training data]
        S3[Extract features]
        S4[Filter single-aspect reviews]
        S5[Remove stopwords]
        S6[Convert ratings to labels]
        S7[Build TF-IDF + LR pipeline]
        S8[Perform 5-fold cross-validation]
        S9[Train final model]
        S10[Save model to disk]
    end
    
    subgraph "Evaluation"
        E1[Calculate accuracy]
        E2[Calculate precision]
        E3[Calculate recall]
        E4[Print metrics]
    end
    
    Actor --> UC
    UC --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> S6
    S6 --> S7
    S7 --> S8
    
    S8 --> E1
    S8 --> E2
    S8 --> E3
    E1 --> E4
    E2 --> E4
    E3 --> E4
    
    E4 --> S9
    S9 --> S10
```

**Use Case: Train Sentiment Model**

| Element | Description |
|---------|-------------|
| **ID** | UC3 |
| **Name** | Train Sentiment Model |
| **Actors** | Data Scientist, System (on first run) |
| **Preconditions** | - training.csv exists with labeled data<br>- FastText model is available<br>- Sufficient computational resources |
| **Trigger** | Model file not found OR manual training request |
| **Main Flow** | 1. Load training.csv with reviews and ratings<br>2. Preprocess all review text<br>3. Extract product features<br>4. Filter reviews discussing single aspect only<br>5. Apply postprocessing (stopword removal)<br>6. Convert ratings to Positive/Negative labels<br>7. Create TF-IDF + Logistic Regression pipeline<br>8. Perform 5-fold cross-validation<br>9. Print evaluation metrics (accuracy, precision, recall)<br>10. Train final model on full dataset<br>11. Save model to models/model.joblib |
| **Postconditions** | - Trained model saved to disk<br>- Evaluation metrics displayed<br>- Model ready for inference |
| **Alternative Flows** | **A1**: Insufficient training data → Display error<br>**A2**: Training fails → Display error and exit<br>**A3**: Low accuracy → Suggest parameter tuning |
| **Business Rules** | - Only single-aspect reviews used for training<br>- Ratings 4-5 → Positive, 1-3 → Negative<br>- Minimum 3 tokens per review<br>- Cross-validation: 5 folds |

---

### 2. Supporting Use Cases

#### UC4: Predict Sentiment

```mermaid
graph LR
    System[Classification System]
    UC[UC4: Predict Sentiment]
    
    subgraph "Prediction Steps"
        S1[Receive sentence text]
        S2[Transform with TF-IDF]
        S3[Apply Logistic Regression]
        S4[Return sentiment label]
    end
    
    System --> UC
    UC --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
```

**Use Case: Predict Sentiment**

| Element | Description |
|---------|-------------|
| **ID** | UC4 |
| **Name** | Predict Sentiment |
| **Actors** | Classification Module (internal) |
| **Preconditions** | - Sentiment model loaded<br>- Sentence text available |
| **Trigger** | Called by classification module for each valid sentence |
| **Main Flow** | 1. Receive preprocessed sentence text<br>2. Transform text using TF-IDF vectorizer<br>3. Apply Logistic Regression classifier<br>4. Return predicted sentiment (Positive/Negative) |
| **Postconditions** | Sentiment label assigned to sentence |

---

#### UC5: Load Trained Models

```mermaid
graph TB
    System[System Initialization]
    UC[UC5: Load Trained Models]
    
    subgraph "Loading Process"
        Check{Models exist?}
        Load[Load from disk]
        Train[Trigger training]
        Store[Store in memory]
    end
    
    System --> UC
    UC --> Check
    Check -->|Yes| Load
    Check -->|No| Train
    Load --> Store
    Train --> Store
```

**Use Case: Load Trained Models**

| Element | Description |
|---------|-------------|
| **ID** | UC5 |
| **Name** | Load Trained Models |
| **Actors** | System (automated on startup) |
| **Preconditions** | System is starting up |
| **Trigger** | Flask server initialization OR model access request |
| **Main Flow** | 1. Check if models/model.joblib exists<br>2. If exists: Load model using joblib<br>3. If not exists: Trigger model training (UC3)<br>4. Load FastText model (models/fasttext_model_cbow.bin)<br>5. Load spaCy en_core_web_sm model<br>6. Store models in memory for reuse |
| **Postconditions** | All models loaded and ready for inference |

---

#### UC6: Preprocess Text Data

```mermaid
graph TB
    System[Preprocessing System]
    UC[UC6: Preprocess Text Data]
    
    subgraph "Preprocessing Steps"
        S1[Convert to lowercase]
        S2[Reduce lengthening]
        S3[Tokenize with spaCy]
        S4[Normalize apostrophes]
        S5[Remove special characters]
        S6[Normalize whitespace]
        S7[Validate text length]
    end
    
    System --> UC
    UC --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> S6
    S6 --> S7
```

**Use Case: Preprocess Text Data**

| Element | Description |
|---------|-------------|
| **ID** | UC6 |
| **Name** | Preprocess Text Data |
| **Actors** | System (automated) |
| **Preconditions** | Raw text data available |
| **Trigger** | Called before feature extraction or training |
| **Main Flow** | 1. Convert text to lowercase<br>2. Reduce exaggerated lengthening (e.g., "goooood" → "good")<br>3. Tokenize using spaCy<br>4. Normalize apostrophes using constants mapping<br>5. Remove special characters (keep alphanumeric and punctuation)<br>6. Normalize whitespace and newlines<br>7. Validate minimum token count (>= 3)<br>8. Return cleaned text |
| **Postconditions** | Text is normalized and ready for processing |

---

#### UC7: Generate Analysis Report

```mermaid
graph TB
    System[Reporting System]
    UC[UC7: Generate Analysis Report]
    
    subgraph "Report Generation"
        S1[Aggregate classification results]
        S2[Count sentiments per feature]
        S3[List related features]
        S4[Format as JSON]
        S5[Include metadata]
        S6[Return report]
    end
    
    System --> UC
    UC --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> S6
```

**Use Case: Generate Analysis Report**

| Element | Description |
|---------|-------------|
| **ID** | UC7 |
| **Name** | Generate Analysis Report |
| **Actors** | API Server (automated) |
| **Preconditions** | Classification complete, features extracted |
| **Trigger** | Called after successful classification |
| **Main Flow** | 1. Aggregate all classification results<br>2. Count positive sentiments per feature<br>3. Count negative sentiments per feature<br>4. List related features for each main feature<br>5. Build classification list with categories and sentences<br>6. Format as JSON with structure: {features, classification, productID}<br>7. Return JSON report to client |
| **Postconditions** | Comprehensive JSON report delivered to client |

---

### 3. Administrative Use Cases

#### UC8: Manage Training Data

```mermaid
graph TB
    Actor[Data Scientist]
    UC[UC8: Manage Training Data]
    
    subgraph "Data Management"
        S1[Add new training samples]
        S2[Update existing samples]
        S3[Validate data format]
        S4[Clean data]
        S5[Export processed data]
    end
    
    Actor --> UC
    UC --> S1
    UC --> S2
    UC --> S3
    UC --> S4
    UC --> S5
```

**Use Case: Manage Training Data**

| Element | Description |
|---------|-------------|
| **ID** | UC8 |
| **Name** | Manage Training Data |
| **Actors** | Data Scientist |
| **Preconditions** | Access to csv_files/ directory |
| **Trigger** | Need to improve model accuracy or add new data |
| **Main Flow** | 1. Add new reviews to training.csv<br>2. Update existing samples if needed<br>3. Validate CSV format (reviewText, rating columns)<br>4. Clean data (remove duplicates, fix formatting)<br>5. Export processed data for FastText training (fasttext_data.txt)<br>6. Trigger model retraining |
| **Postconditions** | Training data updated, ready for retraining |

---

#### UC9: Configure System

```mermaid
graph TB
    Actor[System Administrator]
    UC[UC9: Configure System]
    
    subgraph "Configuration Tasks"
        S1[Set environment variables]
        S2[Configure Flask settings]
        S3[Set model parameters]
        S4[Configure file paths]
        S5[Set API port]
    end
    
    Actor --> UC
    UC --> S1
    UC --> S2
    UC --> S3
    UC --> S4
    UC --> S5
```

**Use Case: Configure System**

| Element | Description |
|---------|-------------|
| **ID** | UC9 |
| **Name** | Configure System |
| **Actors** | System Administrator |
| **Preconditions** | System installed, environment set up |
| **Trigger** | Initial setup or configuration change needed |
| **Main Flow** | 1. Set FLASK_APP environment variable<br>2. Configure Flask environment (development/production)<br>3. Set model hyperparameters in code<br>4. Configure file paths for CSV and models<br>5. Set API port (default: 5000)<br>6. Install required dependencies<br>7. Download spaCy model |
| **Postconditions** | System configured and ready to run |

---

#### UC10: Monitor System Performance

```mermaid
graph TB
    Actor[System Administrator]
    UC[UC10: Monitor System Performance]
    
    subgraph "Monitoring Activities"
        S1[Check response times]
        S2[Monitor memory usage]
        S3[Review error logs]
        S4[Track API requests]
        S5[Verify model accuracy]
    end
    
    Actor --> UC
    UC --> S1
    UC --> S2
    UC --> S3
    UC --> S4
    UC --> S5
```

**Use Case: Monitor System Performance**

| Element | Description |
|---------|-------------|
| **ID** | UC10 |
| **Name** | Monitor System Performance |
| **Actors** | System Administrator |
| **Preconditions** | System is running in production |
| **Trigger** | Regular monitoring schedule or performance issues |
| **Main Flow** | 1. Check API response times<br>2. Monitor memory usage (spaCy, FastText models)<br>3. Review error logs for failures<br>4. Track number of API requests<br>5. Verify classification accuracy on sample data<br>6. Identify bottlenecks<br>7. Optimize if needed |
| **Postconditions** | Performance metrics documented, issues identified |

---

## Actor Descriptions

| Actor | Description | Responsibilities |
|-------|-------------|------------------|
| **End User** | Person using the system via API | Submit classification requests, review results |
| **API Client Application** | Automated system calling the API | Send batch requests, integrate results into applications |
| **Data Scientist** | ML expert maintaining the system | Train models, manage training data, evaluate performance |
| **System Administrator** | Technical operator of the system | Configure system, monitor performance, maintain infrastructure |

---

## Use Case Relationships

### Include Relationships
- UC1 (Classify Reviews) **includes** UC6 (Preprocess Text)
- UC1 (Classify Reviews) **includes** UC2 (Extract Features)
- UC1 (Classify Reviews) **includes** UC4 (Predict Sentiment)
- UC1 (Classify Reviews) **includes** UC5 (Load Models)
- UC1 (Classify Reviews) **includes** UC7 (Generate Report)
- UC3 (Train Model) **includes** UC6 (Preprocess Text)
- UC3 (Train Model) **includes** UC2 (Extract Features)

### Extend Relationships
- UC3 (Train Model) **extends** UC5 (Load Models) - when model not found
- UC8 (Manage Training Data) **extends** UC3 (Train Model) - when data updated

### Generalization
- API Client Application **is a** End User (specialized actor)

---

## System Boundary

```mermaid
graph TB
    subgraph "Sentiment Analysis System Boundary"
        API[REST API Interface]
        Core[Core ML Pipeline]
        Storage[Data & Model Storage]
    end
    
    subgraph "External Actors"
        Users[End Users]
        Clients[API Clients]
        DS[Data Scientists]
        Admin[Administrators]
    end
    
    subgraph "External Systems"
        FileSystem[File System]
        Libraries[External Libraries - spaCy, scikit-learn, FastText]
    end
    
    Users --> API
    Clients --> API
    DS --> Core
    Admin --> Core
    
    Core --> Storage
    Storage --> FileSystem
    Core --> Libraries
```

---

## Use Case Priority Matrix

| Use Case | Priority | Frequency | Complexity |
|----------|----------|-----------|------------|
| UC1: Classify Product Reviews | High | Very High | Medium |
| UC2: Extract Product Features | High | High | High |
| UC3: Train Sentiment Model | High | Low | High |
| UC4: Predict Sentiment | High | Very High | Low |
| UC5: Load Trained Models | High | Low | Low |
| UC6: Preprocess Text Data | High | Very High | Medium |
| UC7: Generate Analysis Report | Medium | High | Low |
| UC8: Manage Training Data | Medium | Low | Medium |
| UC9: Configure System | Low | Very Low | Low |
| UC10: Monitor System Performance | Medium | Medium | Medium |

---

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Classification Accuracy | > 85% | Model evaluation metrics |
| API Response Time | < 5 seconds | End-to-end request processing |
| Feature Extraction Precision | > 80% | Manual review of extracted features |
| Model Training Time | < 30 minutes | Time to train from scratch |
| System Uptime | > 99% | Availability monitoring |
| Error Rate | < 5% | Failed requests / total requests |
