# Quick Start Implementation Guide

## 1. Project Structure Setup

```bash
mkdir global-numeral-systems-app
cd global-numeral-systems-app

# Backend
mkdir backend
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
touch requirements.txt
touch main.py
touch converters.py
touch models.py
touch database.py
cd ..

# Frontend
npx create-react-app frontend
cd frontend
npm install axios react-router-dom zustand
cd ..

# Root config files
touch docker-compose.yml
touch .gitignore
```

## 2. Requirements.txt (Backend Dependencies)

```
fastapi==0.104.1
uvicorn==0.24.0
pydantic==2.5.0
sqlalchemy==2.0.23
psycopg2-binary==2.9.9
redis==5.0.1
python-jose==3.3.0
passlib==1.7.4
pytest==7.4.3
pytest-asyncio==0.21.1
python-dotenv==1.0.0
```

## 3. Environment Configuration

Create `.env` file:

```
DATABASE_URL=postgresql://user:password@localhost:5432/numeral_app
REDIS_URL=redis://localhost:6379
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

## 4. Database Initialization Script

Create `backend/init_db.py`:

```python
from sqlalchemy import create_engine, text
from database import Base
import os

DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://user:password@localhost:5432/numeral_app")

def init_database():
    engine = create_engine(DATABASE_URL)
    
    # Create all tables
    Base.metadata.create_all(bind=engine)
    
    # Insert sample numeral systems
    with engine.connect() as connection:
        connection.execute(text("""
            INSERT INTO numeral_systems (name, base_structure, origin_culture, historical_period, morphology_rules, construction_rules, recursive_logic, cultural_context, examples)
            VALUES 
            ('Roman Numerals', 10, 'Ancient Rome', '1000 BCE - 1200 CE', 'Additive and subtractive', 'I, V, X, L, C, D, M symbols', 'Positional with subtractive rules', 'Ancient Roman counting system', '{"1":"I","5":"V","10":"X"}'),
            ('Binary', 2, 'Modern Mathematics', '1700 - Present', 'Positional base-2', '0 and 1 only', 'Powers of 2', 'Foundation of computing', '{"1":"1","2":"10","5":"101"}'),
            ('Mayan', 20, 'Maya Civilization', '400 BCE - 1500 CE', 'Vigesimal positional', 'Dots and bars', '20-based with 18×20=360', 'Ancient Mesoamerican mathematics', '{"0":"Shell","5":"Bar","20":"Single position higher"}');
        """))
        connection.commit()
    
    print("Database initialized successfully!")

if __name__ == "__main__":
    init_database()
```

## 5. Running the Application

```bash
# Terminal 1: Start PostgreSQL (if using Docker)
docker run --name numeral-db -e POSTGRES_PASSWORD=password -e POSTGRES_DB=numeral_app -p 5432:5432 -d postgres:13

# Terminal 2: Start Redis
docker run --name numeral-cache -p 6379:6379 -d redis:7

# Terminal 3: Initialize database and start backend
cd backend
python init_db.py
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Terminal 4: Start frontend
cd frontend
npm start
```

## 6. API Testing with cURL

```bash
# Test conversion endpoint
curl -X POST http://localhost:8000/api/v1/convert \
  -H "Content-Type: application/json" \
  -d '{
    "number": 1994,
    "source_system": "arabic",
    "target_system": "roman"
  }'

# Expected response:
# {
#   "original_number": 1994,
#   "source_system": "arabic",
#   "target_system": "roman",
#   "result": "MCMXCIV",
#   "explanation": "..."
# }

# List all numeral systems
curl http://localhost:8000/api/v1/systems

# Get system details
curl http://localhost:8000/api/v1/systems/1
```

## 7. Production Deployment

### Using Docker Compose

```bash
docker-compose up -d
```

This will start:
- PostgreSQL database on port 5432
- Redis cache on port 6379
- FastAPI backend on port 8000
- React frontend on port 3000

### Using Kubernetes (Optional)

Create `k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: numeral-app-backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: numeral-app-backend
  template:
    metadata:
      labels:
        app: numeral-app-backend
    spec:
      containers:
      - name: backend
        image: numeral-app-backend:latest
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: database-url
```

```bash
kubectl apply -f k8s/deployment.yaml
```

## 8. Development Best Practices

- Use pre-commit hooks for code formatting
- Run tests before committing: `pytest backend/tests/ -v`
- Use TypeScript for frontend type safety
- Document all API endpoints in OpenAPI/Swagger
- Monitor performance with logging and metrics
- Use CI/CD pipeline (GitHub Actions, GitLab CI, etc.)

---

This quick start guide enables rapid deployment of the complete solution!
