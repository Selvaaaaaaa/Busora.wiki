## Prerequisites

1. Git
2. Node.js and npm
3. Python 3.11+
4. Flutter SDK
5. Optional: Docker Desktop

## Step 1: Clone

Use your repository clone command, then move into the project folder.

## Step 2: Run Backend

1. Open terminal in backend folder.
2. Create virtual environment.
3. Activate virtual environment.
4. Install dependencies from requirements file.
5. Start FastAPI with Uvicorn on port 8000.

Expected local backend URL:
[http://127.0.0.1:8000/](http://127.0.0.1:8000/)

## Step 3: Run Frontend

1. Open terminal in frontend folder.
2. Install npm dependencies.
3. Start development server.

Expected local frontend URL:
[http://localhost:5173/](http://localhost:5173/)

## Step 4: Run Driver App

1. Open terminal in driver_app folder.
2. Get Flutter dependencies.
3. Run app with API base URL dart-define pointing to local backend.

## Step 5: Run User App (Optional)

1. Open terminal in user_app folder.
2. Get Flutter dependencies.
3. Run app for web or emulator with API base URL dart-define.