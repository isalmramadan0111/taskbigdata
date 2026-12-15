# taskbigdata

Simple MongoDB CRUD example using Node.js + Mongoose.

## Requirements
- [Node.js](https://nodejs.org/) (v18+ recommended)
- [MongoDB](https://www.mongodb.com/try/download/community) running locally

## Setup & Run
1. Clone the repo:
   ```bash
   git clone https://github.com/isalmramadan0111/taskbigdata.git
   cd taskbigdata
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Make sure MongoDB is running locally (default: `mongodb://127.0.0.1:27017`).

4. Run the script:
   ```bash
   npm start
   ```
   or
   ```bash
   node EslamAhmed.js
   ```

## What it does
Connects to a local MongoDB database (`schoolDB`) and demonstrates:
- **Create** a student document
- **Read** all students
- **Update** the created student
- **Delete** the created student

Then it disconnects from MongoDB.
