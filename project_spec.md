# **FootballDex**

## Table of Contents

1. [App Overview](#app-overview)
1. [Product Spec](#product-spec)
1. [Wireframes](#wireframes)
1. [Build Notes](#build-notes)

## App Overview

### Description

FootballDex is a mobile soccer encyclopedia that allows fans to discover clubs, browse leagues, search for teams, learn about club history and stadiums, and save their favorite clubs in one place.

### App Evaluation

- **Category:** Sports / Education / Reference
- **Mobile:** A portable reference with touch navigation, searchable lists, and locally saved favorites.
- **Story:** Soccer fans can quickly learn about unfamiliar clubs without searching multiple websites.
- **Market:** Casual and dedicated soccer fans, including people learning about international leagues.
- **Habit:** Users can revisit the app when discovering a new club, watching a match, or exploring a league.
- **Scope:** Start with club discovery, league selection, club details, and favorites. Player profiles and standings are optional extensions.

## Product Spec

### 1. User Features (Required and Optional)

Required Features:

- [ ] User can browse a scrollable RecyclerView of clubs with name, league/country, and crest when available.
- [ ] User can search loaded clubs by name.
- [ ] User can select a supported league and view its clubs.
- [ ] User can tap a club to view its name, country, league, stadium, founding year, and crest when available.
- [ ] User can add and remove favorite clubs and revisit them after restarting the app.
- [ ] App retrieves club data over the Internet and uses consistent custom styling throughout.
- [ ] App displays loading, empty, and network error states.

Stretch Features:

- [ ] Player profiles and squad lists.
- [ ] League standings and recent match results.
- [ ] Club comparison and expanded league coverage.

### 2. Chosen API(s)

- **TheSportsDB — `GET https://www.thesportsdb.com/api/v1/json/123/search_all_teams.php?l=English%20Premier%20League`**
  - Retrieve club directory data and populate the RecyclerView.
  - Load clubs for the selected league; filter the loaded list locally when the user types a search query.
  - Use returned club details and crest URLs where available.
- **TheSportsDB — `GET https://www.thesportsdb.com/api/v1/json/123/lookupteam.php?id=133604`**
  - Retrieve additional club information by ID when needed. The example ID is for Arsenal.
  - Club profiles can also use data already returned by the league endpoint.

[API documentation](https://www.thesportsdb.com/docs/api). The public development key and available league coverage must be tested before implementation; free-tier restrictions may apply. Start with the English Premier League and expand to other supported leagues after verification. Favorites and search filtering are local and require no additional API endpoint.

### 3. User Interaction

Required Feature

- **Open the app**
  - => Load and display clubs in the default league using a RecyclerView.
- **Type a club name into the search field**
  - => Filter the currently loaded club list; show an empty state if there are no matches.
- **Tap Select League and choose a league**
  - => Return to the directory and load clubs from that league.
- **Tap a club card**
  - => Navigate to the club details screen.
- **Tap Add to Favorites / Remove from Favorites**
  - => Update the locally stored favorites list and button state.
- **Tap the Favorites navigation item**
  - => Display saved clubs; tapping a saved club opens its profile.
- **Tap Home or Back**
  - => Return to the previous screen or club directory.
- **Tap Retry after a network error**
  - => Attempt the request again.

## Wireframes

Low-fidelity screen sketches (illustrative content, not live data).

<img src="wireframes/overview.png" width="800" alt="Four FootballDex wireframes: club directory, club details, league selection, and favorites">

### [BONUS] Digital Wireframes & Mockups

The individual low-fidelity digital sketches are available here: [Home](wireframes/home.png), [Club Details](wireframes/club_details.png), [Leagues](wireframes/leagues.png), [Favorites](wireframes/favorites.png).

### [BONUS] Interactive Prototype

Not included in Milestone 1.

## Build Notes

Milestone 1 focuses on planning and screen design. For Milestone 2, implement the app in Android Studio using Kotlin, AsyncHttpClient, RecyclerView, and a custom green, white, and gold theme. Store favorite clubs locally using SharedPreferences or another suitable local storage mechanism. Handle missing API fields gracefully. Verify API access and league coverage before implementation.

For Milestone 2, include **2+ Videos/GIFs** of the build process here.

## License

Copyright 2026 [Team member names]

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
