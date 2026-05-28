# AI Food Recipe App

AI Food Recipe App is a full stack web application that helps users generate food recipes using AI. Users can search recipes, upload food images, view recipe details, and save their favorite recipes.

## Features

* Generate recipes using AI
* Upload food images
* View recipe details
* Save favorite recipes
* Responsive user interface
* Fast and simple navigation

## Tech Stack

### Frontend

* React
* React Router DOM
* Axios
* CSS

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* Groq API
* Multer

## Project Structure

```
Client-files/
  src/
  public/
  dist/

Server-Files/
  routes/
  controllers/
  models/
```

## Installation

### Clone the Repository

```bash
git clone <repository-link>
```

## Frontend Setup

```bash
cd Client-files
npm install
npm run dev
```

## Backend Setup

```bash
cd Server-Files
npm install
npm start
```

## Environment Variables

Create a `.env` file inside the backend folder and add the following:

```env
MONGO_URI=your_mongodb_connection
GROQ_API_KEY=your_groq_api_key
PORT=5000
```

## How It Works

1. User enters ingredients or uploads a food image.
2. The application sends the request to the backend.
3. AI generates a recipe response.
4. Recipe details are displayed to the user.
5. Users can save recipes for later use.

## Future Improvements

* User authentication
* Recipe categories
* Nutrition information
* Dark mode
* Recipe sharing

## Author

Naresh Bondla

## License

This project is developed for learning and portfolio purposes.
