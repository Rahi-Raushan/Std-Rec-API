# Student Record API

A simple REST API to manage student data using Express.js and MongoDB.

## Features

- CRUD operations for student records
- MongoDB Atlas integration
- Input validation

## Installation

```bash
npm install
```

## Setup

1. Create `config.env` file with your MongoDB connection:
```
ATLAS_URI="your_mongodb_connection_string"
```

## Usage

Start the server:
```bash
npm start
```

Server runs on: `http://localhost:5000/`

## Student Schema

```json
{
  "name": "String",
  "course": "String", 
  "age": "Number",
  "city": "String"
}
```

## Example Usage

**Add Student:**
```json
POST /students
{
  "name": "Raushan",
  "course": "CSE",
  "age": 21,
  "city": "Bhilai"
}
```