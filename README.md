# WordPeek Dictionary

A clean and modern web application to search for words, explore definitions, and listen to pronunciations. Built with an editorial design focus, offering clarity without the noise.

## Features

* **Smart Search:** Look up any English word to get its definition, part of speech, and usage examples.
* **Audio Pronunciation:** Listen to the correct phonetic pronunciation.
* **Dark and Light Mode:** Switch themes effortlessly for a comfortable reading experience.
* **Search History:** Quickly access recent searches via removable badges.
* **Bookmarks:** Save your favorite words to review them later.
* **Smart Caching:** Uses IndexedDB to cache search results for 7 days, reducing API calls and drastically improving load speed.
* **Deep Linking:** Share your search results easily with URL query parameters (e.g. `?q=ethereal`).

## Tech Stack

* **Framework:** Angular (utilizing modern features like Signals, new Control Flow, and Standalone Components)
* **Styling:** Tailwind CSS
* **Language:** TypeScript
* **State Management:** RxJS (Subjects, Operators) and Angular Signals
* **Storage:** IndexedDB (API response caching) and localStorage (user preferences)
* **Data Source:** Free Dictionary API

## Local Setup

To run the project on your local machine, follow these steps:

```bash
git clone https://github.com/lali1998/wordpeek-dictionary-front-end.git
cd wordpeek-dictionary-front-end
npm install
npm start
```

To build the project for production, run:

```bash
npm run build
```

## Usage

1. Open the application in your browser.
2. Type a word into the search bar and press Enter.
3. Read the definitions and synonyms, or click the play button to hear the pronunciation.
4. Click the "Save" button in the header to bookmark the current word.
5. Click the History icon to view or remove your recent searches.
6. Toggle between Dark and Light mode using the theme button.

## Developer Info

This project is built with clean architecture in mind, following the Single Responsibility Principle:
* **Services:** Logic is separated into specific services (`ThemeService`, `AudioPlayerService`, `DictionaryApiService`).
* **Caching Layer:** Custom IndexedDB implementation ensures the app handles API rate limits gracefully and works fast.
* **Reactivity:** Combines the declarative power of RxJS for HTTP streams with Angular Signals for synchronous UI state.
