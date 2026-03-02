# oddball-code-challenge-repo-1772479500929-sampson-test

# Coding Challenge

## Problem Description
Bryce, this coding challenge is designed for the test position you are applying for. The challenge is intended to assess your skills at a senior level. You will be tasked with setting up a FHIR server, populating it with data, and creating a Node/Express REST API along with a React front end.

## Requirements
1. Start a FHIR server using Docker.
2. Populate the FHIR server with sample patient data.
3. Create a Node/Express REST API that interacts with the FHIR server.
4. Develop a simple React front end that consumes the REST API and displays patient information.
5. Ensure the application is functional and can retrieve data from the FHIR server.

## Technical Specifications  
- Use Docker to run the FHIR server.
- The REST API should be built using Node.js and Express.
- The front end should be developed using React.
- You are allowed to use any libraries or frameworks you see fit.
- The entire setup should be completable within 90 minutes.

## Starter Files

### File 1: `docker-compose.yml`
```yaml
version: '3.8'
services:
  fhir:
    image: hapi.fhir
    ports:
      - "8080:8080"
    environment:
      - FHIR_DB=memory
      - FHIR_PORT=8080
```

### File 2: `server.js`  
```javascript
const express = require('express');
const axios = require('axios');

const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());

app.get('/patients', async (req, res) => {
    try {
        const response = await axios.get('http://localhost:8080/fhir/Patient');
        res.json(response.data);
    } catch (error) {
        res.status(500).json({ message: 'Error fetching patients.' });
    }
});

app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
});
```

### File 3: `App.js`
```javascript
import React, { useEffect, useState } from 'react';

function App() {
    const [patients, setPatients] = useState([]);

    useEffect(() => {
        fetch('/patients')
            .then(response => response.json())
            .then(data => setPatients(data.entry));
    }, []);

    return (
        <div>
            <h1>Patients</h1>
            <ul>
                {patients.map(patient => (
                    <li key={patient.resource.id}>{patient.resource.name[0].name}</li>
                ))}
            </ul>
        </div>
    );
}

export default App;
```

## Sample Data (if applicable)
You can use the following sample patient data to populate the FHIR server:
```json
{
    "resourceType": "Patient",
    "id": "example",
    "name": [
        {
            "use": "official",
            "family": "Doe",
            "given": ["John"]
        }
    ],
    "gender": "male",
    "birthDate": "1980-01-01"
}
```

## Evaluation Criteria
1. Correctness: The application should function as intended, fetching and displaying patient data.
2. Code Quality: The code should be clean, maintainable, and follow best practices.
3. Completeness: All requirements should be met within the allotted time.

## Submission Instructions
Please submit your completed project as a ZIP file containing all the necessary files. Ensure that the Docker setup works and the REST API is functional. Include instructions on how to run your application.