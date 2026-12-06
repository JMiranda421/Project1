# FootballDex — Brainstorming

## Activity 1: App Ideas

| Idea | Purpose | API candidate | Main interactions | Feasibility |
| --- | --- | --- | --- | --- |
| FootballDex | Explore soccer clubs and leagues | TheSportsDB | Search, browse, favorite | High, subject to API access |
| WeatherTrack | Explore weather by city | OpenWeather | Search, select, save locations | Medium |
| MovieFinder | Discover movies | TMDB | Search, browse, watchlist | Medium |
| MealMatch | Find recipes | TheMealDB | Search ingredients, view recipes, favorite | Medium |
| BookFinder | Discover books | Open Library | Search, view details, reading list | Medium |

## Selected Idea

**FootballDex** — a soccer encyclopedia inspired by the list-and-detail approach of a Pokémon encyclopedia.

The idea is suitable because it combines API data, RecyclerView lists, a custom theme, and several meaningful user interactions without requiring accounts or a custom server. The user can explore clubs rather than Pokémon and save clubs that interest them.

## Minimum Viable Product

Club directory, search within the selected league, league selection, club profiles, and locally saved favorites. Start with a verified league and add others based on API access.

## Risks and Solutions

- API restrictions: verify public key and endpoints early; use local filtering instead of premium search.
- Missing club information: show a placeholder or “Not available.”
- Limited development time: prioritize core club features over players and scores.
- Network failures: display an error and retry action.

## Proposed Next Steps

Confirm scope with the team, test API responses, implement the directory and details, add favorites and custom styling, then record a demo.
