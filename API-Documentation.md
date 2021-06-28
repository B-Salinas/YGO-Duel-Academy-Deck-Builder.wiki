# API Routes
This web app allows the following API routes to dynamically update the page to create a single-page app-like feel for specific features for the user. 

## Session
### `api/auth/login`
- **POST** - Creates an existing duelist's session

### `api/auth/logout`
- **DELETE** - Deletes an existing duelist's session

### `api/auth/sign-up`
- **POST** - Creates a new duelist's session.


## Users
### `api/users`
- **POST** - Creates a duelist

### `api/users/:id`
- **GET** - Retrieves a duelist's profile
- **PATCH** - Updates a duelist's profile details
- **DELETE** - Deletes a duelist's profile

<!-- User's Decks -->
### `api/users/:id/decks`
- **GET** - Retrieves all decks a duelist owns
- **POST** - Creates a new deck for a duelist

### `api/users/:id/decks/:id`
- **GET** - Retrieves a duelist's deck
- **PATCH** - Updates a duelist's deck details
- **DELETE** - Deletes a duelist's deck

<!-- User's Trunk -->
### `api/users/:id/cards`
- **GET** - Retrieves all cards in a duelist's trunk

### `api/users/:id/cards/:id`
- **GET** - Retrieves a duelist's individual card
- **DELETE** - Deletes a duelist's individual card


## Store
### `api/store/packs`
- **GET** - Retrieves all packs of cards

### `api/store/packs/:id`
- **GET** - Retrieves a specific pack of cards (a random selection of cards)
