# FastAPI Cheatsheet

## Installation
```bash
pip install "fastapi[all]" uvicorn
uvicorn main:app --reload  # Lancer
uvicorn app.main:app --reload
```

## Application de base
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello World"}
```

## Routage
```python
@app.get("/items/{item_id}")
def get_item(item_id: int):
    return {"item_id": item_id}

@app.post("/items/")
def create_item(item: dict):
    return item
```

## Modèles Pydantic
```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float
    is_active: bool = True

@app.post("/items/")
def create_item(item: Item):
    return item
```

## Validation
```python
from fastapi import Query

@app.get("/items/")
def read_items(q: str = Query(..., min_length=3)):
    return {"q": q}
```

## Authentification JWT
```python
from jose import jwt
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.post("/token")
def login(form_data: OAuth2PasswordRequestForm = Depends()):
    token = jwt.encode({"sub": form_data.username}, "secret", algorithm="HS256")
    return {"access_token": token, "token_type": "bearer"}

@app.get("/protected/")
def protected(token: str = Depends(oauth2_scheme)):
    return {"user": "authenticated"}
```

## Base de données
```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

engine = create_engine("sqlite:///./test.db")
SessionLocal = sessionmaker(bind=engine)
Base = declarative_base()

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    name = Column(String)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.post("/users/")
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    db_user = User(name=user.name)
    db.add(db_user)
    db.commit()
    return db_user
```

## Tests
```python
from fastapi.testclient import TestClient

client = TestClient(app)

def test_read_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Hello World"}
```

## Upload fichiers
```python
from fastapi import File, UploadFile

@app.post("/upload/")
async def upload(file: UploadFile = File(...)):
    return {"filename": file.filename}
```

## WebSockets
```python
@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    await websocket.send_text("Hello WebSocket!")
```
