# Setup

### 1. Clone the project.
```bash
git clone git@github.com:mennohie/wdm-project-group-9.git
```

### 2. Open the project.
```bash
cd wdm-project-group-9
```

### 3. Build and Run with Docker Compose.
Assuming you have Docker installed.
```bash
docker-compose up --build
```
You should now also be able to see the project inside Docker Desktop.

# Test

### 1. Install all dependencies.
```bash
pip install -r requirements.txt
```

### 2. Execute all unit tests.
```bash
cd test
python -m unittest test_microservices.py
```