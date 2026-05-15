# MediTrack Backend

A FastAPI-based backend project for managing patient records with complete CRUD operations.

---

## Features

* Create patient records
* View all patients
* View patient by ID
* Update patient details
* Delete patient records
* BMI calculation
* Health verdict generation
* Sorting patients by BMI, height, and weight
* Automatic Swagger API documentation

---

## Tech Stack

* Python
* FastAPI
* Pydantic
* Uvicorn
* JSON File Storage

---

## Project Structure

```bash
meditrack_backend/
│
├── main.py
├── patients.json
├── requirements.txt
├── README.md
└── venv/
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/infinity26062004/meditrack-backend.git
```

### Move to Project Folder

```bash
cd meditrack-backend
```

### Create Virtual Environment

```bash
python -m venv myenv
```

### Activate Virtual Environment

#### Mac/Linux

```bash
source myenv/bin/activate
```

#### Windows

```bash
myenv\Scripts\activate
```

---

## Install Dependencies

```bash
pip install fastapi uvicorn pydantic
```

---

## Run the Application

```bash
uvicorn main:app --reload
```



## API Documentation

### Swagger UI

```bash
http://127.0.0.1:8000/docs
```

### ReDoc

```bash
http://127.0.0.1:8000/redoc
```

---

## API Endpoints

| Method | Endpoint               | Description        |
| ------ | ---------------------- | ------------------ |
| GET    | `/`                    | Welcome route      |
| GET    | `/about`               | About API          |
| GET    | `/view`                | View all patients  |
| GET    | `/view/{patient_id}`   | View patient by ID |
| GET    | `/sort`                | Sort patients      |
| POST   | `/create`              | Create patient     |
| PUT    | `/edit/{patient_id}`   | Update patient     |
| DELETE | `/delete/{patient_id}` | Delete patient     |

---

## Example Patient JSON

```json
{
  "id": "P001",
  "name": "Priya",
  "city": "Nagpur",
  "age": 22,
  "gender": "female",
  "height": 1.65,
  "weight": 55
}
```

---

## BMI Formula

BMI is calculated using:

```text
BMI = weight / (height * height)
```

---

## Git Commands

### Push Changes

```bash
git add .
git commit -m "Updated patient CRUD API"
git push
```

---

## Future Improvements

* MongoDB Integration
* JWT Authentication
* Docker Support
* Unit Testing
* Deployment on AWS/Render

---

## Author

Priya Kriplani


