# React Tailwind API App

A simple and responsive React application that fetches user data from a public API and displays it in a clean card-based UI using Tailwind CSS.

---

## Overview

This project demonstrates how to build a small React application that:

* Fetches data from a public API
* Displays the data in a responsive UI
* Handles loading and error states
* Uses Tailwind CSS for modern styling

The application retrieves user data from the **JSONPlaceholder API** and renders it as responsive cards.

---

## Features

* Fetch data from a public REST API
* Responsive card layout using Tailwind CSS
* Loading state while fetching data
* Error handling if the API request fails
* Clean and simple UI design
* Built using modern React hooks

---

## Tech Stack

* React
* Vite
* Tailwind CSS
* JavaScript (ES6)
* JSONPlaceholder API

---

## API Used

This project uses the following public API:

```
https://jsonplaceholder.typicode.com/users
```

The API returns mock user data including:

* Name
* Email
* Phone number
* Company name

---

## Project Structure

```
react-tailwind-api-app
│
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
│
└── src
    ├── App.jsx
    ├── main.jsx
    └── index.css
```

---

## Installation

Follow these steps to run the project locally.

### 1. Extract the ZIP file

Unzip the downloaded project folder.

### 2. Open the project

Open the project folder in **VS Code** or your preferred editor.

### 3. Install dependencies

Run the following command in the project directory:

```
npm install
```

### 4. Start the development server

```
npm run dev
```

### 5. Open the application

Visit the following URL in your browser:

```
http://localhost:5173
```

---

## How It Works

1. When the application loads, React's `useEffect` hook triggers an API request.
2. The application fetches user data from the JSONPlaceholder API.
3. While the data is loading, a loading message is displayed.
4. If the request fails, an error message appears.
5. Once data is successfully retrieved, it is displayed as responsive user cards.

---

## UI Design

The interface is built using **Tailwind CSS**, providing:

* Responsive grid layout
* Clean card design
* Hover effects
* Mobile-friendly design

Example layout:

* Mobile → 1 column
* Tablet → 2 columns
* Desktop → 3–4 columns

---

## Learning Outcomes

Through this project, you can learn:

* Fetching data from APIs in React
* Using React hooks (`useState`, `useEffect`)
* Handling loading and error states
* Creating responsive layouts with Tailwind CSS
* Structuring a small React project

---

## Possible Improvements

Future enhancements could include:

* Search functionality
* Pagination
* Skeleton loading UI
* Dark mode support
* API caching
* User profile modal

---

## Author

Built as a practice project to demonstrate React fundamentals, API integration, and responsive UI design.
