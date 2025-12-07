# File Metadata Microservice

## Overview
This is a File Metadata Microservice project from freeCodeCamp. It's a Node.js/Express application that allows users to upload files and receive metadata information about them (file name, type, and size).

## Project Architecture

### Technology Stack
- **Backend**: Node.js with Express.js
- **Frontend**: Static HTML with CSS
- **Dependencies**: 
  - express: Web framework
  - cors: Cross-Origin Resource Sharing middleware
  - dotenv: Environment variable management

### Project Structure
```
├── index.js           # Main Express application server
├── package.json       # Node.js dependencies and scripts
├── views/
│   └── index.html     # Frontend HTML interface
├── public/
│   └── style.css      # CSS styling
├── sample.env         # Sample environment configuration
└── README.md          # Project documentation
```

## Configuration

### Environment Variables
- `PORT`: Server port (set to 5000 for Replit environment)

### Replit Setup
The application has been configured for the Replit environment:
- Server binds to `0.0.0.0:5000` (required for Replit's proxy)
- PORT environment variable set to 5000
- Workflow configured to run `npm start`

## Running the Application

### Development
The application runs automatically via the configured workflow:
```bash
npm start
```

The server will start on port 5000 and be accessible through Replit's web preview.

### Deployment
Deployment is configured as an autoscale service that runs `npm start`.

## API Endpoints

### GET /
Returns the main HTML interface for file upload.

### POST /api/fileanalyse
(To be implemented)
Accepts file uploads and returns metadata:
- File name
- File type (MIME type)
- File size in bytes

## Recent Changes
- **December 7, 2025**: Initial Replit environment setup
  - Updated server to bind to 0.0.0.0:5000
  - Configured PORT environment variable
  - Set up workflow for automatic server start
  - Configured deployment settings

## Next Steps
The `/api/fileanalyse` endpoint needs to be implemented to handle file uploads and return metadata. This would typically use the `multer` middleware for handling multipart/form-data.
