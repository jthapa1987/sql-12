# Election Database API

A RESTful API for managing candidates and political parties in an election system. Built with Node.js, Express, and MySQL.

## Features

- View all candidates with their party affiliations
- Add, update, and delete candidates
- Manage political parties (list, view, delete)
- Input validation for required fields

## Tech Stack

- **Backend**: Node.js, Express
- **Database**: MySQL
- **Utilities**: mysql2, inputCheck (custom validation)

## Getting Started

### Prerequisites

- Node.js (v14+)
- MySQL Server (v8+)

### Installation

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <project-folder>


## Install dependencies:
   npm install

## Set up the database:

    Log into MySQL: mysql -u root -p

    Run the schema and seeds:
source db/db.sql
source db/schema.sql
source db/seeds.sql

        (If your schema includes parties table, add that schema as well.)

    Configure database connection

        Edit db/connection.js with your MySQL credentials (or use environment variables).

    Start the server
    bash

    npm start

    Server runs on http://localhost:3001

API Endpoints

Candidates
Method	   Endpoint	                Description
GET	   /api/candidates	         Get all candidates with party names
GET	   /api/candidate/:id	        Get a single candidate by ID
POST	   /api/candidate	         Create a new candidate
PUT	   /api/candidate/:id	        Update a candidate's party_id
DELETE	   /api/candidate/:id	       Delete a candidate

POST /api/candidate – Request body example:
{
  "first_name": "Jane",
  "last_name": "Doe",
  "industry_connected": 1,
  "party_id": 2
}

(party_id is optional.)
Parties
Method	Endpoint	Description
GET	/api/parties	Get all parties
GET	/api/party/:id	Get a single party by ID
DELETE	/api/party/:id	Delete a party


## Project Structure:

.
├── db/
│   ├── connection.js      # MySQL connection
│   ├── db.sql             # Drop/create database
│   ├── schema.sql         # Table schemas
│   └── seeds.sql          # Initial data
├── routes/
│   └── apiRoutes.js       # Route handlers
├── utils/
│   └── inputCheck.js      # Input validation utility
├── server.js              # App entry point
└── README.md


## Error Handling :

    Returns 400 for invalid input or missing required fields.

    Returns 404 for routes not found or resources missing.

    Returns 500 for database errors.


## Future Improvements :

    Add authentication/authorization

    Add voting/election results tables

    Deploy to cloud (Heroku, AWS, etc.)

## License:

MIT

## Author :

Jeevan Thapa
