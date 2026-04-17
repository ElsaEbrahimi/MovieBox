# Movie Diary

A web application for discovering movies, managing personal favorites, and writing reflective notes about the films you watch.

## Overview

Movie Diary solves the problem of keeping track of movies you want to remember with personal thoughts. Instead of just bookmarking titles, you can maintain a personal journal of favorite films, attach notes and reflections to each one, and revisit your thoughts whenever you want.

The app integrates with TMDB (The Movie Database) to provide real movie data and lets you search across thousands of titles instantly.

## Features

- **Browse Popular Movies** - Displays the 25 most popular films updated daily from TMDB
- **Search Movies** - Full-text search across the entire TMDB database with live results in a modal
- **Manage Favorites** - Add or remove movies to/from your personal collection with instant visual feedback
- **Write Notes** - Attach personal reflections and notes to each favorite movie
- **Journal View** - Dedicated page to view all your favorite movies and notes in one place
- **Persistent Storage** - All favorites and notes are saved locally in the browser via localStorage
- **Responsive Design** - Fully mobile-responsive with adaptive icon sizes for different screen sizes
- **Smooth Animations** - Bounce effects on favorites, fade-in animations, and smooth transitions

## Tech Stack

**Frontend**

- JavaScript (ES6+ modules)
- Vanilla DOM API

**Styling**

- Tailwind CSS 4.1
- Custom CSS variables for theming
- CSS animations and transitions

**Tooling**

- Vite 7.2 (development server and build tool)
- Prettier (code formatting)

**API Integration**

- TMDB API (v3) with Bearer token authentication

**Storage**

- Browser localStorage for persistence

## Architecture

The project follows a modular design with clear separation of concerns:

**Core Service Layer** (`src/modules/`)

- `MovieApp.js` - Main application class handling movie fetching and display
- `FetchSearch.js` - TMDB API service for search queries with authentication
- `config.js` - API credentials and constants

**UI Components**

- `UIDialog.js` - Reusable modal dialog component
- `UISearch.js` - Search results display (extends UIDialog)
- `UINotes.js` - Note creation and management interface

**Feature Modules**

- `favourites.js` - Utility functions for managing favorite movies in localStorage
- `moviecards.js` - Movie card styling and icon interaction handlers
- `journalView.js` - Renders the journal page with all saved favorites
- `search.js` - Search form handling and submission logic

**UI Components**

- `loadHeader.js` - Dynamic header loading
- `loadFooter.js` - Dynamic footer loading
- `mobilemenue.js` - Mobile menu interactions

**Entry Points**

- `main.js` - Main application entry point (home page)
- `journal.js` - Journal page entry point

## Key Highlights

**Clean Code Organization**

- Single responsibility principle applied throughout
- Private class methods (using `#`) for encapsulation
- Utility functions grouped by feature
- Well-documented code with JSDoc comments

**API Handling**

- Dedicated service class for all API interactions
- Bearer token authentication for enhanced TMDB API access
- Error handling with user-friendly messages
- URL encoding for search queries

**State Management**

- Lightweight localStorage-based persistence
- Direct data flow without complex state managers
- Efficient favorites lookup with array methods

**Responsive Design**

- Mobile-first approach using Tailwind's responsive prefixes
- Dynamic icon sizing that adapts to 3 breakpoints
- Responsive layout from single column to multi-column grids
- Touch-friendly modal interactions

**User Experience**

- Bounce animation on favorite button clicks
- Fade-in animations for empty states
- Backdrop blur effect on modals
- Smooth hover transitions on cards
- Visual feedback for saved notes

## Getting Started

### Prerequisites

- Node.js 16+ and pnpm (or npm/yarn)

### Installation

```bash
# Install dependencies
pnpm install
```

### Development

```bash
# Start development server
pnpm run dev
```

The app will open at `http://localhost:5173` with hot module reloading.

### Production Build

```bash
# Build for production
pnpm run build

# Preview production build locally
pnpm run preview
```

## Folder Structure

```
src/
├── main.js                 # Home page entry point
├── journal.js              # Journal page entry point
├── style.css               # Global styles with Tailwind & custom variables
├── modules/                # Feature modules
│   ├── movieApp.js         # Main application logic
│   ├── FetchSearch.js      # TMDB API service
│   ├── search.js           # Search form handling
│   ├── UIDialog.js         # Modal component
│   ├── UISearch.js         # Search results UI
│   ├── UINotes.js          # Notes management UI
│   ├── favourites.js       # Favorites persistence layer
│   ├── journalView.js      # Journal page renderer
│   ├── moviecards.js       # Card styling & interactions
│   ├── loadHeader.js       # Header component loader
│   ├── loadFooter.js       # Footer component loader
│   ├── mobilemenue.js      # Mobile menu handler
│   └── config.js           # API credentials
├── assets/                 # Images and static files
└── index.html              # Home page
journal.html                # Journal page
```

Both `index.html` and `journal.html` are separate entry points configured in Vite, creating a simple multi-page structure.

## Future Improvements

- Add movie filtering by genre, release year, and rating
- Implement sorting options for the journal (by date added, rating, etc.)
- Add ability to export favorites and notes
- User authentication to sync data across devices
- Movie details page with full cast, ratings, and trailers
- Integration with IMDb ratings alongside TMDB
- Ability to organize movies into custom collections

## Authors

Elsa,
Jan,
Monica
