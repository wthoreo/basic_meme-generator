# Meme Generator

A simple meme generator built with **React** that lets users generate random meme templates and customize them with their own top and bottom text.

## Features

- Fetches meme templates from the Imgflip API.
- Displays a random meme image with each button click.
- Edit the top and bottom text in real time.
- Built using React functional components and Hooks (`useState` and `useEffect`).

## Technologies Used

- React
- JavaScript (ES6+)
- CSS
- Vite
- Imgflip API

## Installation

1. Clone the repository:

```bash
git clone https://github.com/wthoreo/basic_meme-generator.git
```

2. Navigate to the project folder:

```bash
cd basic_meme-generator
```

3. Install dependencies:

```bash
npm install
```

4. Start the development server:

```bash
npm run dev
```

Open the URL shown in the terminal (usually `http://localhost:5173`) to view the application.

## How It Works

- On the initial render, the app fetches a list of meme templates from the Imgflip API.
- Clicking **"Get a new meme image"** randomly selects one of the fetched templates.
- Users can edit the top and bottom captions using the input fields.
- The meme preview updates instantly as the text changes.

## Learning Objectives

This project demonstrates:

- React functional components
- State management with `useState`
- Side effects using `useEffect`
- Handling user input with controlled components
- Fetching data from an external API
- Updating state immutably

## API

This project uses the free Imgflip API:

https://api.imgflip.com/get_memes

## Future Improvements

- Download generated memes.
- Add text styling options (font, size, color).
- Search memes by name.
- Save favorite memes.
- Add loading and error states for API requests.

## License

This project is licensed under the MIT License.