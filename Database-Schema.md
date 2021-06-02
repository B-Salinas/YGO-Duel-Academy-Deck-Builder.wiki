[[/images/YGO-DA-Deck-Builder.png|YGO DA Deck Builder Database Schema]]

## Users
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
| name            | string        | not null                      |
| email           | string        | not null, unique              |
| hashed_password | string.binary | not null                      |
| dorm_id         | integer       | not null, foreignKey          |
| title_id        | integer       | not null, foreignKey          |
| profile_img     | integer       | not null, foreignKey          |
| created_at      | datetime      | not null                      | 
| updated_at      | datetime      | not null                      |

#### Dorms
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
| name            | string        | not null                      |

The available dorms are:
- Silfer Red Dorm
- Ra Yellow Dorm
- Obelisk Blue Dorm

#### Titles
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
| name            | string        | not null                      |

The available titles are:
- Apprentice Duelist (Default)
- Average Duelist
- Fiery Duelist
- Calm Duelist
- Superior Duelist
- Honored Duelist
- Elite Duelist
- Prince of Games
- King of Games

#### Profile Images
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
| img_url         | string        | not null                      |

The available profile images are:
- Pharaoh (Default)
- Jaden Yuki
- Syrus Truesdale
- Chumley Huffington
- Blair Flannigan
- Bason Misawa
- Alexis Rhodes
- Chazz Princeton
- Zane Truesdale
- Dr. Crowler
- Fonda Fontaine
- Chancellor Sheppard

## Decks
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
|                 |               |                               |
| created_at      | datetime      | not null                      | 
| updated_at      | datetime      | not null                      |

## Monster Cards
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
|                 |               |                               |
| created_at      | datetime      | not null                      | 
| updated_at      | datetime      | not null                      |


## Spell / Trap Cards 
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
|                 |               |                               |
| created_at      | datetime      | not null                      | 
| updated_at      | datetime      | not null                      |