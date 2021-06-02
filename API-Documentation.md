# API Routes
This web app allows the following API routes to dynamically update the page to create a single-page app-like feel for specific features for the user. 

## Session
### `api/auth/contine`
- **POST** - Creates an existing duelist's session

### `api/auth/save-and-quit`
- **DELETE** - Deletes an existing duelist's session

### `api/auth/new-game`
- **POST** - Creates a new duelist's session.


## Duelists
### `api/duelist`
- **POST** - Creates a duelist

### `api/duelist/:id`
- **GET** - Retrieves a duelist's profile
- **PATCH** - Updates a duelist's profile details
- **DELETE** - Deletes a duelist's profile

### `api/duelist/:id/deck`
- **GET** - Retrieves all decks a duelist has created

### `api/duelist/:id/deck/:id`
- **GET** - Retrieves a duelist's deck
- **PATCH** - Updates a duelist's deck details
- **DELETE** - Deletes a duelist's deck

### `api/duelist/:id/card`
- **GET** - Retrieves all cards in a duelist's trunk

### `api/duelist/:id/card/:id`
- **GET** - Retrieves a duelist's card
- **DELETE** - Deletes a duelist's card

## Store
### `api/store/packs`
- **GET** - Retrieves all packs of cards

### `api/store/packs/:id`
- **GET** - Retrieves a specific pack of cards
