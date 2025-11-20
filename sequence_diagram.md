# UML Sequence Diagrams - Sentiment Analysis System

## 1. Complete Request-Response Flow

```mermaid
sequenceDiagram
    actor Client
    participant API as Flask Server
    participant Main as Main Orchestrator
    participant Preproc as Preprocessing
    participant FeatExt as Feature Extraction
    participant Classify as Classification
    participant Models as Model Storage
    participant SpaCy as spaCy Pipeline
    participant FT as FastText Model
    
    Client->>+API: POST /classify {filename: "vivo.csv"}
    API->>API: Extract filename from request
    
    API->>+Main: get_features_and_classification("vivo.csv")
    
    Note over Main: Load CSV Data
    Main->>Main: pd.read_csv("csv_files/vivo.csv")
    
    Note over Main,Preproc: Preprocessing Phase
    Main->>+Preproc: preprocess(df, nlp)
    Preproc->>Preproc: Drop NaN values
    loop For each review text
        Preproc->>+SpaCy: preprocess_text(text)
        SpaCy->>SpaCy: Tokenize & normalize
        SpaCy-->>-Preproc: Cleaned text
    end
    Preproc-->>-Main: Cleaned DataFrame
    
    Main->>+Preproc: construct_spacy_obj(df, nlp)
    Preproc->>+SpaCy: nlp.pipe(df['reviewText'])
    SpaCy-->>-Preproc: List of Doc objects
    Preproc->>Preproc: Add spacyObj column to df
    Preproc-->>-Main: DataFrame with spaCy objects
    
    Note over Main,FeatExt: Feature Extraction Phase
    Main->>+FeatExt: feature_extraction(df, ft_model, nlp)
    
    FeatExt->>FeatExt: Extract all nouns from reviews
    FeatExt->>FeatExt: Count noun frequencies
    FeatExt->>FeatExt: Extract noun phrases using Matcher
    FeatExt->>FeatExt: Filter invalid nouns
    FeatExt->>FeatExt: Select top 5% features
    
    loop Association Rule Mining
        FeatExt->>FeatExt: Check noun phrase combinations
        FeatExt->>FeatExt: Calculate confidence > 0.4
        FeatExt->>FeatExt: Group related features
    end
    
    loop Similarity Clustering
        FeatExt->>+FT: get_word_vector(feature1)
        FT-->>-FeatExt: Vector embedding
        FeatExt->>+FT: get_word_vector(feature2)
        FT-->>-FeatExt: Vector embedding
        FeatExt->>FeatExt: Calculate cosine similarity
        FeatExt->>FeatExt: Merge if similarity > 0.62
    end
    
    FeatExt->>FeatExt: Sort features by frequency
    FeatExt-->>-Main: OrderedDict of feature buckets
    
    Note over Main,Classify: Classification Phase
    Main->>+Classify: classify(df, features, model)
    
    Classify->>Classify: construct_rev_lookup(features)
    
    loop For each review
        loop For each sentence
            Classify->>Classify: Validate sentence (>1 valid token)
            Classify->>Classify: Map sentence to category
            
            alt Single category found
                Classify->>+Models: model.predict([sentence])
                Models->>Models: TF-IDF transform
                Models->>Models: Logistic Regression predict
                Models-->>-Classify: Sentiment (Positive/Negative)
                Classify->>Classify: Store result
            else Multiple categories
                Classify->>Classify: Skip sentence
            else No category
                Classify->>Classify: Skip sentence
            end
        end
    end
    
    Classify->>Classify: Build results DataFrame
    Classify-->>-Main: (results_df, multi_cat_df, no_cat_df)
    
    Main-->>-API: (features, results_df)
    
    Note over API: Format Response
    API->>API: Build final_features dict
    loop For each feature
        API->>API: Count positive sentiments
        API->>API: Count negative sentiments
        API->>API: Add related features
    end
    
    API->>API: Build classification list
    API->>API: Extract productID from filename
    API->>API: Construct JSON response
    
    API-->>-Client: JSON Response
```

## 2. Model Training Sequence

```mermaid
sequenceDiagram
    participant Main as Main Orchestrator
    participant Train as Training Module
    participant FeatExt as Feature Extraction
    participant SpaCy as spaCy Pipeline
    participant FT as FastText Model
    participant Storage as File Storage
    participant CV as Cross Validator
    
    Main->>+Train: get_model(nlp, ft_model)
    
    Train->>Storage: Check if models/model.joblib exists
    
    alt Model exists
        Storage-->>Train: Model found
        Train->>+Storage: load('models/model.joblib')
        Storage-->>-Train: Loaded model
        Train-->>Main: Existing model
    else Model not found
        Note over Train: Training Mode Activated
        
        Train->>+Storage: read_csv('csv_files/training.csv')
        Storage-->>-Train: Training DataFrame
        
        Train->>Train: Drop NaN values
        
        loop For each review
            Train->>+SpaCy: preprocess(reviewText, nlp)
            SpaCy->>SpaCy: Lowercase, tokenize, normalize
            SpaCy-->>-Train: Cleaned text
        end
        
        Train->>Train: Drop NaN after preprocessing
        
        Train->>+SpaCy: construct_spacy_obj(df, nlp)
        SpaCy-->>-Train: DataFrame with spaCy objects
        
        Train->>+FeatExt: feature_extraction(train_data, ft_model, nlp)
        FeatExt-->>-Train: Feature buckets
        
        Train->>Train: get_sigle_aspect_reviews(train_data, features)
        
        loop For each review
            Train->>+SpaCy: postprocess(review, nlp)
            SpaCy->>SpaCy: Remove stopwords
            SpaCy-->>-Train: Postprocessed text
        end
        
        Train->>Train: Prepare X_train (reviewText)
        Train->>Train: Prepare y_train (Positive/Negative labels)
        
        Note over Train: Create Pipeline
        Train->>Train: Create TfidfVectorizer(min_df=0.00006, ngram_range=(1,3))
        Train->>Train: Create LogisticRegression(solver='lbfgs', max_iter=175)
        Train->>Train: Build Pipeline([tfidf, lr])
        
        Note over Train,CV: 5-Fold Cross Validation
        Train->>+CV: cross_validate(pipeline, X_train, y_train, cv=5)
        
        loop 5 folds
            CV->>CV: Split train/validation
            CV->>CV: Fit on train
            CV->>CV: Evaluate on validation
            CV->>CV: Calculate accuracy, precision, recall
        end
        
        CV-->>-Train: Cross-validation scores
        
        Train->>Train: Print evaluation metrics
        Train->>Train: pipeline.fit(X_train, y_train)
        
        Train->>+Storage: dump(pipeline, 'models/model.joblib')
        Storage-->>-Train: Model saved
        
        Train-->>Main: Trained model
    end
    
    Main->>Main: Store model for inference
```

## 3. Feature Extraction Detailed Sequence

```mermaid
sequenceDiagram
    participant Main as Main Orchestrator
    participant FeatExt as Feature Extraction
    participant SpaCy as spaCy Docs
    participant Matcher as spaCy Matcher
    participant FT as FastText Model
    participant Util as Utility Functions
    
    Main->>+FeatExt: feature_extraction(df, ft_model, nlp)
    
    Note over FeatExt,SpaCy: Step 1: Extract Nouns
    loop For each review in df['spacyObj']
        FeatExt->>+SpaCy: Iterate tokens
        loop For each token
            SpaCy->>SpaCy: Check if pos_ == "NOUN"
            SpaCy-->>FeatExt: Noun token
        end
        SpaCy-->>-FeatExt: All nouns
    end
    
    FeatExt->>FeatExt: Create Series(all_nouns)
    FeatExt->>FeatExt: unique_nouns = all_nouns.value_counts()
    
    Note over FeatExt,Matcher: Step 2: Extract Noun Phrases
    FeatExt->>+Matcher: Create Matcher(nlp.vocab)
    FeatExt->>Matcher: add('NounPhrases', [[NN, NN]])
    
    loop For each review in df['spacyObj']
        FeatExt->>Matcher: matcher(review)
        Matcher-->>FeatExt: Matched phrases (start, end)
        FeatExt->>FeatExt: Extract text from span
    end
    Matcher-->>-FeatExt: All noun phrases
    
    FeatExt->>FeatExt: unique_noun_phrases = noun_phrases.value_counts()
    
    Note over FeatExt: Step 3: Filter Invalid Nouns
    loop For each noun in unique_nouns
        FeatExt->>FeatExt: Check length >= 3
        FeatExt->>FeatExt: Check no numbers
        alt Invalid
            FeatExt->>FeatExt: Delete from unique_nouns
        end
    end
    
    Note over FeatExt: Step 4: Select Top Features
    FeatExt->>FeatExt: top2 = len(unique_nouns) * 0.05
    FeatExt->>FeatExt: top_features = unique_nouns[0:top2]
    FeatExt->>FeatExt: Create OrderedDict features_bucket
    
    Note over FeatExt: Step 5: Association Rule Mining
    loop For feature1 in top_features
        loop For feature2 in top_features
            FeatExt->>FeatExt: Check if 'feature1 feature2' in phrases
            
            alt Phrase exists
                FeatExt->>FeatExt: Identify lesser occurring noun
                FeatExt->>FeatExt: confidence = phrase_count / noun_count
                
                alt confidence > 0.4
                    FeatExt->>FeatExt: Add to features_bucket[often_noun]
                    FeatExt->>FeatExt: Remove lesser_noun from top_features_set
                end
            end
        end
    end
    
    Note over FeatExt,FT: Step 6: Add Top 20 Features
    FeatExt->>FeatExt: top_features_to_add = top 20 from top_features
    
    loop For feature in top 20
        loop For existing feature in features_bucket
            FeatExt->>+FT: get_word_vector(feature)
            FT-->>-FeatExt: Vector1
            FeatExt->>+FT: get_word_vector(existing_feature)
            FT-->>-FeatExt: Vector2
            
            FeatExt->>+Util: cosine_similarity(Vector1, Vector2)
            Util-->>-FeatExt: Similarity score
            
            alt similarity > 0.64
                FeatExt->>FeatExt: Remove feature from top_features_to_add
            end
        end
    end
    
    Note over FeatExt,FT: Step 7: Remove Duplicates in Top 20
    loop For feature1 in top_features_to_add
        loop For feature2 in top_features_to_add
            FeatExt->>+FT: Calculate similarity
            FT-->>-FeatExt: Similarity score
            
            alt 0.64 < similarity < 0.99
                FeatExt->>FeatExt: Remove lesser frequent feature
            end
        end
    end
    
    loop For feature in top_features_to_add
        FeatExt->>FeatExt: features_bucket[feature] = []
    end
    
    Note over FeatExt,FT: Step 8: Cluster Similar Features
    loop For remaining feature in top_features_set
        FeatExt->>FeatExt: best_similarity = 0
        
        loop For main_feature in features_bucket
            FeatExt->>+FT: Calculate similarity
            FT-->>-FeatExt: Similarity score
            
            alt 0.62 < similarity <= 0.99
                FeatExt->>FeatExt: Update best_similarity
                FeatExt->>FeatExt: Track most_matching_feature
            end
        end
        
        alt best_similarity found
            FeatExt->>FeatExt: Append to features_bucket[most_matching]
        end
    end
    
    Note over FeatExt: Step 9: Sort by Frequency
    loop For each feature in features_bucket
        FeatExt->>FeatExt: Get count from unique_nouns
        FeatExt->>FeatExt: Create (feature, count) pair
    end
    
    FeatExt->>FeatExt: Sort by count descending
    FeatExt->>FeatExt: Create final OrderedDict
    
    FeatExt-->>-Main: final_features (OrderedDict)
```

## 4. Classification Process Sequence

```mermaid
sequenceDiagram
    participant Main as Main Orchestrator
    participant Classify as Classification Module
    participant Lookup as Lookup Builder
    participant Validator as Sentence Validator
    participant Model as Sentiment Model
    participant Results as Results Builder
    
    Main->>+Classify: classify(df, features, model)
    
    Note over Classify,Lookup: Build Reverse Lookup
    Classify->>+Lookup: construct_rev_lookup(features)
    
    loop For each bucket in features
        Lookup->>Lookup: bucket_lookup[bucket] = bucket
        
        loop For each similar_feature
            Lookup->>Lookup: bucket_lookup[similar_feature] = bucket
        end
    end
    
    Lookup-->>-Classify: bucket_lookup dict
    
    Classify->>Classify: Initialize result lists
    Classify->>Classify: invalid_pos = {PRON, AUX, DET}
    
    Note over Classify: Process Reviews
    loop For each review in df['spacyObj']
        loop For each sentence in review.sents
            
            Note over Classify,Validator: Validate Sentence
            Classify->>+Validator: Check valid tokens
            Validator->>Validator: no_of_valid_tokens = 0
            
            loop For each token in sentence
                Validator->>Validator: Check is_alpha
                Validator->>Validator: Check pos_ not in invalid_pos
                alt Valid token
                    Validator->>Validator: Increment counter
                end
                alt no_of_valid_tokens > 1
                    Validator->>Validator: Break loop
                end
            end
            
            Validator-->>-Classify: no_of_valid_tokens
            
            alt no_of_valid_tokens < 2
                Classify->>Classify: Continue (skip sentence)
            else Valid sentence
                Classify->>Classify: cat = None, flag = True
                
                Note over Classify: Map to Category
                loop For each token in sentence
                    alt token.text in lookup
                        alt cat is None
                            Classify->>Classify: cat = lookup[token.text]
                        else cat != lookup[token.text]
                            Classify->>Classify: flag = False
                            Classify->>Classify: Add to more_than_one_sents
                            Classify->>Classify: Break
                        end
                    end
                end
                
                alt cat is None
                    Classify->>Classify: flag = False
                    Classify->>Classify: Add to no_cat_sents
                end
                
                Note over Classify,Model: Predict Sentiment
                alt flag is True (single category)
                    Classify->>+Model: predict([sentence.text])
                    Model->>Model: TF-IDF transform
                    Model->>Model: Logistic Regression predict
                    Model-->>-Classify: Sentiment prediction
                    
                    Classify->>Classify: Append to features list
                    Classify->>Classify: Append to sentences list
                    Classify->>Classify: Append to sentiments list
                end
            end
        end
    end
    
    Note over Classify,Results: Build Result DataFrames
    Classify->>+Results: Create results DataFrame
    Results->>Results: DataFrame({'category': features, 'sentence': sentences, 'sentiment': sentiments})
    Results-->>-Classify: results_df
    
    Classify->>+Results: Create no_cat DataFrame
    Results->>Results: DataFrame({'sentence': no_cat_sents})
    Results-->>-Classify: no_cat_df
    
    Classify->>+Results: Create more_than_one DataFrame
    Results->>Results: DataFrame({'sentences': more_than_one_sents})
    Results-->>-Classify: more_than_one_df
    
    Classify-->>-Main: (results_df, more_than_one_df, no_cat_df)
```

## 5. FastText Model Initialization Sequence

```mermaid
sequenceDiagram
    participant Main as Main Orchestrator
    participant FT as FastText Module
    participant Storage as File Storage
    participant FTLib as FastText Library
    
    Main->>+FT: get_model()
    
    FT->>+Storage: Check if models/fasttext_model_cbow.bin exists
    
    alt Model exists
        Storage-->>FT: File found
        Storage-->>-FT: File path
        
        FT->>+FTLib: load_model('models/fasttext_model_cbow.bin')
        FTLib->>FTLib: Read binary model file
        FTLib->>FTLib: Initialize model weights
        FTLib-->>-FT: Loaded FastText model
        
        FT->>FT: Print "FastText model already exists"
        FT-->>Main: Loaded model
        
    else Model not found
        Storage-->>-FT: File not found
        
        FT->>FT: Print "Training FastText model"
        
        FT->>+Storage: Read 'csv_files/fasttext_data.txt'
        Storage-->>-FT: Training text data
        
        FT->>+FTLib: train_unsupervised(data, model='cbow')
        
        Note over FTLib: Training Process
        FTLib->>FTLib: Initialize CBOW architecture
        FTLib->>FTLib: Build vocabulary
        FTLib->>FTLib: Create word embeddings
        FTLib->>FTLib: Train on text corpus
        FTLib->>FTLib: Optimize embeddings
        
        FTLib-->>-FT: Trained model
        
        FT->>+Storage: save_model('models/fasttext_model_cbow.bin')
        Storage->>Storage: Write binary model file
        Storage-->>-FT: Model saved
        
        FT-->>Main: Trained model
    end
    
    Main->>Main: Store ft_model for pipeline
```

## 6. Error Handling Sequence

```mermaid
sequenceDiagram
    actor Client
    participant API as Flask Server
    participant Main as Main Orchestrator
    participant Module as Processing Module
    
    Client->>+API: POST /classify {invalid data}
    
    API->>API: try: extract filename
    
    alt KeyError (no filename)
        API->>API: catch KeyError
        API->>API: filename = "vivo.csv" (default)
    end
    
    API->>+Main: get_features_and_classification(filename)
    
    Main->>Main: try: pd.read_csv()
    
    alt File not found
        Main->>Main: catch FileNotFoundError
        Main-->>API: Error response
        API-->>Client: Error JSON
    else Data processing error
        Main->>+Module: process(data)
        Module->>Module: try: process
        
        alt Processing fails
            Module->>Module: catch Exception
            Module-->>-Main: Error
            Main-->>API: Error response
            API-->>Client: Error JSON
        end
    end
    
    Note over API: Successful path
    Main-->>-API: (features, results)
    API->>API: Format response
    API-->>-Client: Success JSON
```

## Sequence Flow Summary

| Sequence | Purpose | Key Components | Duration |
|----------|---------|----------------|----------|
| Request-Response | Handle client requests | API, Main, All Modules | ~2-5 seconds |
| Model Training | Train sentiment classifier | Training, Feature Extraction, CV | ~5-30 minutes |
| Feature Extraction | Identify product aspects | spaCy, FastText, Matcher | ~1-3 seconds |
| Classification | Predict sentiments | Model, Validator, Results | ~0.5-2 seconds |
| FastText Init | Load/train embeddings | FastText Library, Storage | ~1-10 minutes |
| Error Handling | Manage failures gracefully | All components | Immediate |
