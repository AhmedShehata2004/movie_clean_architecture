# 🎬 Movie App

A Flutter movie discovery app built with **Clean Architecture**, **BLoC**, and **The Movie Database (TMDB) API**.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![BLoC](https://img.shields.io/badge/State%20Management-BLoC-8E44AD?style=flat-square)
![TMDB](https://img.shields.io/badge/API-TMDB-01B4E4?style=flat-square&logo=themoviedatabase&logoColor=white)

---

## ✨ Features

- **Now Playing:** Swipeable banner slider showing movies currently in theaters.
- **Popular & Top Rated:** Horizontal movie lists on the Home screen with dedicated full-list pages (`See More`).
- **Movie Details:** Collapsible backdrop header with title, release date, rating, runtime, overview, and genres.
- **Recommendations:** "More Like This" grid of related movies on each movie details page.

---

## 📱 Screenshots

| Home | Popular Movies | Top Rated Movies | Movie Details |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/movie_home_page.png" width="200" alt="Home Screen" /> | <img src="docs/screenshots/popular_movie_page.png" width="200" alt="Popular Movies" /> | <img src="docs/screenshots/top_rated_movie_page.png" width="200" alt="Top Rated Movies" /> | <img src="docs/screenshots/movie_details_page.png" width="200" alt="Movie Details" /> |

---

## 🏗️ Architecture & Tech Stack

Structured with **Clean Architecture** separating **Data**, **Domain**, and **Presentation** layers:

- **State Management:** `flutter_bloc` & `bloc` (with `buildWhen` to avoid unnecessary rebuilds)
- **Dependency Injection:** `get_it`
- **Networking:** `dio` (TMDB v3 REST API)
- **Error Handling & Equality:** `dartz` (`Either<Failure, T>`) & `equatable`

```text
lib/
├── core/                  # Error handling, GetIt service locator, BaseUsecase, utils
├── features/
│   └── movies/
│       ├── data/          # TMDB remote data source, models, repository implementation
│       ├── domain/        # Entities, repository contract, use cases
│       └── presentation/  # BLoCs, screens, reusable widgets
└── main.dart
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/AhmedShehata2004/movie_clean_architecture.git
cd movie_clean_architecture
flutter pub get
flutter run
```

---

## 👤 Author

**Ahmed Shehata** — [@AhmedShehata2004](https://github.com/AhmedShehata2004)
