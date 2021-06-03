[[/images/YGO-DA-Deck-Builder.png|YGO DA Deck Builder Database Schema]]

# `Users`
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

- A `user` **.hasMany** `decks`
- A `user` **.hasMany** `monster_cards`
- A `user` **.hasMany** `spell_trap_cards`
- FOREIGN KEY `dorm_id` REFERENCES `Dorms(id)`
- FOREIGN KEY `title_id` REFERENCES `Titles(id)`
- FOREIGN KEY `profile_img` REFERENCES `Profile Images(id)`

<details>
  <summary> <code> Dorms </code> </summary>

| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
| name            | string        | not null                      |
| created_at      | datetime      | not null                      | 
| updated_at      | datetime      | not null                      |

> The available dorms are:
> - Silfer Red Dorm
> - Ra Yellow Dorm
> - Obelisk Blue Dorm

</details>



<details>
  <summary> <code> Titles </code> </summary>

| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
| name            | string        | not null                      |
| created_at      | datetime      | not null                      | 
| updated_at      | datetime      | not null                      |

> The available titles are:
> - Apprentice Duelist (Default)
> - Average Duelist
> - Fiery Duelist
> - Calm Duelist
> - Superior Duelist
> - Honored Duelist
> - Elite Duelist
> - Prince of Games
> - King of Games

</details>



<details>
  <summary> <code> Profile Images </code> </summary>

| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
| img_url         | string        | not null                      |
| created_at      | datetime      | not null                      | 
| updated_at      | datetime      | not null                      |

> The available profile images are:
> - Pharaoh (Default)
> - Jaden Yuki
> - Syrus Truesdale
> - Chumley Huffington
> - Bason Misawa
> - Alexis Rhodes
> - Chazz Princeton
> - Zane Truesdale

</details>


# `Decks`
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
| name            | string        | not null                      |
| user_id         | integer       | not null, foreignKey          |
| created_at      | datetime      | not null                      | 
| updated_at      | datetime      | not null                      |

- A `deck` **.belongsTo** a `user`
- A `deck` **.hasMany** `monster_cards`
- A `deck` **.hasMany** `spell_trap_cards`
- FOREIGN KEY `user_id` REFERENCES `Users(id)`

# `Monster Cards`
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
| user_id         | integer       | not null, foreignKey          |
| deck_id         | integer       | foriegnKey                    |
| card_id         | integer       | not null                      |
| name            | string        | not null                      |
| type            | integer       | not null, foreignKey          |
| desc            | text          | not null                      |
| atk             | integer       | not null                      |
| def             | integer       | not null                      |
| level           | integer       | not null                      |
| race            | integer       | not null, foreignKey          |
| attribute       | integer       | not null, foreignKey          |
| img_url         | string        | not null                      |
| img_url_small   | string        | not null                      |
| created_at      | datetime      | not null                      | 
| updated_at      | datetime      | not null                      |

- A `monster_card` **.belongsTo** a `user`
- A `monster_card` **.belongsTo** a `deck`
- FOREIGN KEY `user_id` REFERENCES `Users(id)`
- FOREIGN KEY `deck_id` REFERENCES `Decks(id)`
- FOREIGN KEY `type` REFERENCES `Monster Card Types(id)`
- FOREIGN KEY `race` REFERENCES `Monster Card Races(id)`
- FOREIGN KEY `attributes` REFERENCES `Monster Card Attributes(id)`


<details>
    <summary> <code> Monster Card Types <code> </summary>

    | **Column Name** | **Data Type** | **Details**                   |
    |-----------------|---------------|-------------------------------|
    | id              | integer       | serial, not null, primary key |
    | type            | string        | not null                      |
    | created_at      | datetime      | not null                      | 
    | updated_at      | datetime      | not null                      |

    > The available monster card types are:
    > - Normal
    > - Effect
    > - Ritual
    > - Fusion

</details>



<details>
    <summary> <h4> <code> Monster Card Races </code> </h4> </summary>

    | **Column Name** | **Data Type** | **Details**                   |
    |-----------------|---------------|-------------------------------|
    | id              | integer       | serial, not null, primary key |
    | race            | string        | not null                      |
    | created_at      | datetime      | not null                      | 
    | updated_at      | datetime      | not null                      |

    > The available monster card races are:
    > - Zombie 
    > - Fiend
    > - Normal
    > - Rock
    > - Warrior 
    > - Winged Beast
    > - Spellcaster
    > - Beast
    > - Fairy
    > - Fish
    > - Beast-Warrior
    > - Thunder
    > - Machine
    > - Sea
    > - Serpent
    > - Aqua
    > - Plant
    > - Dragon
    > - Reptile
    > - Psychic
    > - Insect
    > - Pyro
    > - Dinosaur
    > - Wyrm
    > - Divine Beast
    > - Creator-God

</details>



<details>
    <summary> <h4> <code> Monster Card Attributes </code> </h4> </summary>

    | **Column Name** | **Data Type** | **Details**                   |
    |-----------------|---------------|-------------------------------|
    | id              | integer       | serial, not null, primary key |
    | attributes      | string        | not null                      |
    | created_at      | datetime      | not null                      | 
    | updated_at      | datetime      | not null                      |

    > The available monster card attributes are:
    > - Dark
    > - Earth
    > - Fire
    > - Light
    > - Water
    > - Wind
    > - Divine

</details>

# `Spell / Trap Cards`
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | serial, not null, primary key |
| user_id         | integer       | not null, foreignKey          |
| deck_id         | integer       | foriegnKey                    |
| card_id         | integer       | not null                      |
| name            | string        | not null                      |
| type            | integer       | not null, foreignKey          |
| desc            | text          | not null                      |
| race            | integer       | not null, foreignKey          |
| img_url         | string        | not null                      |
| img_url_small   | string        | not null                      |
| created_at      | datetime      | not null                      | 
| updated_at      | datetime      | not null                      |

- A `spell_trap_card` **.belongsTo** a `user`
- A `spell_trap_card` **.belongsTo** a `deck`
- FOREIGN KEY `user_id` REFERENCES `Users(id)`
- FOREIGN KEY `deck_id` REFERENCES `Decks(id)`
- FOREIGN KEY `type` REFERENCES `Spell / Trap Card Types(id)`
- FOREIGN KEY `race` REFERENCES `Spell / Trap Card Races(id)`


<details>
    <summary> <h4> <code> Spell / Trap Card Types <code> </h4> </summary>

    | **Column Name** | **Data Type** | **Details**                   |
    |-----------------|---------------|-------------------------------|
    | id              | integer       | serial, not null, primary key |
    | type            | string        | not null                      |
    | created_at      | datetime      | not null                      | 
    | updated_at      | datetime      | not null                      |

    > The available spell / trap card types are:
    > - Spell
    > - Trap

</details>

<details>
    <summary> <h4> <code> Spell / Trap Card Races </code> </h4></summary>

    | **Column Name** | **Data Type** | **Details**                   |
    |-----------------|---------------|-------------------------------|
    | id              | integer       | serial, not null, primary key |
    | races           | string        | not null                      |
    | created_at      | datetime      | not null                      | 
    | updated_at      | datetime      | not null                      |

    > The available spell / trap card races are:
    > - Spell
        > - Normal
        > - Equip
        > - Field
        > - Quick-Play
        > - Continuous
        > - Ritual
    > - Trap
        > - Normal
        > - Continuous
        > - Counter

</details>