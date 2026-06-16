# Bookstore API

## Overview

A simple REST API built with Node.js, Express, and MongoDB to manage books.

## Features

* Add a book
* Get all books
* Get book by ID
* Update a book
* Delete a book

## Tech Stack

* Node.js
* Express.js
* MongoDB
* Mongoose
* Dotenv

## Project Structure

```
config/     database connection
models/     Book schema
routes/     API routes
server.js   entry point
.env        environment variables
```

## Setup

1. Install dependencies

```bash
npm install
```

2. Create `.env` file

```env
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/bookstore
```

3. Run server

```bash
node server.js
```

## API Routes

* POST `/api/books`
* GET `/api/books`
* GET `/api/books/:id`
* PUT `/api/books/:id`
* DELETE `/api/books/:id`
