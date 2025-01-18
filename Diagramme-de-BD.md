https://dbdiagram.io/e/6782723d6b7fa355c393418a/678b8ca46b7fa355c34870e7

```mermaid
erDiagram
    USERS {
        int user_id PK
        varchar username UNIQUE NOT NULL
        varchar email UNIQUE NOT NULL
        varchar password NOT NULL
        skill_level skill_level
        json preferences
        datetime created_at DEFAULT "now()"
        datetime updated_at DEFAULT "now()"
    }

    EVENTS {
        int event_id PK
        varchar title NOT NULL
        text description
        datetime date NOT NULL
        varchar recurrence_rule
        datetime recurrence_end_date
        int location_id FK
        int host_id FK
        datetime created_at DEFAULT "now()"
        datetime updated_at DEFAULT "now()"
    }

    EVENT_AVAILABILITY {
        int event_id FK
        int user_id FK
        json available_dates
        PRIMARY KEY(event_id, user_id)
    }

    LOCATIONS {
        int location_id PK
        varchar name NOT NULL
        varchar address NOT NULL
        decimal latitude
        decimal longitude
        location_type type
        float rating DEFAULT "0.0"
        json amenities
        int capacity
        json opening_hours
        varchar website_url
        datetime created_at DEFAULT "now()"
        datetime updated_at DEFAULT "now()"
    }

    LOCATION_IMAGES {
        int image_id PK
        int location_id FK
        varchar image_url NOT NULL
        datetime created_at DEFAULT "now()"
    }

    GROUPS {
        int group_id PK
        varchar name NOT NULL
        text description
        int creator_id FK
        datetime created_at DEFAULT "now()"
        datetime updated_at DEFAULT "now()"
    }

    GROUP_MEMBERS {
        int group_id FK
        int user_id FK
        boolean is_admin DEFAULT "false"
        datetime joined_at DEFAULT "now()"
        PRIMARY KEY(group_id, user_id)
    }

    CHARACTERS {
        int character_id PK
        varchar name NOT NULL
        int user_id FK
        varchar game_type NOT NULL
        json stats
        datetime created_at DEFAULT "now()"
        datetime updated_at DEFAULT "now()"
    }

    EVENT_PARTICIPANTS {
        int event_id FK
        int user_id FK
        datetime joined_at DEFAULT "now()"
        UNIQUE(event_id, user_id)
    }

    AFFILIATE_LINKS {
        int link_id PK
        varchar url NOT NULL
        text description
        int click_count DEFAULT "0"
        datetime created_at DEFAULT "now()"
        datetime updated_at DEFAULT "now()"
    }

    AFFILIATE_PURCHASES {
        int purchase_id PK
        int link_id FK
        int user_id FK
        decimal purchase_amount
        decimal commission_earned
        datetime purchase_date NOT NULL
    }

    RATINGS {
        int user_id FK
        int location_id FK
        int event_id FK
        int score NOT NULL
        text comment
        datetime created_at DEFAULT "now()"
        datetime updated_at DEFAULT "now()"
        PRIMARY KEY(user_id, location_id, event_id)
    }

    MESSAGES {
        int message_id PK
        int group_id FK
        int user_id FK
        text content NOT NULL
        datetime created_at DEFAULT "now()"
    }

    SKILL_LEVEL {
        varchar Beginner
        varchar Intermediate
        varchar Expert
    }

    LOCATION_TYPE {
        varchar Bar
        varchar Salle_de_jeux
        varchar Privé
    }

    CATALOG_ITEM_CATEGORY {
        varchar Game
        varchar Drink
        varchar Food
        varchar Other
    }

    USERS ||--o{ EVENTS: "hosts"
    USERS ||--o{ EVENT_AVAILABILITY: "availability"
    EVENTS ||--o{ EVENT_AVAILABILITY: "availability"
    LOCATIONS ||--o{ EVENTS: "has"
    LOCATIONS ||--o{ LOCATION_IMAGES: "has"
    GROUPS ||--o{ GROUP_MEMBERS: "members"
    USERS ||--o{ GROUP_MEMBERS: "belongs_to"
    USERS ||--o{ CHARACTERS: "owns"
    EVENTS ||--o{ EVENT_PARTICIPANTS: "includes"
    USERS ||--o{ EVENT_PARTICIPANTS: "participates"
    USERS ||--o{ AFFILIATE_PURCHASES: "makes"
    AFFILIATE_LINKS ||--o{ AFFILIATE_PURCHASES: "records"
    LOCATIONS ||--o{ RATINGS: "rated_by"
    USERS ||--o{ RATINGS: "rates"
    EVENTS ||--o{ RATINGS: "rated"
    GROUPS ||--o{ MESSAGES: "contains"
    USERS ||--o{ MESSAGES: "sends"
```