# 📚 Novel Library App — Flutter

A dark-themed novel reading app inspired by manga/manhwa library apps, featuring 22 well-known novels.

## Features
- 🌙 Dark theme with amber accents
- 📖 22 famous novels across Fantasy, Sci-Fi, Romance, Dystopian, and more
- 🗂️ Genre filter tabs
- ⭐ Top Rated ranking list
- 🔍 Full search (title, author, genre, tags)
- 📑 Novel detail page with synopsis, stats, chapter list
- 🔖 Bookmark toggle (UI)
- 3-tab bottom navigation

## Setup

### Requirements
- Flutter SDK ≥ 3.0.0
- Dart ≥ 3.0.0

### Install & Run
```bash
cd novels_app
flutter pub get
flutter run
```

### Run on specific platform
```bash
flutter run -d android   # Android
flutter run -d ios       # iOS
flutter run -d chrome    # Web
```

## Project Structure
```
lib/
├── main.dart                    # App entry point
├── models/
│   └── novel.dart               # Novel data model
├── data/
│   └── novels_data.dart         # 22 hardcoded novels + genres list
├── screens/
│   ├── home_screen.dart         # Main grid + top rated + bookmarks
│   ├── novel_detail_screen.dart # Full detail view
│   └── search_screen.dart       # Live search
└── widgets/
    └── novel_card.dart          # Grid card with cover, rating, chapter
```

## Novels Included
| # | Title | Author | Genre |
|---|-------|--------|-------|
| 1 | The Lord of the Rings | J.R.R. Tolkien | Fantasy |
| 2 | Harry Potter | J.K. Rowling | Fantasy |
| 3 | Dune | Frank Herbert | Sci-Fi |
| 4 | 1984 | George Orwell | Dystopian |
| 5 | The Name of the Wind | Patrick Rothfuss | Fantasy |
| 6 | A Game of Thrones | George R.R. Martin | Fantasy |
| 7 | The Hitchhiker's Guide | Douglas Adams | Sci-Fi |
| 8 | Mistborn | Brandon Sanderson | Fantasy |
| 9 | Foundation | Isaac Asimov | Sci-Fi |
| 10 | The Way of Kings | Brandon Sanderson | Fantasy |
| 11 | Ender's Game | Orson Scott Card | Sci-Fi |
| 12 | Pride and Prejudice | Jane Austen | Romance |
| 13 | Brave New World | Aldous Huxley | Dystopian |
| 14 | The Stormlight Archive | Brandon Sanderson | Fantasy |
| 15 | The Count of Monte Cristo | Alexandre Dumas | Adventure |
| 16 | Neuromancer | William Gibson | Sci-Fi |
| 17 | The Lies of Locke Lamora | Scott Lynch | Fantasy |
| 18 | Wheel of Time | Robert Jordan | Fantasy |
| 19 | Shogun | James Clavell | Historical |
| 20 | The Kingkiller Chronicle | Patrick Rothfuss | Fantasy |
| 21 | Hyperion | Dan Simmons | Sci-Fi |
| 22 | The First Law | Joe Abercrombie | Fantasy |
