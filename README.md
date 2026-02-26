# 🎬 CineTrack

A React Native (Expo) application for discovering and tracking movies, powered by an embedded AI recommendation system.

## Documentation

Interactive documentation with UI mockups is available on GitHub Pages:

### [View mockups and roadmap](https://othila-academy.github.io/expo-start-project-cinetrack/)

## Main Features

- Home — Discover trending and popular movies  
- Search — Quickly find any movie  
- Favorites — Manage your personalized watchlist  
- Details — View synopsis, ratings, and key information  
- CineBot — Get personalized AI-powered recommendations  

## Tech Stack

- React Native 0.81.5 + Expo 54  
- Expo Router for navigation  
- Context API + AsyncStorage for state management and persistence  
- AI API for smart recommendations  

## Development

### Installation

```bash
npm install
```

### Run the app

```bash
npm start
```

Options :
- `npm run android` — Run on Android
- `npm run ios` — Run on iOS  
- `npm run web` — Run in the browser

## Roadmap

Development follows a structured 3-day schedule:

- **Day 1** — Home screen, movie details, basic favorites

- **Day 2** — Search feature, persistence, refined UX

- **Day 3** — CineBot, AI API integration, streaming

Voir la [**documentation complète**](./docs/README.md) pour plus de détails.

## Project Structure

```
cinetrack/
├── App.js              # Main component
├── app.json            # Expo configuration
├── index.js            # Entry point
├── docs/
│   ├── index.html      # Interactive GitHub Pages mockups
│   └── README.md       # Documentation
└── assets/             # Images and resources
```

## License

Student project — L3 React Native, University

---

**Tip** — Start by exploring the [**interactive mockups**](https://othila-academy.github.io/expo-start-project-cinetrack/) to better understand the architecture and UX.
