Welcome to the Open-Source-Hackfest wiki!

# Bathroom Locator API Documentation

This documentation provides information on how to use the Bathroom Locator API, which allows users to manage information about bathrooms.

## Getting Started

### Prerequisites

Before you can use the API, ensure you have the following:

1. Node.js and npm installed.
2. MongoDB installed and running.

### Installation

1. Clone the repository:

   
   git clone <repository-url>
   

2. Install dependencies:

  
   cd <project-folder>
   npm install
  

3. Start the server:

  
   npm start
 

The server will start on port 3000 by default. You can specify a different port by setting the `PORT` environment variable.

## API Endpoints

### Get Bathrooms

- **Endpoint**: `GET /bathrooms`
- **Description**: Get a list of all bathrooms.
- **Response**:

 
  [
    {
      "building": "Building Name",
      "location": "Location",
      "cleanRating": 4,
      "crowdedRating": 2
    },
    // ... other bathroom objects
  ]


### Create Bathroom

- **Endpoint**: `POST /bathrooms`
- **Description**: Create a new bathroom entry.
- **Request**:

  
  {
    "building": "Building Name",
    "location": "Location",
    "cleanRating": 3,
    "crowdedRating": 1
  }


- **Response**:

 
  {
    "building": "Building Name",
    "location": "Location",
    "cleanRating": 3,
    "crowdedRating": 1,
    "_id": "unique-id"
  }


## Error Handling

- If there's a server error, you'll receive a 500 Internal Server Error response.
- If the data provided in a POST request is invalid, you'll receive a 400 Bad Request response.

## Usage Examples

### Get Bathrooms


curl http://localhost:3000/bathrooms


### Create Bathroom


curl -X POST -H "Content-Type: application/json" -d '{
  "building": "New Building",
  "location": "New Location",
  "cleanRating": 4,
  "crowdedRating": 3
}' http://localhost:3000/bathrooms

