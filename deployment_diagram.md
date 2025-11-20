# UML Deployment Diagram - Sentiment Analysis System

## Physical Deployment Architecture

```mermaid
graph TB
    subgraph "Client Machine"
        Browser[Web Browser/REST Client]
        HTTPClient[HTTP Client Library]
    end
    
    subgraph "Server Machine"
        subgraph "Operating System - Windows/Linux"
            subgraph "Conda Environment: sentiment_analysis"
                subgraph "Python Runtime 3.x"
                    FlaskProcess[Flask Server Process]
                    
                    subgraph "Application Code"
                        ServerPy[server.py]
                        MainPy[main.py]
                        PreprocessPy[preprocess.py]
                        FeatureExtPy[feature_extraction.py]
                        TrainPy[train.py]
                        ClassifyPy[classifiation.py]
                        FTPy[ft.py]
                        ConstantsPy[constants.py]
                    end
                    
                    subgraph "Python Libraries"
                        Flask[Flask Framework]
                        SpaCy[spaCy Library]
                        SpaCyModel[en_core_web_sm]
                        SKLearn[scikit-learn]
                        FastTextLib[FastText Library]
                        Pandas[Pandas]
                        NumPy[NumPy]
                        Joblib[Joblib]
                        SpellChecker[pyspellchecker]
                    end
                end
                
                subgraph "File System Storage"
                    CSVFiles[csv_files Directory]
                    ModelsDir[models Directory]
                    
                    subgraph "CSV Data Files"
                        TrainingCSV[training.csv]
                        InputCSV[vivo.csv / Input Files]
                        FastTextData[fasttext_data.txt]
                    end
                    
                    subgraph "Model Files"
                        FastTextModel[fasttext_model_cbow.bin]
                        LRModel[model.joblib]
                    end
                end
            end
        end
        
        subgraph "System Resources"
            CPU[CPU Cores]
            RAM[Memory - RAM]
            Disk[Disk Storage]
        end
    end
    
    Browser -->|HTTP POST :5000| FlaskProcess
    HTTPClient -->|REST API| FlaskProcess
    
    FlaskProcess --> ServerPy
    ServerPy --> MainPy
    MainPy --> PreprocessPy
    MainPy --> FeatureExtPy
    MainPy --> TrainPy
    MainPy --> ClassifyPy
    
    PreprocessPy --> SpaCy
    FeatureExtPy --> SpaCy
    TrainPy --> SpaCy
    ClassifyPy --> SpaCy
    
    SpaCy --> SpaCyModel
    
    FeatureExtPy --> FastTextLib
    TrainPy --> FastTextLib
    FTPy --> FastTextLib
    
    TrainPy --> SKLearn
    ClassifyPy --> SKLearn
    
    PreprocessPy --> Pandas
    FeatureExtPy --> Pandas
    TrainPy --> Pandas
    
    TrainPy --> Joblib
    
    MainPy --> CSVFiles
    CSVFiles --> TrainingCSV
    CSVFiles --> InputCSV
    CSVFiles --> FastTextData
    
    FTPy --> ModelsDir
    TrainPy --> ModelsDir
    ModelsDir --> FastTextModel
    ModelsDir --> LRModel
    
    FlaskProcess -.->|Uses| CPU
    FlaskProcess -.->|Uses| RAM
    CSVFiles -.->|Stored on| Disk
    ModelsDir -.->|Stored on| Disk
```

## Detailed Component Deployment

### 1. Client-Server Deployment

```mermaid
graph TB
    subgraph "Client Tier"
        WebApp[Web Application]
        MobileApp[Mobile Application]
        DesktopApp[Desktop Application]
        ScriptClient[Python Script Client]
    end
    
    subgraph "Network Layer"
        HTTP[HTTP Protocol]
        Port[Port: 5000]
        JSON[JSON Format]
    end
    
    subgraph "Server Tier"
        LoadBalancer[Load Balancer - Optional]
        FlaskServer1[Flask Server Instance 1]
        FlaskServer2[Flask Server Instance 2]
        FlaskServerN[Flask Server Instance N]
    end
    
    WebApp -->|REST API| HTTP
    MobileApp -->|REST API| HTTP
    DesktopApp -->|REST API| HTTP
    ScriptClient -->|REST API| HTTP
    
    HTTP --> Port
    Port --> JSON
    JSON --> LoadBalancer
    
    LoadBalancer --> FlaskServer1
    LoadBalancer --> FlaskServer2
    LoadBalancer --> FlaskServerN
```

**Deployment Configuration:**
- **Client**: Any HTTP-capable device/application
- **Protocol**: HTTP/HTTPS
- **Port**: 5000 (default Flask)
- **Format**: JSON request/response
- **Scalability**: Multiple server instances behind load balancer (optional)

---

### 2. Runtime Environment Deployment

```mermaid
graph TB
    subgraph "Host Operating System"
        OS[Windows 10/11 or Linux]
        
        subgraph "Conda Distribution"
            CondaBase[Conda Base Environment]
            
            subgraph "Virtual Environment: sentiment_analysis"
                PythonInterpreter[Python 3.x Interpreter]
                
                subgraph "Package Dependencies"
                    Flask_v[Flask]
                    SpaCy_v[spaCy 3.x]
                    SKLearn_v[scikit-learn]
                    FastText_v[fasttext]
                    Pandas_v[pandas]
                    NumPy_v[numpy]
                    Other_v[Other packages]
                end
                
                subgraph "Downloaded Models"
                    SpaCyEn[en_core_web_sm]
                end
            end
        end
        
        subgraph "Environment Variables"
            FlaskApp[FLASK_APP=server.py]
            FlaskEnv[FLASK_ENV=development/production]
            PythonPath[PYTHONPATH]
        end
    end
    
    OS --> CondaBase
    CondaBase --> PythonInterpreter
    PythonInterpreter --> Flask_v
    PythonInterpreter --> SpaCy_v
    PythonInterpreter --> SKLearn_v
    PythonInterpreter --> FastText_v
    PythonInterpreter --> Pandas_v
    PythonInterpreter --> NumPy_v
    PythonInterpreter --> Other_v
    
    SpaCy_v --> SpaCyEn
    
    PythonInterpreter -.->|Reads| FlaskApp
    PythonInterpreter -.->|Reads| FlaskEnv
    PythonInterpreter -.->|Reads| PythonPath
```

**Environment Setup:**
```bash
# Create environment
conda env create -n sentiment_analysis -f ./environment.yml

# Activate environment
conda activate sentiment_analysis

# Download spaCy model
python -m spacy download en_core_web_sm

# Set Flask app
export FLASK_APP=server.py  # Linux/Mac
set FLASK_APP=server.py     # Windows

# Run server
flask run
```

---

### 3. File System Deployment

```mermaid
graph TB
    subgraph "Project Root Directory"
        Root[sentiment_analysis_ml_part-master/]
        
        subgraph "Source Code"
            ServerFile[server.py]
            MainFile[main.py]
            PreprocessFile[preprocess.py]
            FeatureFile[feature_extraction.py]
            TrainFile[train.py]
            ClassifyFile[classifiation.py]
            FTFile[ft.py]
            ConstFile[constants.py]
        end
        
        subgraph "Configuration Files"
            EnvYML[environment.yml]
            Env2YML[environment2.yml]
            RequirementsTXT[requirements.txt]
            ReadmeMD[README.md]
        end
        
        subgraph "Data Directory"
            CSVDir[csv_files/]
            TrainData[training.csv]
            InputData[*.csv - Input files]
            FTData[fasttext_data.txt]
        end
        
        subgraph "Models Directory"
            ModelsDir[models/]
            FTModel[fasttext_model_cbow.bin]
            LRModelFile[model.joblib]
        end
        
        subgraph "Architecture Documentation"
            ArchDir[architecture_uml/]
            SysArch[system_architecture.md]
            ClassDiag[class_diagram.md]
            SeqDiag[sequence_diagram.md]
            CompDiag[component_diagram.md]
            DeployDiag[deployment_diagram.md]
        end
    end
    
    Root --> ServerFile
    Root --> MainFile
    Root --> PreprocessFile
    Root --> FeatureFile
    Root --> TrainFile
    Root --> ClassifyFile
    Root --> FTFile
    Root --> ConstFile
    
    Root --> EnvYML
    Root --> Env2YML
    Root --> RequirementsTXT
    Root --> ReadmeMD
    
    Root --> CSVDir
    CSVDir --> TrainData
    CSVDir --> InputData
    CSVDir --> FTData
    
    Root --> ModelsDir
    ModelsDir --> FTModel
    ModelsDir --> LRModelFile
    
    Root --> ArchDir
    ArchDir --> SysArch
    ArchDir --> ClassDiag
    ArchDir --> SeqDiag
    ArchDir --> CompDiag
    ArchDir --> DeployDiag
```

**Directory Structure:**
```
sentiment_analysis_ml_part-master/
├── server.py                      # Flask API server
├── main.py                        # Main orchestrator
├── preprocess.py                  # Preprocessing module
├── feature_extraction.py          # Feature extraction module
├── train.py                       # Training module
├── classifiation.py               # Classification module
├── ft.py                          # FastText handler
├── constants.py                   # Constants and mappings
├── environment.yml                # Conda environment config
├── environment2.yml               # Alternative environment config
├── requirements.txt               # Pip requirements
├── README.md                      # Project documentation
├── csv_files/                     # Data directory
│   ├── training.csv              # Training dataset
│   ├── vivo.csv                  # Example input
│   └── fasttext_data.txt         # FastText training data
├── models/                        # Trained models directory
│   ├── fasttext_model_cbow.bin   # FastText embeddings
│   └── model.joblib              # Sentiment classifier
└── architecture_uml/              # Architecture documentation
    ├── system_architecture.md    # System architecture
    ├── class_diagram.md          # Class diagrams
    ├── sequence_diagram.md       # Sequence diagrams
    ├── component_diagram.md      # Component diagrams
    └── deployment_diagram.md     # Deployment diagrams
```

---

### 4. Process and Memory Deployment

```mermaid
graph TB
    subgraph "Operating System Process Space"
        subgraph "Flask Server Process - PID: XXXX"
            MainThread[Main Thread]
            
            subgraph "Memory Allocation"
                CodeSegment[Code Segment]
                DataSegment[Data Segment]
                HeapMemory[Heap Memory]
                StackMemory[Stack Memory]
            end
            
            subgraph "Heap Allocations"
                SpaCyModels[spaCy Models - ~500MB]
                FastTextEmbeds[FastText Embeddings - ~100-500MB]
                DataFrames[Pandas DataFrames - Variable]
                LRModelMem[LR Model - ~10-50MB]
                TempData[Temporary Processing Data]
            end
            
            subgraph "Thread Pool - Optional"
                WorkerThread1[Worker Thread 1]
                WorkerThread2[Worker Thread 2]
                WorkerThreadN[Worker Thread N]
            end
        end
        
        subgraph "System Resources"
            CPUScheduler[CPU Scheduler]
            MemoryManager[Memory Manager]
            IOSubsystem[I/O Subsystem]
        end
    end
    
    MainThread --> CodeSegment
    MainThread --> DataSegment
    MainThread --> HeapMemory
    MainThread --> StackMemory
    
    HeapMemory --> SpaCyModels
    HeapMemory --> FastTextEmbeds
    HeapMemory --> DataFrames
    HeapMemory --> LRModelMem
    HeapMemory --> TempData
    
    MainThread -.-> WorkerThread1
    MainThread -.-> WorkerThread2
    MainThread -.-> WorkerThreadN
    
    MainThread -.->|Uses| CPUScheduler
    HeapMemory -.->|Managed by| MemoryManager
    MainThread -.->|Requests| IOSubsystem
```

**Resource Requirements:**
- **CPU**: Multi-core recommended (2-4 cores)
- **RAM**: Minimum 2GB, Recommended 4-8GB
- **Disk**: 1-5GB for models and data
- **Network**: Port 5000 open for HTTP

**Memory Breakdown:**
- spaCy model: ~500MB
- FastText model: ~100-500MB (depends on corpus)
- Logistic Regression: ~10-50MB
- Runtime data: ~100-500MB
- **Total Estimate**: 1-2GB RAM usage

---

### 5. Network Deployment Topology

```mermaid
graph TB
    subgraph "Internet/Intranet"
        Users[Client Users]
    end
    
    subgraph "Network Infrastructure"
        Firewall[Firewall]
        Router[Router/Gateway]
        
        subgraph "DMZ - Optional"
            ReverseProxy[Reverse Proxy - nginx/Apache]
            LoadBalancer[Load Balancer]
        end
    end
    
    subgraph "Application Tier Network"
        AppServer1[App Server 1: 192.168.1.10:5000]
        AppServer2[App Server 2: 192.168.1.11:5000]
        AppServerN[App Server N: 192.168.1.1N:5000]
    end
    
    subgraph "Data Tier Network"
        FileServer[File Server - Shared Storage]
        BackupServer[Backup Server]
    end
    
    Users -->|HTTPS:443| Firewall
    Firewall --> Router
    Router --> ReverseProxy
    ReverseProxy --> LoadBalancer
    
    LoadBalancer -->|HTTP:5000| AppServer1
    LoadBalancer -->|HTTP:5000| AppServer2
    LoadBalancer -->|HTTP:5000| AppServerN
    
    AppServer1 -.->|NFS/SMB| FileServer
    AppServer2 -.->|NFS/SMB| FileServer
    AppServerN -.->|NFS/SMB| FileServer
    
    FileServer -.->|Backup| BackupServer
```

**Network Configuration:**
- **External Access**: HTTPS (443) → Reverse Proxy
- **Internal Access**: HTTP (5000) → Flask Servers
- **File Sharing**: NFS/SMB for shared models/data (optional)
- **Security**: Firewall rules, SSL/TLS encryption

---

### 6. Scalability Deployment Options

#### Option A: Single Server Deployment (Current)

```mermaid
graph LR
    Client[Clients] -->|HTTP| Server[Single Flask Server]
    Server --> Storage[Local File System]
```

**Characteristics:**
- Simple setup
- Low maintenance
- Limited scalability
- Single point of failure

#### Option B: Horizontal Scaling with Load Balancer

```mermaid
graph TB
    Clients[Multiple Clients]
    LB[Load Balancer]
    S1[Flask Server 1]
    S2[Flask Server 2]
    S3[Flask Server 3]
    SharedFS[Shared File System - NFS]
    
    Clients --> LB
    LB --> S1
    LB --> S2
    LB --> S3
    
    S1 --> SharedFS
    S2 --> SharedFS
    S3 --> SharedFS
```

**Characteristics:**
- High availability
- Load distribution
- Horizontal scaling
- Shared model storage required

#### Option C: Containerized Deployment

```mermaid
graph TB
    subgraph "Container Orchestration - Docker/Kubernetes"
        subgraph "Container 1"
            App1[Flask App]
            Models1[Models Volume]
        end
        
        subgraph "Container 2"
            App2[Flask App]
            Models2[Models Volume]
        end
        
        subgraph "Container N"
            AppN[Flask App]
            ModelsN[Models Volume]
        end
        
        SharedVolume[Shared Persistent Volume]
    end
    
    App1 --> Models1
    App2 --> Models2
    AppN --> ModelsN
    
    Models1 -.-> SharedVolume
    Models2 -.-> SharedVolume
    ModelsN -.-> SharedVolume
```

**Characteristics:**
- Easy deployment
- Environment consistency
- Auto-scaling capabilities
- Cloud-native

---

### 7. Development vs Production Deployment

#### Development Deployment

```mermaid
graph TB
    subgraph "Developer Workstation"
        IDE[IDE - VS Code/PyCharm]
        LocalFlask[Flask Development Server]
        LocalModels[Local Models]
        LocalData[Local CSV Files]
        DebugTools[Debug Tools]
    end
    
    IDE --> LocalFlask
    LocalFlask --> LocalModels
    LocalFlask --> LocalData
    IDE --> DebugTools
```

**Configuration:**
- `FLASK_ENV=development`
- Debug mode enabled
- Hot reload enabled
- Verbose logging
- Local file storage

#### Production Deployment

```mermaid
graph TB
    subgraph "Production Environment"
        WSGI[WSGI Server - Gunicorn/uWSGI]
        WebServer[Web Server - nginx]
        FlaskApp[Flask Application]
        ProdModels[Production Models]
        ProdData[Production Data Storage]
        Monitoring[Monitoring - Prometheus/Grafana]
        Logging[Centralized Logging]
    end
    
    WebServer --> WSGI
    WSGI --> FlaskApp
    FlaskApp --> ProdModels
    FlaskApp --> ProdData
    FlaskApp -.-> Monitoring
    FlaskApp -.-> Logging
```

**Configuration:**
- `FLASK_ENV=production`
- Debug mode disabled
- WSGI server (Gunicorn with 4-8 workers)
- Reverse proxy (nginx)
- SSL/TLS enabled
- Centralized logging
- Monitoring and alerting

---

## Hardware Deployment Specifications

### Minimum Requirements

| Component | Specification |
|-----------|--------------|
| CPU | 2 cores, 2.0 GHz |
| RAM | 2 GB |
| Storage | 5 GB available space |
| Network | 1 Mbps bandwidth |
| OS | Windows 10, Ubuntu 18.04+, macOS 10.14+ |

### Recommended Requirements

| Component | Specification |
|-----------|--------------|
| CPU | 4-8 cores, 2.5+ GHz |
| RAM | 8 GB |
| Storage | 20 GB SSD |
| Network | 10+ Mbps bandwidth |
| OS | Ubuntu 20.04 LTS, Windows Server 2019+ |

### Production-Grade Requirements

| Component | Specification |
|-----------|--------------|
| CPU | 8-16 cores, 3.0+ GHz |
| RAM | 16-32 GB |
| Storage | 100 GB SSD with backup |
| Network | 100+ Mbps bandwidth, redundant |
| OS | Ubuntu 22.04 LTS (containerized) |

---

## Deployment Checklist

### Pre-Deployment
- [ ] Install Conda/Miniconda
- [ ] Create virtual environment from environment.yml
- [ ] Download spaCy en_core_web_sm model
- [ ] Verify Python version (3.7+)
- [ ] Check disk space availability

### Deployment
- [ ] Clone/copy source code
- [ ] Set FLASK_APP environment variable
- [ ] Prepare CSV data files in csv_files/
- [ ] Create models/ directory
- [ ] Configure firewall rules
- [ ] Set appropriate file permissions

### Post-Deployment
- [ ] Test model training (if models not present)
- [ ] Verify API endpoint accessibility
- [ ] Run sample classification requests
- [ ] Monitor resource usage
- [ ] Set up logging
- [ ] Configure backup strategy

### Production-Specific
- [ ] Configure WSGI server (Gunicorn)
- [ ] Set up reverse proxy (nginx)
- [ ] Enable SSL/TLS certificates
- [ ] Configure load balancer
- [ ] Set up monitoring (Prometheus, Grafana)
- [ ] Configure centralized logging (ELK stack)
- [ ] Implement health checks
- [ ] Set up auto-scaling policies
- [ ] Configure backup and disaster recovery

---

## Deployment Commands Reference

### Local Development
```bash
# Setup environment
conda env create -n sentiment_analysis -f ./environment.yml
conda activate sentiment_analysis
python -m spacy download en_core_web_sm

# Run development server
export FLASK_APP=server.py
flask run
```

### Production with Gunicorn
```bash
# Install Gunicorn
pip install gunicorn

# Run with 4 workers
gunicorn -w 4 -b 0.0.0.0:5000 server:app
```

### Docker Deployment
```dockerfile
FROM python:3.9-slim

WORKDIR /app
COPY . /app

RUN pip install -r requirements.txt
RUN python -m spacy download en_core_web_sm

EXPOSE 5000

CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "server:app"]
```

```bash
# Build and run
docker build -t sentiment-analysis .
docker run -p 5000:5000 -v $(pwd)/models:/app/models sentiment-analysis
```

### Kubernetes Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sentiment-analysis
spec:
  replicas: 3
  selector:
    matchLabels:
      app: sentiment-analysis
  template:
    metadata:
      labels:
        app: sentiment-analysis
    spec:
      containers:
      - name: sentiment-analysis
        image: sentiment-analysis:latest
        ports:
        - containerPort: 5000
        volumeMounts:
        - name: models-volume
          mountPath: /app/models
      volumes:
      - name: models-volume
        persistentVolumeClaim:
          claimName: models-pvc
```
