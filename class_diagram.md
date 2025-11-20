# UML Class Diagram - Sentiment Analysis System

## Complete Class Diagram

```mermaid
classDiagram
    class FlaskServer {
        -Flask app
        +classify() dict
        -format_response(features, results) dict
    }
    
    class MainOrchestrator {
        -nlp: SpaCy
        -ft_model: FastTextModel
        -model: LogisticRegression
        +get_features_and_classification(filename) tuple
        -load_nlp_pipeline() SpaCy
        -initialize_models() void
    }
    
    class PreprocessModule {
        +preprocess(df, nlp) DataFrame
        +construct_spacy_obj(df, nlp) DataFrame
        +preprocess_text(txt, nlp) str
        -reduce_lengthening(text) str
    }
    
    class FeatureExtractionModule {
        +feature_extraction(df, ft_model, nlp) OrderedDict
        -extract_nouns(df) Series
        -extract_noun_phrases(df, nlp) Series
        -apply_association_rules(nouns, noun_phrases) OrderedDict
        -cluster_similar_features(features, ft_model) OrderedDict
        -calculate_cosine_similarity(vec1, vec2) float
    }
    
    class TrainingModule {
        +get_model(nlp, ft_model) Pipeline
        +preprocess(txt, nlp) str
        +postprocess(x, nlp) str
        +construct_spacy_obj(df, nlp) DataFrame
        -get_sigle_aspect_reviews(*dfs, features) DataFrame
        -giveRating(x) str
        -reduce_lengthening(text) str
        -train_model(X_train, y_train) Pipeline
        -cross_validate_model(model, X, y) dict
        -save_model(model, path) void
        -load_model(path) Pipeline
    }
    
    class ClassificationModule {
        +classify(df, features, model) tuple
        -construct_rev_lookup(features) dict
        -map_sentences_to_features(df, lookup) list
        -predict_sentiment(sentence, model) str
        -filter_invalid_sentences(sent) bool
    }
    
    class FastTextModel {
        +get_model() FastTextModel
        +get_word_vector(word) ndarray
        +train_unsupervised(data, model) FastTextModel
        +save_model(path) void
        -load_model(path) FastTextModel
    }
    
    class SentimentModel {
        -TfidfVectorizer tfidf
        -LogisticRegression lr
        +fit(X_train, y_train) void
        +predict(X_test) ndarray
        +cross_val_score(X, y, cv) dict
        -transform_text(text) ndarray
    }
    
    class SpaCyPipeline {
        -Language nlp
        -Sentencizer sentencizer
        +load(model_name) Language
        +pipe(texts) Iterator
        +disable_pipes(*pipes) ContextManager
        +add_pipe(component) void
        -tokenize(text) Doc
        -tag_pos(doc) Doc
        -parse(doc) Doc
        -extract_entities(doc) Doc
    }
    
    class DataFrameHandler {
        -DataFrame df
        +read_csv(path) DataFrame
        +dropna() void
        +apply(func) Series
        -value_counts() Series
    }
    
    class Matcher {
        -Vocab vocab
        -patterns: list
        +add(name, patterns) void
        +__call__(doc) list
        -match_patterns(doc) list
    }
    
    class Constants {
        +appos: dict
        +stopwords: set
    }
    
    class TfidfVectorizer {
        -lowercase: bool
        -min_df: float
        -ngram_range: tuple
        +fit_transform(X) ndarray
        +transform(X) ndarray
    }
    
    class LogisticRegression {
        -solver: str
        -max_iter: int
        +fit(X, y) void
        +predict(X) ndarray
        +predict_proba(X) ndarray
    }
    
    class Pipeline {
        -steps: list
        +fit(X, y) void
        +predict(X) ndarray
        +fit_predict(X, y) ndarray
    }

    %% Relationships
    FlaskServer --> MainOrchestrator: uses
    MainOrchestrator --> PreprocessModule: uses
    MainOrchestrator --> FeatureExtractionModule: uses
    MainOrchestrator --> TrainingModule: uses
    MainOrchestrator --> ClassificationModule: uses
    MainOrchestrator --> SpaCyPipeline: contains
    MainOrchestrator --> FastTextModel: contains
    MainOrchestrator --> SentimentModel: contains
    
    PreprocessModule --> SpaCyPipeline: uses
    PreprocessModule --> Constants: uses
    PreprocessModule --> DataFrameHandler: uses
    
    FeatureExtractionModule --> SpaCyPipeline: uses
    FeatureExtractionModule --> FastTextModel: uses
    FeatureExtractionModule --> Matcher: uses
    FeatureExtractionModule --> DataFrameHandler: uses
    
    TrainingModule --> SpaCyPipeline: uses
    TrainingModule --> FastTextModel: uses
    TrainingModule --> FeatureExtractionModule: uses
    TrainingModule --> SentimentModel: creates
    TrainingModule --> Constants: uses
    TrainingModule --> DataFrameHandler: uses
    
    ClassificationModule --> SpaCyPipeline: uses
    ClassificationModule --> SentimentModel: uses
    ClassificationModule --> FeatureExtractionModule: uses
    ClassificationModule --> DataFrameHandler: uses
    
    SentimentModel --> Pipeline: is
    Pipeline --> TfidfVectorizer: contains
    Pipeline --> LogisticRegression: contains
    
    SpaCyPipeline --> Matcher: creates
```

## Detailed Component Classes

### 1. API Layer Classes

```mermaid
classDiagram
    class FlaskServer {
        -Flask app
        -MainOrchestrator main
        +__init__()
        +classify() dict
        +run(host, port) void
        -handle_request() dict
        -format_features(features, result) dict
        -format_classification(result) list
        -build_response(features, classification, productID) dict
        -handle_error(error) dict
    }
    
    class RequestHandler {
        +extract_filename(request) str
        +validate_filename(filename) bool
        +get_default_filename() str
    }
    
    class ResponseFormatter {
        +format_features_with_counts(features, result) dict
        +format_classification_list(result) list
        +build_json_response(data) dict
    }
    
    FlaskServer --> RequestHandler: uses
    FlaskServer --> ResponseFormatter: uses
```

### 2. Preprocessing Classes

```mermaid
classDiagram
    class PreprocessModule {
        +preprocess(df, nlp) DataFrame
        +construct_spacy_obj(df, nlp) DataFrame
        +preprocess_text(txt, nlp) str
        -reduce_lengthening(text) str
        -normalize_apostrophes(tokens) list
        -clean_special_chars(text) str
        -validate_text(text) bool
    }
    
    class TextNormalizer {
        +to_lowercase(text) str
        +reduce_lengthening(text) str
        +normalize_apostrophes(text, appos) str
        +remove_special_chars(text) str
        +normalize_whitespace(text) str
    }
    
    class TokenValidator {
        +is_valid_length(tokens) bool
        +contains_alpha(tokens) bool
        +filter_invalid(tokens) list
    }
    
    class SpaCyConstructor {
        +create_spacy_objects(df, nlp) DataFrame
        +batch_process(texts, nlp) list
        -disable_unnecessary_pipes(nlp) ContextManager
    }
    
    PreprocessModule --> TextNormalizer: uses
    PreprocessModule --> TokenValidator: uses
    PreprocessModule --> SpaCyConstructor: uses
```

### 3. Feature Extraction Classes

```mermaid
classDiagram
    class FeatureExtractionModule {
        +feature_extraction(df, ft_model, nlp) OrderedDict
        -extract_nouns(df) Series
        -extract_noun_phrases(df, nlp) Series
        -filter_invalid_nouns(nouns) Series
        -select_top_features(nouns, percentage) list
        -apply_association_rules(top_features, noun_phrases) OrderedDict
        -cluster_similar_features(features, ft_model) OrderedDict
        -sort_by_frequency(features, noun_counts) OrderedDict
    }
    
    class NounExtractor {
        +extract_all_nouns(spacy_docs) Series
        +get_unique_nouns(nouns) Series
        +filter_by_length(nouns, min_len) Series
        +filter_numeric(nouns) Series
    }
    
    class NounPhraseExtractor {
        +create_matcher(nlp) Matcher
        +define_patterns() list
        +extract_phrases(docs, matcher) Series
        +get_unique_phrases(phrases) Series
    }
    
    class AssociationRuleMiner {
        +mine_associations(features, phrases) OrderedDict
        +calculate_confidence(phrase_count, noun_count) float
        +group_features(feature1, feature2, confidence) void
        -identify_lesser_noun(noun1, noun2, counts) str
    }
    
    class SimilarityClusterer {
        +cluster_features(features, ft_model, threshold) OrderedDict
        +calculate_similarity(word1, word2, ft_model) float
        +merge_similar(main_features, candidates, threshold) OrderedDict
        -get_word_embedding(word, ft_model) ndarray
    }
    
    class FeatureSorter {
        +sort_by_frequency(features, counts) OrderedDict
        +create_feature_count_pairs(features, counts) list
        +build_ordered_dict(sorted_features) OrderedDict
    }
    
    FeatureExtractionModule --> NounExtractor: uses
    FeatureExtractionModule --> NounPhraseExtractor: uses
    FeatureExtractionModule --> AssociationRuleMiner: uses
    FeatureExtractionModule --> SimilarityClusterer: uses
    FeatureExtractionModule --> FeatureSorter: uses
```

### 4. Training Classes

```mermaid
classDiagram
    class TrainingModule {
        +get_model(nlp, ft_model) Pipeline
        -load_existing_model() Pipeline
        -train_new_model(nlp, ft_model) Pipeline
        -preprocess_training_data(data, nlp) DataFrame
        -postprocess_reviews(reviews, nlp) Series
        -filter_single_aspect(data, features) DataFrame
        -prepare_labels(ratings) Series
        -create_pipeline() Pipeline
        -perform_cross_validation(pipeline, X, y) dict
        -save_trained_model(model) void
    }
    
    class ModelLoader {
        +check_model_exists(path) bool
        +load_model(path) Pipeline
        +save_model(model, path) void
    }
    
    class DataPreprocessor {
        +load_training_data(path) DataFrame
        +preprocess_text(text, nlp) str
        +remove_stopwords(text, nlp) str
        +filter_reviews(df, features) DataFrame
        +convert_ratings_to_labels(ratings) Series
    }
    
    class PipelineBuilder {
        +create_tfidf_lr_pipeline() Pipeline
        +create_tfidf_rf_pipeline() Pipeline
        +configure_tfidf(params) TfidfVectorizer
        +configure_lr(params) LogisticRegression
    }
    
    class ModelEvaluator {
        +cross_validate(model, X, y, cv) dict
        +print_scores(scores) void
        +calculate_metrics(y_true, y_pred) dict
    }
    
    TrainingModule --> ModelLoader: uses
    TrainingModule --> DataPreprocessor: uses
    TrainingModule --> PipelineBuilder: uses
    TrainingModule --> ModelEvaluator: uses
```

### 5. Classification Classes

```mermaid
classDiagram
    class ClassificationModule {
        +classify(df, features, model) tuple
        -construct_rev_lookup(features) dict
        -extract_valid_sentences(spacy_docs) list
        -map_sentence_to_category(sentence, lookup) str
        -predict_sentiment(sentence, model) str
        -build_results(features, sentences, sentiments) DataFrame
    }
    
    class FeatureLookupBuilder {
        +construct_reverse_lookup(features) dict
        +map_related_to_main(features) dict
    }
    
    class SentenceValidator {
        +is_valid_sentence(sentence) bool
        +has_sufficient_tokens(sentence, min_tokens) bool
        +contains_valid_pos(sentence, invalid_pos) bool
    }
    
    class CategoryMapper {
        +map_to_category(sentence, lookup) str
        +has_single_category(sentence, lookup) bool
        +extract_feature_tokens(sentence, lookup) list
    }
    
    class SentimentPredictor {
        +predict(sentence, model) str
        +predict_batch(sentences, model) list
    }
    
    class ResultBuilder {
        +build_dataframe(categories, sentences, sentiments) DataFrame
        +build_no_category_df(sentences) DataFrame
        +build_multi_category_df(sentences) DataFrame
    }
    
    ClassificationModule --> FeatureLookupBuilder: uses
    ClassificationModule --> SentenceValidator: uses
    ClassificationModule --> CategoryMapper: uses
    ClassificationModule --> SentimentPredictor: uses
    ClassificationModule --> ResultBuilder: uses
```

### 6. Model Classes

```mermaid
classDiagram
    class FastTextModel {
        -model: FastTextWrapper
        +get_model() FastTextModel
        +get_word_vector(word) ndarray
        +train_unsupervised(data, model_type) FastTextModel
        +save_model(path) void
        -load_model(path) FastTextModel
        -check_model_exists(path) bool
    }
    
    class SentimentModel {
        -Pipeline pipeline
        -TfidfVectorizer tfidf
        -LogisticRegression classifier
        +fit(X, y) void
        +predict(X) ndarray
        +predict_proba(X) ndarray
        +get_params() dict
        +set_params(**params) void
    }
    
    class TfidfVectorizer {
        -lowercase: bool
        -min_df: float
        -max_df: float
        -ngram_range: tuple
        -vocabulary: dict
        +fit(X) void
        +transform(X) ndarray
        +fit_transform(X) ndarray
        +get_feature_names() list
    }
    
    class LogisticRegression {
        -solver: str
        -max_iter: int
        -C: float
        -penalty: str
        -weights: ndarray
        -intercept: ndarray
        +fit(X, y) void
        +predict(X) ndarray
        +predict_proba(X) ndarray
        +score(X, y) float
    }
    
    SentimentModel --> TfidfVectorizer: contains
    SentimentModel --> LogisticRegression: contains
```

## Class Responsibilities Summary

| Class | Primary Responsibility | Key Methods |
|-------|----------------------|-------------|
| FlaskServer | HTTP API endpoint management | classify(), format_response() |
| MainOrchestrator | Pipeline coordination | get_features_and_classification() |
| PreprocessModule | Text cleaning & normalization | preprocess(), preprocess_text() |
| FeatureExtractionModule | Product feature identification | feature_extraction() |
| TrainingModule | Model training & persistence | get_model(), train_model() |
| ClassificationModule | Sentence-level sentiment prediction | classify(), predict_sentiment() |
| FastTextModel | Word embedding management | get_word_vector(), train_unsupervised() |
| SentimentModel | Sentiment classification | fit(), predict() |
| SpaCyPipeline | NLP processing | tokenize(), tag_pos(), parse() |

## Design Principles Applied

1. **Single Responsibility Principle**: Each class has one well-defined purpose
2. **Dependency Injection**: Models and pipelines injected into modules
3. **Factory Pattern**: Model creation via `get_model()` factory methods
4. **Strategy Pattern**: Different preprocessing strategies for train/inference
5. **Facade Pattern**: MainOrchestrator simplifies complex pipeline interaction
6. **Pipeline Pattern**: Sequential data transformation through modules
