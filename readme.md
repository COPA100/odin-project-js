# Bookcase

A beautiful and intuitive personal library management web application built with vanilla JavaScript and styled with Tailwind CSS. Keep track of your reading collection with an elegant, responsive interface.

![Bookcase Screenshot](./images/bookcase.png)

## Features

- **Book Management**: Add, view, and delete books from your personal library
- **Reading Status**: Track whether you've read each book with visual indicators
- **Local Storage**: Your library persists between sessions using browser local storage
- **Beautiful UI**: Modern, responsive design with smooth animations and gradients
- **Mobile Friendly**: Responsive grid layout that works on all device sizes
- **Interactive Elements**: Hover effects, smooth transitions, and intuitive controls

## How to Use

### Adding a Book
1. Click the **"ADD BOOK"** button at the top of the page
2. Fill in the book details:
   - **Title**: The book's title
   - **Author**: The book's author
   - **Pages**: Number of pages
   - **Read Status**: Check if you've already read the book
3. Click **"Add Book"** to save it to your library

### Managing Your Library
- **Mark as Read/Unread**: Click the status button on any book card
- **Delete Books**: Click the "Delete" button to remove a book from your library
- **View Details**: Each book card displays title, author, page count, and read status

## Technology Stack

- **Frontend**: HTML5, Vanilla JavaScript (ES6+)
- **Styling**: Tailwind CSS v4.1.11
- **Storage**: Browser Local Storage
- **Build Tools**: Tailwind CLI

## Project Structure

```
Bookcase/
├── src/
│   ├── index.html      # Main HTML file
│   ├── app.js          # Core JavaScript functionality
│   ├── input.css       # Tailwind CSS input file
│   └── output.css      # Compiled CSS output
├── package.json        # Project dependencies
└── README.md          # This file
```

### Key Functions
- `addBookToLibrary()`: Creates and stores new books
- `renderLibrary()`: Updates the DOM with current library state
- `toggleReadStatus()`: Switches read/unread status
- `deleteBook()`: Removes books from the library
- Local storage integration for data persistence
