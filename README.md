# FastAPI Self-Study Guide: From Beginner to Advanced

This self-study guide starts with basic web concepts and FastAPI installation, then gradually covers data validation, API design, SQL and MongoDB databases, authentication, testing, and project organization. The examples are designed to be followed step by step. Put each example in the indicated file and run it before moving on.

---

## Table of Contents

1. [What Is FastAPI and Why Learn It?](#1-what-is-fastapi-and-why-learn-it)
2. [Installation and Environment Setup](#2-installation-and-environment-setup)
3. [Your First API: Hello World](#3-your-first-api-hello-world)
4. [Core Concepts: Path, Method, and Function](#4-core-concepts-path-method-and-function)
5. [Path Parameters](#5-path-parameters)
6. [Query Parameters](#6-query-parameters)
7. [Data Models with Pydantic](#7-data-models-with-pydantic)
8. [POST Method and Request Body](#8-post-method-and-request-body)
9. [PUT and DELETE Methods](#9-put-and-delete-methods)
10. [Error Handling with HTTPException](#10-error-handling-with-httpexception)
11. [Automatic API Documentation](#11-automatic-api-documentation)
12. [Introduction to Databases](#12-introduction-to-databases)
13. [SQL and SQLAlchemy from Scratch](#13-sql-and-sqlalchemy-from-scratch)
14. [MongoDB from Scratch](#14-mongodb-from-scratch)
15. [Authentication and Authorization with Depends](#15-authentication-and-authorization-with-depends)
16. [Organizing the Project and Separating Layers](#16-organizing-the-project-and-separating-layers)
17. [API Testing with pytest](#17-api-testing-with-pytest)
18. [Preparing the Project for Deployment](#18-preparing-the-project-for-deployment)
19. [Conclusion and Suggested Learning Path](#19-conclusion-and-suggested-learning-path)

---

## 1. What Is FastAPI and Why Learn It?

**FastAPI** is a Python framework for building APIs. An API allows other applications—such as websites, mobile apps, and desktop programs—to communicate with your server and exchange data with it and its database.

### Why FastAPI?

| Feature | Description |
| :--- | :--- |
| **Fast** | Designed for building high-performance APIs. Actual performance also depends on your code, database, network, and deployment setup. |
| **Automatic validation** | Automatically validates incoming data. |
| **Automatic documentation** | Generates interactive API documentation without requiring you to write it manually. |
| **Simple syntax** | Uses standard Python type hints. |
| **Async support** | Supports asynchronous code. Using it correctly depends on the type of operation and the libraries you use. |

### FastAPI vs. Flask

| Criterion | Flask | FastAPI |
| :--- | :--- | :--- |
| **Execution speed** | Suitable for many applications | Designed for high performance |
| **Async support** | More limited and ecosystem-dependent | Built-in support |
| **Automatic documentation** | Usually provided through extensions | Built in, based on OpenAPI |
| **Data validation** | Usually provided through extensions | Integrated with Pydantic |

> **In short:** If you want to build a modern API with automatic documentation and integrated validation, FastAPI is a strong option.

---

## 2. Installation and Environment Setup

### Step 1: Check Python

Make sure Python is installed. In a terminal (Command Prompt on Windows, Terminal on macOS/Linux), run:

```bash
python --version
```

For this guide, use Python **3.11 or later** to work comfortably with current libraries and the MongoDB examples. Minimum supported versions can change, so check the official documentation before starting.

### Step 2: Create a virtual environment

A virtual environment keeps each project's dependencies separate so that libraries installed for one project do not interfere with another.

```bash
python -m venv venv
```

### Step 3: Activate the virtual environment

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

After activation, you should see `(venv)` at the beginning of your terminal prompt.

### Step 4: Install FastAPI

```bash
pip install "fastapi[standard]"
```

> **Note:** The `[standard]` extra installs commonly needed tools, including the Uvicorn server and FastAPI CLI. If you install only `fastapi`, you may need to install a server separately.

### Step 5: Verify the installation

```bash
python -c "import fastapi; print(fastapi.__version__)"
```

If a version number is printed, the installation succeeded.

---

## 3. Your First API: Hello World

### Create the project file

Create a folder named `fastapi_learning`, then create a file named `main.py` inside it:

```python
from fastapi import FastAPI

# 1. Create a FastAPI application instance
app = FastAPI()

# 2. Define a route that handles GET requests
@app.get("/")
def home():
    return {"message": "Hello! My first API is working 🎉"}
```

### Run the server

In the terminal, from the same folder, run:

```bash
fastapi dev main.py
```

> **Note:** `fastapi dev` starts the development server and enables **auto-reload**. When you change the code, the server automatically restarts.

### Test in your browser

Open:

```text
http://127.0.0.1:8000
```

You should see:

```json
{"message": "Hello! My first API is working 🎉"}
```

### Open the automatic documentation

Visit:

```text
http://127.0.0.1:8000/docs
```

You will see an interactive **Swagger UI** page where you can test your API directly from the browser. This is one of FastAPI's major advantages.

---

## 4. Core Concepts: Path, Method, and Function

Before moving on, understand these three key concepts.

### Path

The path is the part of a URL that comes after the domain and port. For example, in `http://127.0.0.1:8000/users`, the path is `/users`.

### HTTP method

An HTTP method specifies the kind of operation requested:

| Method | Purpose | Example |
| :--- | :--- | :--- |
| **GET** | Read data | Retrieve a list of users |
| **POST** | Create data | Register a user |
| **PUT** | Replace a resource completely | Replace a user's entire profile |
| **PATCH** | Update part of a resource | Change only a user's email |
| **DELETE** | Delete data | Delete a user |

### Function

The function declared after a decorator such as `@app.get("/")` is called a *path operation function* or *handler*. When a request reaches that path and method, FastAPI calls the function, converts its return value to JSON when appropriate, and sends the response.

```python
@app.get("/")                   # Decorator: connects this function to a path and method
def home():                     # Handler function
    return {"message": "..."}   # Return value: converted to JSON
```

---

## 5. Path Parameters

Sometimes part of a path needs to be variable. For example, you may want to retrieve a user by ID:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id, "name": f"User number {user_id}"}
```

### Explanation

- `{user_id}` in the path defines a path parameter.
- `user_id: int` in the function declares its type.
- FastAPI automatically checks that the supplied value is an integer.

### Test it

```text
http://127.0.0.1:8000/users/5
```

Response:

```json
{"user_id": 5, "name": "User number 5"}
```

If you provide a non-numeric value:

```text
http://127.0.0.1:8000/users/abc
```

FastAPI normally returns **422 Unprocessable Entity**, along with validation error details. The exact wording can vary between Pydantic versions.

### Multiple path parameters

```python
@app.get("/users/{user_id}/posts/{post_id}")
def get_user_post(user_id: int, post_id: int):
    return {"user_id": user_id, "post_id": post_id}
```

---

## 6. Query Parameters

Query parameters are values that appear after the question mark in a URL:

```text
http://127.0.0.1:8000/users?city=London&age=25
```

Here, `city` and `age` are query parameters.

### Define query parameters in FastAPI

```python
@app.get("/users")
def get_users(city: str | None = None, age: int | None = None):
    return {"city": city, "age": age}
```

### Important notes

- `Optional[str] = None` means that the parameter is optional. If it is omitted from the URL, its value is `None`.
- If you remove the optional type/default and write only `city: str`, the parameter becomes required.

### Test it

- `/users?city=London` → `{"city": "London", "age": null}`
- `/users?city=London&age=25` → `{"city": "London", "age": 25}`
- `/users` → `{"city": null, "age": null}`

### Default values

```python
@app.get("/items")
def get_items(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}
```

If the client does not provide `skip`, the default value `0` is used.

---

## 7. Data Models with Pydantic

So far, we have exchanged simple values. Real applications use structured data—for example, a user may have a name, age, and email address. FastAPI uses **Pydantic** to define and validate these structures.

### Define a model

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int
    email: str
    is_active: bool = True  # Default value
```

### Use the model

```python
@app.post("/users")
def create_user(user: User):
    return {"message": "User created", "user": user}
```

### What happens?

When a client sends data to this POST endpoint, FastAPI:

1. Reads the request body and parses the JSON into Python data.
2. Validates the data against the `User` model.
3. Returns a **422** response with validation details if the data is invalid.
4. Passes an instance of the `User` class to your function if the data is valid.

### Test in `/docs`

Open `http://127.0.0.1:8000/docs`, expand `POST /users`, click **Try it out**, and submit:

```json
{
  "name": "Alex",
  "age": 25,
  "email": "alex@example.com"
}
```

Then change `age` to a string such as `"twenty five"` and see the validation error.

---

## 8. POST Method and Request Body

The **POST** method is commonly used to create a new resource. The data is sent in the **request body**.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float
    description: str | None = None  # Optional

# Temporary in-memory storage (instead of a database)
items_db = []

@app.post("/items")
def create_item(item: Item):
    items_db.append(item)
    return {"message": "Item added", "item": item}
```

### Explanation

- `item: Item` tells FastAPI to parse the request body as an `Item` model.
- `items_db.append(item)` stores the data in a temporary Python list. In the database chapters, we will replace this with persistent storage.

### Test it

In `/docs`, expand `POST /items` and submit:

```json
{
  "name": "Laptop",
  "price": 1500
}
```

---

## 9. PUT and DELETE Methods

### PUT: Replace a resource completely

In standard HTTP semantics, `PUT` is used to replace a resource. If you want to change only a few fields, `PATCH` is usually more appropriate. The following example demonstrates the route shape; it is not connected to a database yet.

```python
@app.put("/items/{item_id}")
def update_item(item_id: int, item: Item):
    return {"message": f"Item {item_id} updated", "item": item}
```

### DELETE: Remove a resource

```python
@app.delete("/items/{item_id}")
def delete_item(item_id: int):
    return {"message": f"Item {item_id} deleted"}
```

### The CRUD operations

A typical resource API supports these operations:

| Operation | Method | Path |
|---|---|---|
| Create | `POST` | `/items` |
| Read all | `GET` | `/items` |
| Read one | `GET` | `/items/{item_id}` |
| Replace completely | `PUT` | `/items/{item_id}` |
| Update partially | `PATCH` | `/items/{item_id}` |
| Delete | `DELETE` | `/items/{item_id}` |

---

## 10. Error Handling with HTTPException

When something goes wrong—for example, when a requested user or item does not exist—you should return an appropriate HTTP status code. FastAPI provides `HTTPException` for this purpose.

```python
from fastapi import HTTPException

@app.get("/items/{item_id}")
def get_item(item_id: int):
    # Assume that items with IDs greater than 100 do not exist.
    if item_id > 100:
        raise HTTPException(
            status_code=404,
            detail="The requested item was not found"
        )
    return {"item_id": item_id, "name": "Sample item"}
```

### Common status codes

| Code | Meaning | Typical use |
| :--- | :--- | :--- |
| **200** | OK | A successful request |
| **201** | Created | After a successful creation |
| **400** | Bad Request | The request is invalid |
| **404** | Not Found | The resource does not exist |
| **401** | Unauthorized | Authentication is missing or invalid |
| **403** | Forbidden | The user is authenticated but lacks permission |

### Test it

```text
http://127.0.0.1:8000/items/200
```

Response (with status code 404):

```json
{"detail": "The requested item was not found"}
```

---

## 11. Automatic API Documentation

One of FastAPI's best features is that it generates interactive API documentation without requiring you to write it manually.

### Important documentation URLs

| URL | Name | Description |
| :--- | :--- | :--- |
| `/docs` | Swagger UI | Interactive documentation; you can test endpoints |
| `/redoc` | ReDoc | Readable API documentation |
| `/openapi.json` | OpenAPI schema | The raw API schema |

### Customize the documentation

You can add information about your API:

```python
app = FastAPI(
    title="User Management API",
    description="A simple API for learning FastAPI",
    version="1.0.0"
)

@app.get("/users", summary="Get the list of users", tags=["Users"])
def get_users():
    """Return a list of all users."""
    return []
```

- **summary:** A short endpoint description.
- **tags:** Groups endpoints in the documentation.
- **docstring:** A longer description displayed in the documentation.

---

## 12. Introduction to Databases

In this chapter, we will first learn what a database is, then explore two major database families—SQL and NoSQL—with practical examples.

### What is a database?

A **database** is an organized place to store information, such as users, products, orders, and messages. Instead of keeping information only in temporary variables, we store it in a database so that it remains available after the application stops.

Two common database families are:

- **Relational (SQL):** Data is usually stored in tables, rows, and columns. Examples include SQLite and PostgreSQL.
- **Document-oriented (NoSQL):** Data is stored in documents with a JSON-like structure. MongoDB is a common example.

### SQL vs. MongoDB

| Relational database | MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Join | References, `$lookup`, or embedded documents |

For example, a product may be stored as a row in a SQL table named `products`. In MongoDB, the same product would be a document in a collection named `products`.

---

## 13. SQL and SQLAlchemy from Scratch

This chapter assumes you have no previous experience with SQL or databases. We will begin with tables and relationships, write basic SQL statements, practice with SQLite, and finally build a complete CRUD API using SQLAlchemy.

### 13.1. What is a relational database?

A relational database stores information in **tables**. Each table consists of rows and columns:

- **Table:** A collection of similar records, such as `users`.
- **Row:** One record, such as the information about a single user.
- **Column:** One attribute, such as a name or email address.
- **Schema:** The definition of tables, columns, data types, and constraints.
- **SQL:** A standard language for defining, reading, updating, and deleting data in relational databases.

Example `users` table:

| id | name | email | age |
|---:|---|---|---:|
| 1 | Sara | sara@example.com | 24 |
| 2 | Reza | reza@example.com | 31 |

Each row represents a user, and each column represents one property of users.

### 13.2. How are SQL, SQLite, PostgreSQL, and MySQL different?

**SQL is a language; SQLite, PostgreSQL, and MySQL are database management systems.** They use SQL, but differ in features, data types, installation, and some syntax details.

| System | Description | Common use |
|---|---|---|
| SQLite | Lightweight and file-based; usually does not need a separate server | Learning, prototyping, and small applications |
| PostgreSQL | Powerful, open-source, and feature-rich | Many production systems |
| MySQL | Popular and widely used | Websites and business applications |

In this guide, we will start with **SQLite** so that you can learn without installing a separate database server. Later, you can switch to PostgreSQL by changing the connection URL and installing the appropriate driver.

### 13.3. Primary keys and foreign keys

To connect tables, you need to understand these concepts:

- **Primary Key:** A column or group of columns that uniquely identifies each row. It is commonly named `id` and must be unique and non-null.
- **Foreign Key:** A column that refers to a key in another table and establishes a relationship between the tables.
- **UNIQUE:** Ensures that a value (or combination of values) does not appear more than once.
- **NOT NULL:** Prevents a column from having a `NULL` value.
- **DEFAULT:** Defines a default value for a column.

For example, each order belongs to a user. The `orders` table can contain a `user_id` column that references `users.id`.

```text
users
+----+--------+
| id | name   |
+----+--------+
| 1  | Sara   |
| 2  | Reza   |
+----+--------+

orders
+----+---------+--------+
| id | user_id | total  |
+----+---------+--------+
| 1  | 1       | 450000 |
| 2  | 1       | 120000 |
| 3  | 2       | 800000 |
+----+---------+--------+
```

In this example, Sara has two orders and Reza has one.

### 13.4. Relationships between tables

There are three common relationship types:

1. **One-to-One:** Each user has at most one profile, and each profile belongs to one user.
2. **One-to-Many:** One user can have multiple orders, while each order belongs to one user.
3. **Many-to-Many:** A student can enroll in multiple courses, and each course can have multiple students. This is usually implemented with a junction table such as `student_courses`.

### 13.5. Essential SQL statements

SQL statements are often grouped by their purpose. Start with these:

| Statement | Purpose |
|---|---|
| `CREATE TABLE` | Create a table |
| `INSERT INTO` | Insert a new row |
| `SELECT` | Read data |
| `WHERE` | Filter rows |
| `ORDER BY` | Sort results |
| `UPDATE` | Modify data |
| `DELETE` | Delete data |
| `JOIN` | Combine related data from multiple tables |
| `ALTER TABLE` | Change a table's structure |

Create a table and insert a record:

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    age INTEGER
);

INSERT INTO users (name, email, age)
VALUES ('Sara', 'sara@example.com', 24);
```

Read data:

```sql
-- All columns and rows
SELECT * FROM users;

-- Only the name and email
SELECT name, email
FROM users;

-- Filter rows
SELECT * FROM users
WHERE age >= 18;

-- Sort and limit the results
SELECT * FROM users
ORDER BY age DESC
LIMIT 10;
```

Update and delete data:

```sql
UPDATE users
SET age = 25
WHERE id = 1;

DELETE FROM users
WHERE id = 1;
```

**Important warning:** If you forget the `WHERE` clause in an `UPDATE` or `DELETE` statement, you may modify or delete every row in the table. Always check the condition before running these statements.

### 13.6. What does JOIN mean?

When related information is stored in different tables, `JOIN` lets you view it together. For example, to retrieve user names and their order totals:

```sql
SELECT users.name, orders.total
FROM users
JOIN orders ON users.id = orders.user_id;
```

The `ON` clause specifies which columns connect the tables. Two important JOIN types are:

- `INNER JOIN`: Returns only rows that have matching values in both tables.
- `LEFT JOIN`: Returns every row from the left table and matching rows from the right table. If there is no match, the right-side columns contain `NULL`.

### 13.7. Install the required package

With your project's virtual environment activated, run:

```bash
pip install sqlalchemy
```

For SQLite, Python usually does not require a separate driver; the `sqlite3` module is included with Python.

### 13.8. What is an ORM, and what does SQLAlchemy do?

You can write SQL directly, but in Python applications you may prefer to work with Python classes and objects. **ORM** stands for *Object Relational Mapper*. It maps Python classes to database tables and instances of those classes to table rows.

This guide uses **SQLAlchemy 2.x**:

- A SQLAlchemy model class describes a table's structure.
- `Engine` manages database connectivity.
- `Session` is the unit of work used to read and write data and manage transactions.
- `commit()` saves the transaction.
- `rollback()` undoes uncommitted changes after an error.

An ORM does not replace SQL. SQLAlchemy ultimately generates and executes SQL statements for the database.

### 13.9. Build a SQL project with FastAPI

Create a folder named `fastapi_sql` with the following files:

```text
fastapi_sql/
├── main.py
└── test.db       # Created after the first run
```

To keep this tutorial simple, we will put all the code in `main.py`. In the project-structure chapter, we will separate it into multiple files.

**File: `main.py`**

```python
from typing import Generator

from fastapi import Depends, FastAPI, HTTPException, status
from pydantic import BaseModel, ConfigDict, Field
from sqlalchemy import Float, Integer, String, create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, sessionmaker

# 1) SQLite database URL. The test.db file is created next to main.py.
DATABASE_URL = "sqlite:///./test.db"

# SQLite has a default thread restriction.
# This option is commonly needed for synchronous FastAPI endpoints.
engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False},
)

# 2) Session factory. Do not share one Session between requests.
SessionLocal = sessionmaker(
    bind=engine,
    autoflush=False,
    expire_on_commit=False,
)

# 3) Base class for SQLAlchemy models
class Base(DeclarativeBase):
    pass

# 4) Database model: each Item object represents a row in the items table.
class Item(Base):
    __tablename__ = "items"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, index=True)
    name: Mapped[str] = mapped_column(String(120), nullable=False, index=True)
    price: Mapped[float] = mapped_column(Float, nullable=False)
    description: Mapped[str | None] = mapped_column(String(500), nullable=True)

# 5) Create tables if they do not exist.
# In real projects, use a migration tool to manage schema changes.
Base.metadata.create_all(bind=engine)

# 6) Pydantic models for API input and output
class ItemCreate(BaseModel):
    name: str = Field(min_length=1, max_length=120)
    price: float = Field(gt=0)
    description: str | None = Field(default=None, max_length=500)

class ItemUpdate(BaseModel):
    name: str | None = Field(default=None, min_length=1, max_length=120)
    price: float | None = Field(default=None, gt=0)
    description: str | None = Field(default=None, max_length=500)

class ItemOut(BaseModel):
    id: int
    name: str
    price: float
    description: str | None

    model_config = ConfigDict(from_attributes=True)

app = FastAPI(title="SQL and FastAPI Tutorial")

# 7) Create one Session per request and close it when the request finishes
def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# 8) CREATE: create a new item
@app.post("/items", response_model=ItemOut, status_code=status.HTTP_201_CREATED)
def create_item(data: ItemCreate, db: Session = Depends(get_db)):
    item = Item(**data.model_dump())
    db.add(item)

    try:
        db.commit()
        db.refresh(item)  # Load the ID generated by the database
    except Exception:
        db.rollback()
        raise

    return item

# 9) READ: list items
@app.get("/items", response_model=list[ItemOut])
def list_items(
    skip: int = 0,
    limit: int = 20,
    db: Session = Depends(get_db),
):
    if skip < 0 or not 1 <= limit <= 100:
        raise HTTPException(status_code=400, detail="Invalid pagination values")

    statement = select(Item).order_by(Item.id).offset(skip).limit(limit)
    return db.scalars(statement).all()

# 10) READ: retrieve one item by ID
@app.get("/items/{item_id}", response_model=ItemOut)
def get_item(item_id: int, db: Session = Depends(get_db)):
    item = db.get(Item, item_id)
    if item is None:
        raise HTTPException(status_code=404, detail="Item not found")
    return item

# 11) UPDATE: partially update an item with PATCH
@app.patch("/items/{item_id}", response_model=ItemOut)
def update_item(item_id: int, data: ItemUpdate, db: Session = Depends(get_db)):
    item = db.get(Item, item_id)
    if item is None:
        raise HTTPException(status_code=404, detail="Item not found")

    changes = data.model_dump(exclude_unset=True)
    if not changes:
        raise HTTPException(status_code=400, detail="Send at least one field to update")

    for field, value in changes.items():
        setattr(item, field, value)

    try:
        db.commit()
        db.refresh(item)
    except Exception:
        db.rollback()
        raise

    return item

# 12) DELETE: delete an item
@app.delete("/items/{item_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_item(item_id: int, db: Session = Depends(get_db)):
    item = db.get(Item, item_id)
    if item is None:
        raise HTTPException(status_code=404, detail="Item not found")

    db.delete(item)
    db.commit()
    return None
```

### 13.10. Run the API and test CRUD operations

In the terminal, from the `fastapi_sql` folder with the virtual environment activated, run:

```bash
fastapi dev main.py
```

Then open `http://127.0.0.1:8000/docs` and try the endpoints:

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/items` | Create an item |
| `GET` | `/items` | List items |
| `GET` | `/items/{item_id}` | Retrieve one item |
| `PATCH` | `/items/{item_id}` | Partially update an item |
| `DELETE` | `/items/{item_id}` | Delete an item |

Example body for `POST /items`:

```json
{
  "name": "Keyboard",
  "price": 1250,
  "description": "Mechanical keyboard"
}
```

After creating the item, copy the `id` from the response and use it to test retrieval, updating, and deletion.

### 13.11. SQLAlchemy models vs. Pydantic models

These models may look similar, but they have different responsibilities:

| Model | Responsibility |
|---|---|
| `Item` in SQLAlchemy | Defines the database table and interacts with the database |
| `ItemCreate` in Pydantic | Validates data sent by the client when creating an item |
| `ItemUpdate` in Pydantic | Validates update data |
| `ItemOut` in Pydantic | Defines the shape of the API response |

It is usually better not to use your database model directly as the API input contract. Keeping these models separate gives you more control and improves security.

### 13.12. Sessions, transactions, and error handling

A `Session` is a workspace for database operations. Typically, one Session is created per request and closed when the request ends.

- `add()` adds an object to the Session for tracking and insertion.
- `commit()` commits the transaction.
- `refresh()` reloads current values from the database, such as a generated ID.
- `rollback()` undoes uncommitted changes.
- `close()` releases Session resources.

If several operations must either all succeed or all be cancelled, perform them in one transaction. This relates to the ACID principles: Atomicity, Consistency, Isolation, and Durability.

### 13.13. What is an index, and why does it matter?

An index is an auxiliary data structure that can make searches and sorting faster, much like the index at the back of a book. However, indexes consume storage and can make inserts and updates somewhat more expensive.

In SQLAlchemy, you can define indexes on columns that are frequently searched. In the example above, `name` has `index=True`. For user email addresses, a uniqueness constraint (`unique=True`) is often useful to prevent duplicate addresses.

### 13.14. Relationships in SQLAlchemy

Here is a simple one-to-many relationship: an author can have multiple books. In SQLAlchemy, this relationship is defined with `ForeignKey` and `relationship()`:

```python
from sqlalchemy import ForeignKey
from sqlalchemy.orm import Mapped, mapped_column, relationship

class Author(Base):
    __tablename__ = "authors"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))

    books: Mapped[list["Book"]] = relationship(back_populates="author")

class Book(Base):
    __tablename__ = "books"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(150))
    author_id: Mapped[int] = mapped_column(ForeignKey("authors.id"))

    author: Mapped["Author"] = relationship(back_populates="books")
```

In this example:

- `author_id` is a foreign key that references `authors.id`.
- `Author.books` is the collection of books written by an author.
- `Book.author` refers to the author of a particular book.
- `back_populates` connects the two sides of the relationship.

Treat this as a standalone relationship example. To run it, define the classes alongside your project's `Base` class and then create the tables.

### 13.15. What are migrations? Why is `create_all` not enough for production?

`Base.metadata.create_all()` creates tables that do not exist, but it is not a complete tool for managing gradual database schema changes. For example, if you later add a column or change a column's type, this command alone will not apply every required change.

Tools such as **Alembic** manage database schema versions. A migration is like a history of schema changes: it lets you record changes step by step and apply them consistently in different environments.

### 13.16. When should you switch from SQLite to PostgreSQL?

SQLite is very useful for learning and small projects. When an application becomes multi-user, high-traffic, or deployed on a server, PostgreSQL is often a suitable option. SQLAlchemy supports multiple databases. In many cases, you can keep the same models and much of the ORM code by installing the appropriate driver and changing `DATABASE_URL`.

Example PostgreSQL URL (replace the placeholders with your actual values):

```text
postgresql+psycopg://USERNAME:PASSWORD@HOST:5432/DATABASE_NAME
```

You must install the appropriate driver, such as `psycopg`, for this URL. Do not put your database password directly in your source code; read it from an environment variable.

### 13.17. SQL exercises

1. Design a `students` table with `id`, `name`, `email`, and `age` columns.
2. Insert three students and retrieve them with `SELECT`.
3. Use `WHERE` to display only students older than 20.
4. Update one student's age.
5. Create `courses` and an enrollment junction table to model a many-to-many relationship.
6. Implement a student-management API with create, list, retrieve-one, update, and delete operations.

### Official SQL and SQLAlchemy resources

- [SQLBolt](https://sqlbolt.com/) for interactive SQL practice.
- [SQLAlchemy 2.x Tutorial](https://docs.sqlalchemy.org/en/20/tutorial/) for a deeper understanding of SQLAlchemy and ORM.
- [FastAPI SQL Databases guide](https://fastapi.tiangolo.com/tutorial/sql-databases/) for database integration patterns.

---

## 14. MongoDB from Scratch

In the previous chapter, we learned relational databases and SQL. Now we will explore a different model: MongoDB. This chapter assumes no prior MongoDB experience. We will begin with documents and collections, set up the environment, read and write data with Python, and finish by building an API.

### 14.1. What is MongoDB, and how is it different from SQL?

MongoDB is a document-oriented NoSQL database. Instead of storing information in relational tables, it stores data in documents with a JSON-like structure. MongoDB stores documents in BSON, a binary and extended representation of JSON.

NoSQL does not mean “without structure.” MongoDB allows more flexibility in document shape, but thoughtful data design, validation, and constraints are still important.

### 14.2. Core MongoDB concepts

Think of the structure from largest to smallest:

| Concept | Simple meaning | Example |
| :--- | :--- | :--- |
| Deployment/Cluster | A MongoDB server or group of servers | A cloud cluster |
| Database | A collection of an application's data | `shop_db` |
| Collection | A group of similar documents, roughly like a table | `products` |
| Document | One record, roughly like a row | One product |
| Field | A property inside a document, roughly like a column | `name`, `price` |

Example document:

```json
{
  "_id": "An identifier generated by MongoDB",
  "name": "Keyboard",
  "price": 2500,
  "in_stock": true,
  "tags": ["computers", "accessories"],
  "details": {
    "brand": "Example",
    "color": "black"
  }
}
```

Notes:

- Documents have a JSON-like structure, but MongoDB stores them as **BSON**.
- Every document in a collection has a unique `_id` field by default.
- `_id` is commonly an `ObjectId`. You can convert it to a string for use in URLs and JSON responses.
- Documents in one collection do not have to contain exactly the same fields. Nevertheless, data structures should be designed deliberately and predictably.

### 14.3. SQL vs. MongoDB: mapping the concepts

| Relational concept | MongoDB concept |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary Key | Unique `_id` field |
| JOIN | References, `$lookup`, or embedded documents |

These are approximate mappings to help you understand the basics. A collection is not exactly the same as a table, and a document does not have all the same constraints as a relational row.

### 14.4. Set up MongoDB: two options

You can use either of the following approaches.

**Option 1: MongoDB Atlas (recommended for beginners)**

Atlas is MongoDB's official cloud service, so you do not need to install a database server on your computer.

1. Visit [MongoDB Atlas](https://www.mongodb.com/atlas) and create an account.
2. Create a project and a free or trial cluster, if a free tier is available in your region.
3. Under **Database Access**, create a database user. This username and password are different from your website login.
4. Under **Network Access**, add an IP address that is allowed to connect. For learning, you can add your current IP. Do not leave unrestricted public access enabled in a production environment.
5. On the cluster page, choose **Connect**, then **Drivers**, and copy the Python connection string.
6. Replace the username, password, and cluster name with your actual values. If the password contains characters such as `@`, `#`, or `/`, URL-encode it.

Example connection string format:

```text
mongodb+srv://USERNAME:PASSWORD@cluster0.example.mongodb.net/?retryWrites=true&w=majority
```

This string gives your application access to the database. Do not share it with other people.

**Option 2: Local installation**

If you install MongoDB Community Server on your computer, it commonly listens at `mongodb://localhost:27017`. Installation and service startup vary by operating system. Follow the [official MongoDB installation documentation](https://www.mongodb.com/docs/manual/installation/). Atlas is simpler for this tutorial.

### 14.5. Install Python packages

In the same project virtual environment, run:

```bash
pip install "pymongo" python-dotenv email-validator
```

This chapter uses the **PyMongo Async API** and the `AsyncMongoClient` class. This approach is suitable for asynchronous I/O operations in FastAPI. Older examples may use the Motor library; for new projects, check the current PyMongo documentation.

### 14.6. Store the connection string safely in an environment file

Create a file named `.env` in the project root:

```env
MONGODB_URL=mongodb+srv://USERNAME:PASSWORD@cluster0.example.mongodb.net/?retryWrites=true&w=majority
MONGODB_DATABASE=fastapi_learning
```

Create or update `.gitignore`:

```gitignore
.env
venv/
__pycache__/
```

**Why?** Your database password should not be committed to Git or included in files you share. Do not publish `.env`. In production, use a Secret Manager or the hosting provider's secure environment variables.

### 14.7. Your first Python connection to MongoDB

Create `mongo_test.py`:

```python
import asyncio
import os

from dotenv import load_dotenv
from pymongo import AsyncMongoClient

load_dotenv()

async def main():
    uri = os.getenv("MONGODB_URL")
    if not uri:
        raise RuntimeError("MONGODB_URL is not configured")

    client = AsyncMongoClient(uri)

    try:
        # Ping the server to verify the connection.
        result = await client.admin.command("ping")
        print("Connection successful:", result)

        db = client["fastapi_learning"]
        print("Database name:", db.name)
    finally:
        await client.close()

if __name__ == "__main__":
    asyncio.run(main())
```

Run it:

```bash
python mongo_test.py
```

If you see the successful connection message, your Python program has connected to MongoDB.

### 14.8. Understanding databases and collections

In Python:

```python
db = client["fastapi_learning"]
products = db["products"]
```

These statements reference a database and a collection. MongoDB generally creates a database and collection physically when the first document is stored. Merely obtaining these references does not necessarily create anything on the server.

### 14.9. Basic MongoDB CRUD operations with PyMongo

In the following examples, assume `products` is a collection.

**A. Create a document: `insert_one`**

```python
result = await products.insert_one({
    "name": "Mouse",
    "price": 500,
    "in_stock": True
})

print("Document ID:", result.inserted_id)
```

Use `insert_many([...])` to insert multiple documents.

**B. Read one document: `find_one`**

```python
product = await products.find_one({"name": "Mouse"})
print(product)
```

If no document matches, the result is `None`.

**C. Read multiple documents: `find`**

```python
cursor = products.find({"in_stock": True})

async for product in cursor:
    print(product)
```

`find` returns a cursor, which lets you iterate over results incrementally. To limit the number of results:

```python
cursor = products.find({}).skip(0).limit(10)
items = await cursor.to_list(length=10)
```

For real applications, use pagination for large result sets.

**D. Filters and operators**

```python
# Price greater than 100
await products.find({"price": {"$gt": 100}}).to_list(length=100)

# Price between two values
await products.find({
    "price": {"$gte": 100, "$lte": 1000}
}).to_list(length=100)

# Name matches one of the supplied values
await products.find({"name": {"$in": ["Mouse", "Keyboard"]}}).to_list(length=100)
```

Common operators include:

| Operator | Meaning |
|---|---|
| `$gt` | Greater than |
| `$gte` | Greater than or equal to |
| `$lt` | Less than |
| `$lte` | Less than or equal to |
| `$in` | Matches one of the values in an array |
| `$ne` | Not equal |

**E. Update a document: `update_one`**

```python
result = await products.update_one(
    {"name": "Mouse"},
    {"$set": {"price": 550}}
)

print("Updated documents:", result.modified_count)
```

**F. Delete a document: `delete_one`**

```python
result = await products.delete_one({"name": "Mouse"})
print("Deleted documents:", result.deleted_count)
```

Be careful with filters. An overly broad filter can update or delete more documents than intended.

### 14.10. Connect MongoDB to FastAPI

For a web application, create one `AsyncMongoClient` for the application lifecycle instead of creating a new client for every request. The client manages connection pooling.

The following is the core pattern. Put the connection setup in your application and make the database available to route handlers through the request or a dependency:

```python
import os
from contextlib import asynccontextmanager

from fastapi import FastAPI, Request
from dotenv import load_dotenv
from pymongo import AsyncMongoClient

load_dotenv()

@asynccontextmanager
async def lifespan(app: FastAPI):
    uri = os.getenv("MONGODB_URL")
    if not uri:
        raise RuntimeError("MONGODB_URL is not configured")

    client = AsyncMongoClient(uri)
    app.state.mongo_client = client
    app.state.db = client[os.getenv("MONGODB_DATABASE", "fastapi_learning")]

    try:
        await client.admin.command("ping")
        yield
    finally:
        await client.close()

app = FastAPI(lifespan=lifespan)

def get_collection(request: Request):
    return request.app.state.db["books"]
```

The `lifespan` context starts the client when the application starts and closes it when the application shuts down. The `get_collection` function retrieves the collection used by the routes.

### 14.11. Build a CRUD API with MongoDB

MongoDB uses `ObjectId` for document identifiers. Since an `ObjectId` is not a standard JSON value, convert it to a string in API responses and validate IDs received in URLs.

A Pydantic input model can look like this:

```python
from pydantic import BaseModel, EmailStr, Field

class BookCreate(BaseModel):
    title: str = Field(min_length=1, max_length=150)
    author: str = Field(min_length=1, max_length=100)
    price: float = Field(gt=0)
    email: EmailStr
```

A complete route implementation follows the same CRUD pattern as the SQL example. The essential operations are:

```python
from bson import ObjectId
from fastapi import HTTPException, Request, status

def parse_object_id(value: str) -> ObjectId:
    if not ObjectId.is_valid(value):
        raise HTTPException(status_code=400, detail="Invalid book ID")
    return ObjectId(value)

def serialize_book(book: dict) -> dict:
    return {
        "id": str(book["_id"]),
        "title": book["title"],
        "author": book["author"],
        "price": book["price"],
        "email": book["email"],
    }

@app.post("/books", status_code=status.HTTP_201_CREATED)
async def create_book(data: BookCreate, request: Request):
    collection = get_collection(request)
    result = await collection.insert_one(data.model_dump())
    book = await collection.find_one({"_id": result.inserted_id})
    return serialize_book(book)

@app.get("/books")
async def list_books(request: Request):
    collection = get_collection(request)
    cursor = collection.find({}).limit(100)
    books = await cursor.to_list(length=100)
    return [serialize_book(book) for book in books]

@app.get("/books/{book_id}")
async def get_book(book_id: str, request: Request):
    collection = get_collection(request)
    book = await collection.find_one({"_id": parse_object_id(book_id)})
    if book is None:
        raise HTTPException(status_code=404, detail="Book not found")
    return serialize_book(book)

@app.patch("/books/{book_id}")
async def update_book(book_id: str, data: BookUpdate, request: Request):
    collection = get_collection(request)
    changes = data.model_dump(exclude_unset=True)
    if not changes:
        raise HTTPException(status_code=400, detail="Send at least one field to update")

    result = await collection.update_one(
        {"_id": parse_object_id(book_id)},
        {"$set": changes},
    )
    if result.matched_count == 0:
        raise HTTPException(status_code=404, detail="Book not found")

    book = await collection.find_one({"_id": parse_object_id(book_id)})
    return serialize_book(book)

@app.delete("/books/{book_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_book(book_id: str, request: Request):
    collection = get_collection(request)
    result = await collection.delete_one({"_id": parse_object_id(book_id)})
    if result.deleted_count == 0:
        raise HTTPException(status_code=404, detail="Book not found")
    return None
```

For this snippet, define `BookUpdate` as a Pydantic model with optional update fields, similar to the `ItemUpdate` model in the SQL chapter. The routes are intended to illustrate the CRUD pattern; combine them with the imports, application setup, and models in your project.

### 14.12. Run the project and test the API

From the project folder, run:

```bash
fastapi dev main.py
```

Then open:

```text
http://127.0.0.1:8000/docs
```

Try these endpoints:

| Method | Path | Purpose |
| :--- | :--- | :--- |
| `POST` | `/books` | Create a book |
| `GET` | `/books` | List books |
| `GET` | `/books/{book_id}` | Retrieve one book |
| `PATCH` | `/books/{book_id}` | Partially update a book |
| `DELETE` | `/books/{book_id}` | Delete a book |

Example body for `POST /books`:

```json
{
  "title": "Learning Python",
  "author": "Alex Smith",
  "price": 35,
  "email": "author@example.com"
}
```

After the request succeeds, you will receive an identifier that looks like a string. Keep it to test retrieval, updating, and deletion.

### 14.13. Common MongoDB connection errors

| Error or symptom | Possible cause | What to check |
|---|---|---|
| `ServerSelectionTimeout` | Your IP is not allowed in Network Access, or the network is unavailable | Check your IP allowlist and internet connection |
| `Authentication failed` | Incorrect username or password | Check Database Access and the connection string |
| `Invalid URI` | The connection string is incomplete, or the password contains special characters | Copy the URI carefully and URL-encode the password |
| `MONGODB_URL` is not configured | `.env` was not loaded or the variable name is wrong | Check the file location and `load_dotenv()` |
| `InvalidId` | The ID in the URL is not a valid ObjectId | Validate the ID before converting it |

### 14.14. MongoDB design and security guidelines

- Do not create a new client for every request. Keep one `AsyncMongoClient` for the application lifecycle and close it during shutdown.
- Do not put the connection string or database password in your source code.
- Restrict network access and database-user permissions to the minimum required.
- Validate incoming data with Pydantic. Do not turn raw user input directly into MongoDB filters or operators.
- Create indexes for frequently searched fields after reviewing your access patterns.
- Convert `ObjectId` values to strings in API responses; standard JSON does not natively support ObjectId.
- Use pagination for large datasets instead of loading every document into memory.
- In larger projects, separate connection code, models, schemas, routers, and data-access operations into different files.

### 14.15. Indexes, validation, and data modeling in MongoDB

An index can make MongoDB queries faster, but it consumes storage and can make writes somewhat more expensive:

```python
await db["products"].create_index("name")
await db["users"].create_index("email", unique=True)
```

The `unique=True` option prevents duplicate values for that field. If a duplicate is inserted, MongoDB raises a duplicate-key error. In a real API, handle this error and return a useful response such as `409 Conflict`.

Two important document-design patterns are:

- **Embedding:** Store related information inside a nested document. This is useful when related data is usually read together and its size is manageable.
- **Referencing:** Store the identifier of a related document. This is useful for independent relationships or data shared by multiple documents.

The choice depends on read/write patterns, document size, and application requirements.

### 14.16. MongoDB or SQL: which should you choose?

MongoDB can be a good fit for document-shaped data whose structure needs to evolve. However, it is not the best choice for every project. If you have complex relationships, multi-table transactions, or heavy relational reporting, PostgreSQL or another relational database may be more appropriate. Choose a database based on the actual needs of your application.

---

## 15. Authentication and Authorization with Depends

You can use `Depends` to check authentication. Here is a simple **API key** example:

```python
import os

from fastapi import Depends, Header, HTTPException

# For demonstration only. Do not hard-code a real key.
API_KEY = os.getenv("API_KEY")
if not API_KEY:
    raise RuntimeError("Set the API_KEY environment variable")

def verify_api_key(x_api_key: str = Header(...)):
    if x_api_key != API_KEY:
        raise HTTPException(status_code=401, detail="Invalid API key")
    return x_api_key

@app.get("/protected")
def protected_route(api_key: str = Depends(verify_api_key)):
    return {"message": "You have access to this endpoint"}
```

### Test it

First, set the `API_KEY` environment variable. Then open `/protected` in `/docs` and enter the same value in the `x-api-key` field. If the environment variable is missing, the application intentionally raises an error at startup. If you provide an incorrect value, you receive a **401** response.

> **Security warning:** This example is only for learning the concept of dependencies. Do not use a default key in production, do not put the key in source code or Git, use HTTPS, and use OAuth2/JWT and secure password storage for real users. Also remember: `401` means credentials are missing or invalid, while `403` means the user does not have the required permission.

---

## 16. Organizing the Project and Separating Layers

As a project grows, keeping all code in one `main.py` file makes maintenance and testing difficult. It is better to separate routes, input/output models, database logic, and configuration.

The following is an educational project structure. If you use MongoDB, you may have files such as `mongo.py` or `repositories.py` instead of a SQL-specific `models.py`:

```text
fastapi_project/
├── app/
│   ├── __init__.py
│   ├── main.py              # Create the application and register routers
│   ├── database.py          # Database connection and Session
│   ├── models.py            # SQLAlchemy models (for SQL projects)
│   ├── schemas.py           # Pydantic models
│   ├── crud.py              # Data-access operations
│   └── routers/
│       ├── __init__.py
│       └── items.py         # Item endpoints
├── .env
├── .gitignore
└── requirements.txt
```

### Example: `app/routers/items.py`

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session

from app.database import get_db
from app.models import DBItem
from app.schemas import ItemCreate, ItemResponse

router = APIRouter(prefix="/items", tags=["items"])

@router.post("/", response_model=ItemResponse)
def create_item(item: ItemCreate, db: Session = Depends(get_db)):
    # ... creation logic
    pass

@router.get("/", response_model=list[ItemResponse])
def get_items(db: Session = Depends(get_db)):
    return db.query(DBItem).all()
```

### File: `app/main.py`

```python
from fastapi import FastAPI
from app.routers import items

app = FastAPI()
app.include_router(items.router)
```

This structure keeps each part of the API in a separate file and makes the project easier to maintain.

---

## 17. API Testing with pytest

Writing an API without tests is like building a device without checking whether it works before using it. Tests help ensure that routes, validation, and responses behave as expected.

### 17.1. Install testing tools

```bash
pip install pytest httpx
```

FastAPI provides `TestClient` for testing routes. The `httpx` package is required to use it.

### 17.2. A simple test

Suppose `main.py` contains a `GET /` endpoint that returns a welcome message. Create a file named `test_main.py` next to it:

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_home():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json()["message"]
```

Run the tests:

```bash
pytest -v
```

In tests, `assert` compares the actual result with the expected result. For APIs that depend on a database, use a separate test database and keep test data separate from real data. You can also replace dependencies with `app.dependency_overrides` so that tests do not connect to your main database.

### 17.3. What should you test?

- Successful responses and status codes for each endpoint.
- Endpoint behavior when invalid data is submitted.
- Behavior when a record does not exist (for example, `404`).
- Access permissions for protected endpoints.
- CRUD operations and edge cases, such as empty lists or invalid pagination values.

---

## 18. Preparing the Project for Deployment

Running an application on your personal computer is different from running it on a production server. Before deployment, review the following checklist:

1. **Environment settings:** Keep database URLs, keys, and passwords in environment variables or a Secret Manager. Never commit them to Git.
2. **Application server:** Use `fastapi dev` during development. For production, use the command and configuration appropriate for your ASGI server and the current FastAPI guidance.
3. **HTTPS:** Protect communication between users and your API with HTTPS in production.
4. **CORS:** Allow only the frontend origins that need access. Do not unnecessarily allow every origin in production.
5. **Database:** Back up important data, restrict database access, and manage schema migrations.
6. **Logging and monitoring:** Record errors, but do not write passwords, tokens, or confidential information to logs.
7. **Validation and authorization:** Input validation does not replace authentication or authorization checks.

This chapter is only an introductory checklist. Professional deployment, Docker, CI/CD, secrets management, and service monitoring each deserve their own study.

---

## 19. Conclusion and Suggested Learning Path

By the end of this guide, you should be able to:

- Build a simple API with FastAPI and understand paths and HTTP methods.
- Validate input with Pydantic and return appropriate responses and errors.
- Explain the difference between relational and document-oriented databases.
- Build a CRUD API with SQLite and SQLAlchemy.
- Store and retrieve data with MongoDB and PyMongo Async.
- Use dependencies to manage resources and control access.
- Write basic tests for API endpoints and organize a project.

**Suggested practice order:** First complete the API without a database. Then implement the CRUD project once with SQLite/SQLAlchemy and once with MongoDB. Keep the API endpoints as similar as possible in both versions so that you can better understand the differences in data storage.

Continue learning by reading the official FastAPI, SQLAlchemy, and MongoDB documentation while building small projects.
