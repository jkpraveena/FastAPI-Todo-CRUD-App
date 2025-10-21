# FastAPI-Todo-CRUD-App
This project is a simple Todo API built using FastAPI, SQLAlchemy, and Pydantic. It demonstrates how to perform CRUD operations (Create, Read, Update, Delete) on a database using RESTful API endpoints.

The project uses:
	•	FastAPI → to build the backend API.
	•	SQLAlchemy ORM → to interact with the database (create tables, save data, etc).
	•	Pydantic schemas → for input validation and output formatting.
	•	Postman → to test all the API endpoints (sending requests and viewing responses).

You can:
	•	Create a new todo
	•	View all todos
	•	Get a single todo by ID
	•	Update an existing todo
	•	Delete a todo

The app connects the schemas (data format) and models (database tables) using a database session (dependency injection) pattern, showing how real-world backend APIs work in FastAPI.
