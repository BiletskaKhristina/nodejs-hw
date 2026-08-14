# Node.js HW — Express Notes API

Express-сервер для роботи з колекцією нотаток.

## Technologies

* Node.js
* Express
* CORS
* dotenv
* pino-http
* Nodemon
* ESLint

## Installation

Clone the repository and install dependencies:

```bash
npm install
```

## Environment variables

Create a `.env` file in the root of the project:

```env
PORT=3000
```

## Running the project

Development mode:

```bash
npm run dev
```

Production mode:

```bash
npm start
```

## API Routes

### Get all notes

```http
GET /notes
```

Response:

```json
{
  "message": "Retrieved all notes"
}
```

### Get note by ID

```http
GET /notes/:noteId
```

Example:

```http
GET /notes/123
```

Response:

```json
{
  "message": "Retrieved note with ID: 123"
}
```

### Test server error

```http
GET /test-error
```

Response:

```json
{
  "message": "Simulated server error"
}
```

### Non-existent route

Any route that is not implemented returns:

```json
{
  "message": "Route not found"
}
```

## Branch

The homework is implemented on the `01-express` branch.
