# Product CRUD API

A simple Express.js API using in-memory storage.

## Run

    npm install
    npm start

## Endpoints

| Method | URL | Action |
|---|---|---|
| POST | /products | Create a product |
| GET | /products | Get all products |
| GET | /products/:id | Get a product by ID |
| PUT | /products/:id | Update a product |
| DELETE | /products/:id | Delete a product |

Example body:

    { "name": "Laptop", "price": 500, "description": "Office laptop" }
