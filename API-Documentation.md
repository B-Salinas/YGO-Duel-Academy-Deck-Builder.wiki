# API Routes
This web app allows the following API routes to dynamically update the page to create a single-page app-like feel for specific features for the user. 

## Session
### `api/auth/login`
- **POST** - Creates an existing duelist's session

### `api/auth/logout`
- **DELETE** - Deletes an existing duelist's session

### `api/auth/sign-up`
- **POST** - Creates a new duelist's session.


## Duelists
### `api/duelists`
- **POST** - Creates a duelist

### `api/duelists/:id`
- **GET** - Retrieves a duelist's profile
- **PATCH** - Updates a duelist's profile details
- **DELETE** - Deletes a duelist's profile

### `api/duelists/:id/decks`
- **GET** - Retrieves all decks a duelist has created

### `api/duelists/:id/decks/:id`
- **GET** - Retrieves a duelist's deck
- **PATCH** - Updates a duelist's deck details
- **DELETE** - Deletes a duelist's deck

<!-- I think how I think about the trunk is wrong -->
### `api/duelists/:id/cards`
- **GET** - Retrieves all cards in a duelist's trunk

### `api/duelists/:id/cards/:id`
- **GET** - Retrieves a duelist's card
- **DELETE** - Deletes a duelist's card


<!-- I don't even know how to begin thinking about the store -->
## Store
### `api/store/packs`
- **GET** - Retrieves all packs of cards

### `api/store/packs/:id`
- **GET** - Retrieves a specific pack of cards
