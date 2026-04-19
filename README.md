# mini-rag
A mini RAG (Retrieval-Augmented Generation) system implemented in C++. This project demonstrates how to integrate retrieval-based methods with generative models to enhance the performance of natural language processing tasks.

## Features
- Retrieval of relevant documents from a knowledge base.        
- Generation of responses based on retrieved information.
- Modular design for easy integration with different retrieval and generation models.       
## Project Structure
```
mini-rag/
├── src/               # Source files
│   ├── main.cpp
│   ├── retriever.cpp
│   ├── generator.cpp
│   └── knowledge_base.cpp
├── include/           # Header files
│   ├── retriever.h
│   ├── generator.h
│   └── knowledge_base.h
├── docker/            # Docker configuration
│   ├── Dockerfile
│   └── docker-compose.yml
├── CMakeLists.txt     # CMake build configuration
└── README.md          # This file
``` 


### Building the Project
1. Clone the repository:
```bash
git clone https://github.com/yourusername/mini-rag.git
cd mini-rag
mkdir build
cd build
cmake ..
make
```

2. Run the executable:
```bash
./mini-rag
```

### Building with Docker
```bash
docker-compose -f docker/docker-compose.yml up --build
```

## Components

### Retriever
Handles retrieval of relevant documents from the knowledge base based on input queries.

### Generator
Generates responses based on the user query and retrieved context.

### Knowledge Base
Manages storage and retrieval of documents for the RAG system.

### (optional) setup you command line interface for better readability

``` bash
export PS1="\[\033[01;32m\]\u@\h:\w\n\[\033[00m\]\$ "
```

## installation
``` bash
$ pip install -r requirements.txt
```
## setup the enviroment variables
``` bash
$ cp .env.example .env
```
Set your enviroment variables in the '.env' file.

## Run the FastAPI system
``` bash 
$ uvicorn main:app --reload --host 0.0.0.0 --port 5000