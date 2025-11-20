# UML Activity Diagram - Sentiment Analysis System

## 1. Complete System Workflow Activity Diagram

```mermaid
graph TB
    Start([Start: Receive Classification Request])
    
    ExtractFilename[Extract Filename from Request]
    DefaultCheck{Filename<br/>Provided?}
    UseDefault[Use Default: vivo.csv]
    
    LoadCSV[Load CSV File]
    FileExists{File<br/>Exists?}
    FileError([Return File Not Found Error])
    
    DropNA1[Drop NaN Values]
    HasData1{Has<br/>Data?}
    NoDataError([Return No Data Error])
    
    PreprocessLoop[For Each Review]
    Lowercase[Convert to Lowercase]
    ReduceLength[Reduce Lengthening]
    Tokenize[Tokenize with spaCy]
    ValidTokens{Token Count<br/>>= 3?}
    MarkNaN[Mark as NaN]
    NormalizeApos[Normalize Apostrophes]
    CleanChars[Clean Special Characters]
    
    DropNA2[Drop NaN After Preprocessing]
    HasData2{Has<br/>Data?}
    
    CreateSpaCy[Create spaCy Objects]
    
    subgraph "Feature Extraction Process"
        ExtractNouns[Extract All Nouns]
        CountNouns[Count Noun Frequencies]
        ExtractPhrases[Extract Noun Phrases]
        FilterNouns[Filter Invalid Nouns]
        SelectTop[Select Top 5% Features]
        AssocRules[Apply Association Rules]
        ClusterSim[Cluster Similar Features]
        SortFeatures[Sort by Frequency]
    end
    
    subgraph "Classification Process"
        BuildLookup[Build Reverse Lookup]
        ClassifyLoop[For Each Review]
        SentLoop[For Each Sentence]
        ValidateSent{Valid<br/>Sentence?}
        MapCategory[Map to Category]
        SingleCat{Single<br/>Category?}
        PredictSent[Predict Sentiment]
        StoreSent[Store Result]
        SkipSent[Skip Sentence]
        BuildResults[Build Results DataFrame]
    end
    
    subgraph "Report Generation"
        CountPos[Count Positive Sentiments]
        CountNeg[Count Negative Sentiments]
        ListRelated[List Related Features]
        FormatJSON[Format JSON Response]
    end
    
    ReturnResponse([Return JSON Response])
    
    Start --> ExtractFilename
    ExtractFilename --> DefaultCheck
    DefaultCheck -->|No| UseDefault
    DefaultCheck -->|Yes| LoadCSV
    UseDefault --> LoadCSV
    
    LoadCSV --> FileExists
    FileExists -->|No| FileError
    FileExists -->|Yes| DropNA1
    
    DropNA1 --> HasData1
    HasData1 -->|No| NoDataError
    HasData1 -->|Yes| PreprocessLoop
    
    PreprocessLoop --> Lowercase
    Lowercase --> ReduceLength
    ReduceLength --> Tokenize
    Tokenize --> ValidTokens
    ValidTokens -->|No| MarkNaN
    ValidTokens -->|Yes| NormalizeApos
    NormalizeApos --> CleanChars
    CleanChars --> MoreReviews{More<br/>Reviews?}
    MarkNaN --> MoreReviews
    MoreReviews -->|Yes| PreprocessLoop
    MoreReviews -->|No| DropNA2
    
    DropNA2 --> HasData2
    HasData2 -->|No| NoDataError
    HasData2 -->|Yes| CreateSpaCy
    
    CreateSpaCy --> ExtractNouns
    ExtractNouns --> CountNouns
    CountNouns --> ExtractPhrases
    ExtractPhrases --> FilterNouns
    FilterNouns --> SelectTop
    SelectTop --> AssocRules
    AssocRules --> ClusterSim
    ClusterSim --> SortFeatures
    
    SortFeatures --> BuildLookup
    BuildLookup --> ClassifyLoop
    ClassifyLoop --> SentLoop
    SentLoop --> ValidateSent
    ValidateSent -->|No| SkipSent
    ValidateSent -->|Yes| MapCategory
    MapCategory --> SingleCat
    SingleCat -->|No| SkipSent
    SingleCat -->|Yes| PredictSent
    PredictSent --> StoreSent
    StoreSent --> MoreSents{More<br/>Sentences?}
    SkipSent --> MoreSents
    MoreSents -->|Yes| SentLoop
    MoreSents -->|No| MoreReviews2{More<br/>Reviews?}
    MoreReviews2 -->|Yes| ClassifyLoop
    MoreReviews2 -->|No| BuildResults
    
    BuildResults --> CountPos
    CountPos --> CountNeg
    CountNeg --> ListRelated
    ListRelated --> FormatJSON
    FormatJSON --> ReturnResponse
```

## 2. Model Training Activity Diagram

```mermaid
graph TB
    Start([Start: Model Loading Request])
    
    CheckModel{Model File<br/>Exists?}
    LoadModel[Load Model from Disk]
    ModelLoaded([Model Ready])
    
    subgraph "Training Process"
        LoadTrainData[Load training.csv]
        DropNaN1[Drop NaN Values]
        
        PreprocessTrain[Preprocess Each Review]
        ToLower[Convert to Lowercase]
        ReduceLen[Reduce Lengthening]
        TokenizeTrain[Tokenize]
        ValidLen{Length >= 3?}
        MarkInvalid[Mark as NaN]
        NormApos[Normalize Apostrophes]
        CleanTrain[Clean Text]
        
        DropNaN2[Drop NaN After Preprocessing]
        CreateSpaCyTrain[Create spaCy Objects]
        ExtractFeat[Extract Features]
        
        FilterSingleAspect[Filter Single-Aspect Reviews]
        CheckReview[Check Review Features]
        CountFeatures{Features<br/><= 3?}
        SameFeature{All Same<br/>Feature?}
        IncludeReview[Include in Training]
        ExcludeReview[Exclude from Training]
        
        Postprocess[Remove Stopwords]
        ConvertLabels[Convert Ratings to Labels]
        Rating45[Ratings 4-5 → Positive]
        Rating123[Ratings 1-3 → Negative]
        
        BuildPipeline[Build TF-IDF + LR Pipeline]
        ConfigTFIDF[Configure TF-IDF<br/>min_df=0.00006<br/>ngram_range=(1,3)]
        ConfigLR[Configure LR<br/>solver=lbfgs<br/>max_iter=175]
        
        CrossValidate[Perform 5-Fold CV]
        Fold1[Fold 1]
        Fold2[Fold 2]
        Fold3[Fold 3]
        Fold4[Fold 4]
        Fold5[Fold 5]
        CalcMetrics[Calculate Metrics<br/>Accuracy, Precision, Recall]
        PrintScores[Print Scores]
        
        TrainFinal[Train on Full Dataset]
        SaveModel[Save Model to Disk]
    end
    
    Start --> CheckModel
    CheckModel -->|Yes| LoadModel
    CheckModel -->|No| LoadTrainData
    LoadModel --> ModelLoaded
    
    LoadTrainData --> DropNaN1
    DropNaN1 --> PreprocessTrain
    
    PreprocessTrain --> ToLower
    ToLower --> ReduceLen
    ReduceLen --> TokenizeTrain
    TokenizeTrain --> ValidLen
    ValidLen -->|No| MarkInvalid
    ValidLen -->|Yes| NormApos
    NormApos --> CleanTrain
    CleanTrain --> MoreReviews{More<br/>Reviews?}
    MarkInvalid --> MoreReviews
    MoreReviews -->|Yes| PreprocessTrain
    MoreReviews -->|No| DropNaN2
    
    DropNaN2 --> CreateSpaCyTrain
    CreateSpaCyTrain --> ExtractFeat
    ExtractFeat --> FilterSingleAspect
    
    FilterSingleAspect --> CheckReview
    CheckReview --> CountFeatures
    CountFeatures -->|No| ExcludeReview
    CountFeatures -->|Yes| SameFeature
    SameFeature -->|No| ExcludeReview
    SameFeature -->|Yes| IncludeReview
    IncludeReview --> MoreToCheck{More<br/>Reviews?}
    ExcludeReview --> MoreToCheck
    MoreToCheck -->|Yes| CheckReview
    MoreToCheck -->|No| Postprocess
    
    Postprocess --> ConvertLabels
    ConvertLabels --> Rating45
    ConvertLabels --> Rating123
    Rating45 --> BuildPipeline
    Rating123 --> BuildPipeline
    
    BuildPipeline --> ConfigTFIDF
    BuildPipeline --> ConfigLR
    ConfigTFIDF --> CrossValidate
    ConfigLR --> CrossValidate
    
    CrossValidate --> Fold1
    CrossValidate --> Fold2
    CrossValidate --> Fold3
    CrossValidate --> Fold4
    CrossValidate --> Fold5
    
    Fold1 --> CalcMetrics
    Fold2 --> CalcMetrics
    Fold3 --> CalcMetrics
    Fold4 --> CalcMetrics
    Fold5 --> CalcMetrics
    
    CalcMetrics --> PrintScores
    PrintScores --> TrainFinal
    TrainFinal --> SaveModel
    SaveModel --> ModelLoaded
```

## 3. Feature Extraction Detailed Activity Diagram

```mermaid
graph TB
    Start([Start: Feature Extraction])
    
    subgraph "Noun Extraction"
        InitNounList[Initialize Noun List]
        IterReviews[For Each Review in spaCy Docs]
        IterTokens[For Each Token]
        CheckPOS{POS == NOUN?}
        AddNoun[Add to Noun List]
        SkipToken[Skip Token]
        CountNouns[Count Noun Frequencies]
    end
    
    subgraph "Phrase Extraction"
        CreateMatcher[Create spaCy Matcher]
        DefinePattern[Define Pattern: [NN, NN]]
        AddPattern[Add Pattern to Matcher]
        MatchReviews[For Each Review]
        FindMatches[Find Matches]
        ExtractText[Extract Phrase Text]
        CountPhrases[Count Phrase Frequencies]
    end
    
    subgraph "Filtering"
        FilterLoop[For Each Noun]
        CheckLength{Length<br/>>= 3?}
        CheckNumeric{Contains<br/>Numbers?}
        KeepNoun[Keep Noun]
        RemoveNoun[Remove Noun]
    end
    
    subgraph "Top Selection"
        CalcTop[Calculate Top 5%]
        SelectTop[Select Top Features]
        CreateBucket[Create OrderedDict]
    end
    
    subgraph "Association Mining"
        IterFeature1[For Each Feature1]
        IterFeature2[For Each Feature2]
        CombineFeatures[Combine: feature1 + feature2]
        PhraseExists{Phrase<br/>Exists?}
        FindLesser[Identify Lesser Noun]
        CalcConfidence[Calculate Confidence<br/>phrase_count / noun_count]
        ConfThreshold{Confidence<br/>> 0.4?}
        GroupFeatures[Add to Bucket]
        RemoveLesser[Remove from Top Set]
        SkipPair[Skip Pair]
    end
    
    subgraph "Similarity Clustering"
        SelectTop20[Select Top 20 Features]
        RemoveDupMain[Remove Duplicates vs Main]
        GetEmbed1[Get Word Embedding 1]
        GetEmbed2[Get Word Embedding 2]
        CalcSim[Calculate Cosine Similarity]
        SimThreshold{Similarity<br/>> 0.64?}
        RemoveFeature[Remove Feature]
        KeepFeature[Keep Feature]
        
        RemoveDupTop20[Remove Duplicates in Top 20]
        SimThreshold2{0.64 < Sim<br/>< 0.99?}
        RemoveLessFreq[Remove Less Frequent]
        
        AddTop20[Add Top 20 to Bucket]
        
        ClusterRemaining[Cluster Remaining Features]
        FindBestMatch[Find Best Matching Main Feature]
        SimThreshold3{Similarity<br/>> 0.62?}
        AddToMain[Add to Main Feature Bucket]
        SkipFeature[Skip Feature]
    end
    
    subgraph "Sorting"
        GetCounts[Get Feature Counts]
        CreatePairs[Create (feature, count) Pairs]
        SortDesc[Sort by Count Descending]
        BuildFinal[Build Final OrderedDict]
    end
    
    End([Return Feature Buckets])
    
    Start --> InitNounList
    InitNounList --> IterReviews
    IterReviews --> IterTokens
    IterTokens --> CheckPOS
    CheckPOS -->|Yes| AddNoun
    CheckPOS -->|No| SkipToken
    AddNoun --> MoreTokens{More<br/>Tokens?}
    SkipToken --> MoreTokens
    MoreTokens -->|Yes| IterTokens
    MoreTokens -->|No| MoreReviews{More<br/>Reviews?}
    MoreReviews -->|Yes| IterReviews
    MoreReviews -->|No| CountNouns
    
    CountNouns --> CreateMatcher
    CreateMatcher --> DefinePattern
    DefinePattern --> AddPattern
    AddPattern --> MatchReviews
    MatchReviews --> FindMatches
    FindMatches --> ExtractText
    ExtractText --> MoreMatches{More<br/>Reviews?}
    MoreMatches -->|Yes| MatchReviews
    MoreMatches -->|No| CountPhrases
    
    CountPhrases --> FilterLoop
    FilterLoop --> CheckLength
    CheckLength -->|No| RemoveNoun
    CheckLength -->|Yes| CheckNumeric
    CheckNumeric -->|Yes| RemoveNoun
    CheckNumeric -->|No| KeepNoun
    KeepNoun --> MoreNouns{More<br/>Nouns?}
    RemoveNoun --> MoreNouns
    MoreNouns -->|Yes| FilterLoop
    MoreNouns -->|No| CalcTop
    
    CalcTop --> SelectTop
    SelectTop --> CreateBucket
    CreateBucket --> IterFeature1
    
    IterFeature1 --> IterFeature2
    IterFeature2 --> CombineFeatures
    CombineFeatures --> PhraseExists
    PhraseExists -->|No| SkipPair
    PhraseExists -->|Yes| FindLesser
    FindLesser --> CalcConfidence
    CalcConfidence --> ConfThreshold
    ConfThreshold -->|No| SkipPair
    ConfThreshold -->|Yes| GroupFeatures
    GroupFeatures --> RemoveLesser
    RemoveLesser --> MoreF2{More<br/>Feature2?}
    SkipPair --> MoreF2
    MoreF2 -->|Yes| IterFeature2
    MoreF2 -->|No| MoreF1{More<br/>Feature1?}
    MoreF1 -->|Yes| IterFeature1
    MoreF1 -->|No| SelectTop20
    
    SelectTop20 --> RemoveDupMain
    RemoveDupMain --> GetEmbed1
    GetEmbed1 --> GetEmbed2
    GetEmbed2 --> CalcSim
    CalcSim --> SimThreshold
    SimThreshold -->|Yes| RemoveFeature
    SimThreshold -->|No| KeepFeature
    RemoveFeature --> MoreCompMain{More to<br/>Compare?}
    KeepFeature --> MoreCompMain
    MoreCompMain -->|Yes| RemoveDupMain
    MoreCompMain -->|No| RemoveDupTop20
    
    RemoveDupTop20 --> SimThreshold2
    SimThreshold2 -->|Yes| RemoveLessFreq
    SimThreshold2 -->|No| MoreCompTop{More to<br/>Compare?}
    RemoveLessFreq --> MoreCompTop
    MoreCompTop -->|Yes| RemoveDupTop20
    MoreCompTop -->|No| AddTop20
    
    AddTop20 --> ClusterRemaining
    ClusterRemaining --> FindBestMatch
    FindBestMatch --> SimThreshold3
    SimThreshold3 -->|Yes| AddToMain
    SimThreshold3 -->|No| SkipFeature
    AddToMain --> MoreRemaining{More<br/>Remaining?}
    SkipFeature --> MoreRemaining
    MoreRemaining -->|Yes| ClusterRemaining
    MoreRemaining -->|No| GetCounts
    
    GetCounts --> CreatePairs
    CreatePairs --> SortDesc
    SortDesc --> BuildFinal
    BuildFinal --> End
```

## 4. Classification Process Activity Diagram

```mermaid
graph TB
    Start([Start: Classification])
    
    BuildLookup[Build Reverse Lookup Table]
    AddMain[Add Main Features to Lookup]
    AddRelated[Add Related Features to Lookup]
    
    InitLists[Initialize Result Lists]
    InitInvalidPos[Set Invalid POS: PRON, AUX, DET]
    
    IterReviews[For Each Review spaCy Object]
    IterSents[For Each Sentence]
    
    subgraph "Sentence Validation"
        CountValid[Count Valid Tokens]
        IterTokensSent[For Each Token in Sentence]
        IsAlpha{Is Alpha?}
        ValidPOS{POS Not in<br/>Invalid Set?}
        IncrementCount[Increment Valid Count]
        CheckCount{Count > 1?}
        BreakLoop[Break Loop]
        MinTokens{Valid Tokens<br/>>= 2?}
        SkipSent[Skip Sentence]
    end
    
    subgraph "Category Mapping"
        InitCategory[cat = None, flag = True]
        IterTokensCat[For Each Token]
        InLookup{Token in<br/>Lookup?}
        CatNone{cat is<br/>None?}
        AssignCat[cat = lookup[token]]
        SameCat{Same<br/>Category?}
        MultiCat[flag = False, Add to Multi-Cat List]
        BreakCat[Break]
        CatNull{cat is<br/>None?}
        NoCat[flag = False, Add to No-Cat List]
    end
    
    subgraph "Sentiment Prediction"
        FlagTrue{flag is<br/>True?}
        Transform[Transform with TF-IDF]
        Predict[Predict with LR Model]
        AppendCat[Append to Categories List]
        AppendSent[Append to Sentences List]
        AppendSentiment[Append to Sentiments List]
    end
    
    BuildDF[Build Results DataFrame]
    BuildMulti[Build Multi-Category DF]
    BuildNoCat[Build No-Category DF]
    
    End([Return DataFrames])
    
    Start --> BuildLookup
    BuildLookup --> AddMain
    AddMain --> AddRelated
    AddRelated --> InitLists
    InitLists --> InitInvalidPos
    InitInvalidPos --> IterReviews
    
    IterReviews --> IterSents
    IterSents --> CountValid
    CountValid --> IterTokensSent
    IterTokensSent --> IsAlpha
    IsAlpha -->|No| MoreTokensValid{More<br/>Tokens?}
    IsAlpha -->|Yes| ValidPOS
    ValidPOS -->|No| MoreTokensValid
    ValidPOS -->|Yes| IncrementCount
    IncrementCount --> CheckCount
    CheckCount -->|Yes| BreakLoop
    CheckCount -->|No| MoreTokensValid
    BreakLoop --> MinTokens
    MoreTokensValid -->|Yes| IterTokensSent
    MoreTokensValid -->|No| MinTokens
    
    MinTokens -->|No| SkipSent
    MinTokens -->|Yes| InitCategory
    
    InitCategory --> IterTokensCat
    IterTokensCat --> InLookup
    InLookup -->|No| MoreTokensCat{More<br/>Tokens?}
    InLookup -->|Yes| CatNone
    CatNone -->|Yes| AssignCat
    CatNone -->|No| SameCat
    AssignCat --> MoreTokensCat
    SameCat -->|Yes| MoreTokensCat
    SameCat -->|No| MultiCat
    MultiCat --> BreakCat
    BreakCat --> MoreSentsCheck{More<br/>Sentences?}
    MoreTokensCat -->|Yes| IterTokensCat
    MoreTokensCat -->|No| CatNull
    
    CatNull -->|Yes| NoCat
    CatNull -->|No| FlagTrue
    NoCat --> MoreSentsCheck
    
    FlagTrue -->|Yes| Transform
    FlagTrue -->|No| SkipSent
    Transform --> Predict
    Predict --> AppendCat
    AppendCat --> AppendSent
    AppendSent --> AppendSentiment
    AppendSentiment --> MoreSentsCheck
    
    SkipSent --> MoreSentsCheck
    MoreSentsCheck -->|Yes| IterSents
    MoreSentsCheck -->|No| MoreReviewsCheck{More<br/>Reviews?}
    MoreReviewsCheck -->|Yes| IterReviews
    MoreReviewsCheck -->|No| BuildDF
    
    BuildDF --> BuildMulti
    BuildMulti --> BuildNoCat
    BuildNoCat --> End
```

## 5. FastText Model Loading Activity Diagram

```mermaid
graph TB
    Start([Start: Get FastText Model])
    
    CheckFile{Model File<br/>Exists?}
    
    LoadExisting[Load from models/fasttext_model_cbow.bin]
    PrintExists[Print: Model Already Exists]
    ModelReady([Model Ready])
    
    subgraph "Training New Model"
        PrintTraining[Print: Training FastText Model]
        LoadText[Load csv_files/fasttext_data.txt]
        InitCBOW[Initialize CBOW Architecture]
        BuildVocab[Build Vocabulary]
        CreateEmbeddings[Create Word Embeddings]
        TrainModel[Train Unsupervised Model]
        OptimizeEmbeds[Optimize Embeddings]
        SaveModel[Save to models/fasttext_model_cbow.bin]
    end
    
    Start --> CheckFile
    CheckFile -->|Yes| LoadExisting
    CheckFile -->|No| PrintTraining
    
    LoadExisting --> PrintExists
    PrintExists --> ModelReady
    
    PrintTraining --> LoadText
    LoadText --> InitCBOW
    InitCBOW --> BuildVocab
    BuildVocab --> CreateEmbeddings
    CreateEmbeddings --> TrainModel
    TrainModel --> OptimizeEmbeds
    OptimizeEmbeds --> SaveModel
    SaveModel --> ModelReady
```

## 6. Error Handling Activity Diagram

```mermaid
graph TB
    Start([Activity Starts])
    
    TryBlock[Execute Main Logic]
    Success{Operation<br/>Successful?}
    
    subgraph "Error Types"
        FileNotFound[FileNotFoundError]
        KeyError[KeyError]
        ValueError[ValueError]
        BaseException[BaseException]
    end
    
    subgraph "Error Handling"
        LogError[Log Error Message]
        UseDefault[Use Default Value]
        ReturnError[Return Error Response]
        Continue[Continue Processing]
        Cleanup[Cleanup Resources]
    end
    
    End([Activity Ends])
    
    Start --> TryBlock
    TryBlock --> Success
    
    Success -->|No| ErrorType{Error<br/>Type?}
    Success -->|Yes| End
    
    ErrorType -->|File Error| FileNotFound
    ErrorType -->|Key Error| KeyError
    ErrorType -->|Value Error| ValueError
    ErrorType -->|Other| BaseException
    
    FileNotFound --> LogError
    KeyError --> UseDefault
    ValueError --> LogError
    BaseException --> LogError
    
    LogError --> ReturnError
    UseDefault --> Continue
    ReturnError --> Cleanup
    Continue --> End
    Cleanup --> End
```

## 7. Concurrent Activities - Batch Processing

```mermaid
graph TB
    Start([Start: Batch Classification])
    
    LoadBatch[Load Batch of CSV Files]
    
    subgraph "Parallel Processing"
        Process1[Process File 1]
        Process2[Process File 2]
        Process3[Process File 3]
        ProcessN[Process File N]
    end
    
    Sync[Synchronization Point]
    AggregateResults[Aggregate All Results]
    GenerateReport[Generate Batch Report]
    
    End([Return Batch Results])
    
    Start --> LoadBatch
    LoadBatch --> Process1
    LoadBatch --> Process2
    LoadBatch --> Process3
    LoadBatch --> ProcessN
    
    Process1 --> Sync
    Process2 --> Sync
    Process3 --> Sync
    ProcessN --> Sync
    
    Sync --> AggregateResults
    AggregateResults --> GenerateReport
    GenerateReport --> End
```

## Activity Diagram Summary

| Diagram | Purpose | Key Decision Points |
|---------|---------|---------------------|
| Complete Workflow | End-to-end classification process | File exists, Valid data, Valid tokens, Single category |
| Model Training | Model creation and evaluation | Model exists, Valid length, Single aspect, Confidence threshold |
| Feature Extraction | Product feature identification | Valid noun, Phrase exists, Confidence > 0.4, Similarity thresholds |
| Classification | Sentiment prediction per sentence | Valid sentence, In lookup, Single category, Flag true |
| FastText Loading | Model initialization | Model file exists |
| Error Handling | Exception management | Error type identification |
| Batch Processing | Parallel file processing | Synchronization point |

## Swimlane Activity Diagram - Cross-Functional View

```mermaid
graph TB
    subgraph "Client"
        C1[Send Request]
        C2[Receive Response]
    end
    
    subgraph "API Layer"
        A1[Receive Request]
        A2[Extract Parameters]
        A3[Format Response]
        A4[Send Response]
    end
    
    subgraph "Processing Layer"
        P1[Load Data]
        P2[Preprocess]
        P3[Extract Features]
        P4[Classify]
    end
    
    subgraph "Model Layer"
        M1[Load Models]
        M2[Transform Text]
        M3[Predict]
    end
    
    subgraph "Data Layer"
        D1[Read CSV]
        D2[Load Models]
    end
    
    C1 --> A1
    A1 --> A2
    A2 --> P1
    P1 --> D1
    D1 --> P2
    P2 --> P3
    P3 --> P4
    P4 --> M1
    M1 --> D2
    D2 --> M2
    M2 --> M3
    M3 --> A3
    A3 --> A4
    A4 --> C2
```
