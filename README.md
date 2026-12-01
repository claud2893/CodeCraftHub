# CodeCraftHub

CodeCraftHub is a lightweight REST API for creating and tracking a personalized
learning plan. It was developed as the final project for an IBM Generative AI
course.

The application uses Flask and stores courses in a local JSON file, so it requires
no database setup. It demonstrates REST API design, JSON request and response
handling, input validation, file-based persistence, HTTP status codes, and
clear error responses.

The course dashboard was created using [bolt.new](https://bolt.new) and is served
by the Flask application at `/dashboard`.

## Features

- Create, list, retrieve, update, and delete courses
- View total course counts and counts by status
- Manage courses and view course statistics in the browser dashboard
- Generate course IDs and creation timestamps automatically
- Validate required fields, data types, dates, and course statuses
- Preserve file contents when storage errors occur
- Protect concurrent file reads and writes with a thread lock
- Return consistent JSON errors

## Technology

- Python 3
- Flask 3
- JSON file storage

## Project Structure

```text
.
├── app.py             # Flask application and API routes
├── index.html         # Browser dashboard (created using bolt.new)
├── courses.json       # Course data persisted by the application
├── requirements.txt   # Python dependencies
├── CONTRIBUTING.md    # Contribution guidelines
├── CODE_OF_CONDUCT.md # Community standards
└── LICENSE            # MIT License
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/claud2893/CodeCraftHub.git
cd CodeCraftHub
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

- Linux/macOS: `source .venv/bin/activate`
- Windows PowerShell: `.venv\Scripts\Activate.ps1`

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the API

```bash
python app.py
```

The server is available at `http://127.0.0.1:5000`.

`courses.json` is created automatically if it does not exist.

Open the dashboard at `http://127.0.0.1:5000/dashboard`.

## API

### Welcome

`GET /`

```json
{
  "message": "Welcome to the CodeCraftHub API!",
  "endpoints": {
    "POST   /api/courses": "Add a new course",
    "GET    /api/courses": "Get all courses",
    "GET    /api/courses/stats": "Get course statistics",
    "GET    /api/courses/<id>": "Get a specific course",
    "PUT    /api/courses/<id>": "Update a course",
    "DELETE /api/courses/<id>": "Delete a course"
  }
}
```

### Course object

```json
{
  "id": 1,
  "name": "Flask Fundamentals",
  "description": "Learn routing and JSON",
  "target_date": "2025-03-31",
  "status": "Not Started",
  "created_at": "2025-01-15T10:30:00"
}
```

Valid statuses are `Not Started`, `In Progress`, and `Completed`.

### Create a course

`POST /api/courses`

```bash
curl -X POST http://127.0.0.1:5000/api/courses \
  -H "Content-Type: application/json" \
  -d '{"name":"Flask Fundamentals","description":"Learn routing and JSON","target_date":"2025-03-31","status":"Not Started"}'
```

Returns `201 Created`. The `name`, `description`, `target_date`, and `status`
fields are required for create and update operations.

### Get all courses

`GET /api/courses`

```bash
curl http://127.0.0.1:5000/api/courses
```

Returns `200 OK`.

### Get course statistics

`GET /api/courses/stats`

```bash
curl http://127.0.0.1:5000/api/courses/stats
```

Returns `200 OK` with the total number of courses and a count for each status:

```json
{
  "total_courses": 3,
  "status_counts": {
    "Not Started": 1,
    "In Progress": 1,
    "Completed": 1
  }
}
```

### Get one course

`GET /api/courses/<id>`

```bash
curl http://127.0.0.1:5000/api/courses/1
```

Returns `200 OK`, or `404 Not Found` when the course does not exist.

### Update a course

`PUT /api/courses/<id>`

```bash
curl -X PUT http://127.0.0.1:5000/api/courses/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Flask Fundamentals","description":"Learn routing and JSON","target_date":"2025-04-15","status":"In Progress"}'
```

PUT replaces the editable course fields, so all required fields must be included.
The `id` and `created_at` values remain unchanged. Returns `200 OK`.

### Delete a course

`DELETE /api/courses/<id>`

```bash
curl -X DELETE http://127.0.0.1:5000/api/courses/1
```

Returns `200 OK` with the deleted course.

## Tests

Start the application before running these tests:

```bash
python app.py
```

### Happy-path tests

#### Create

```bash
curl -X POST http://127.0.0.1:5000/api/courses \
  -H "Content-Type: application/json" \
  -d '{"name":"Flask Fundamentals","description":"Learn routing and JSON","target_date":"2025-03-31","status":"Not Started"}'
```

Returns `201` and includes the generated `id` and `created_at` fields.

#### Get all and get one

```bash
curl http://127.0.0.1:5000/api/courses
curl http://127.0.0.1:5000/api/courses/1
```

#### Update

```bash
curl -X PUT http://127.0.0.1:5000/api/courses/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Flask Fundamentals","description":"Learn routing and JSON","target_date":"2025-04-15","status":"In Progress"}'
```

All fields are required for a PUT request.

#### Delete

```bash
curl -X DELETE http://127.0.0.1:5000/api/courses/1
```

### Error-handling tests

#### Missing fields

```bash
curl -X POST http://127.0.0.1:5000/api/courses \
  -H "Content-Type: application/json" \
  -d '{"name":"Docker"}'
```

Returns `400 Bad Request`.

#### Invalid status and bad date

```bash
curl -X POST http://127.0.0.1:5000/api/courses \
  -H "Content-Type: application/json" \
  -d '{"name":"Docker","description":"Containers","target_date":"31-12-2025","status":"Done"}'
```

Both errors are reported:

```json
{
  "error": "Validation failed",
  "details": [
    "'target_date' must use the format YYYY-MM-DD",
    "Invalid status 'Done'. Must be one of: Not Started, In Progress, Completed"
  ]
}
```

#### Not found

```bash
curl http://127.0.0.1:5000/api/courses/999
```

Returns `404 Not Found`.

#### File storage error

Put invalid text such as `{oops` in `courses.json`, then call:

```bash
curl http://127.0.0.1:5000/api/courses
```

This should return `500 Internal Server Error` with a clear storage message.
The invalid file contents remain untouched.

> Windows users can run these requests in Postman or Thunder Client. In
> Command Prompt, escape JSON quotes, for example:
> `-d "{\"name\":\"Docker\"}"`.

## Production Note

The included server command enables Flask debug mode for convenient development.
Debug mode must not be used in a production deployment.

## Contributing

Contributions, bug reports, bug fixes, documentation improvements,
enhancements, and ideas are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before contributing.

## License

This project is available under the [MIT License](LICENSE).
