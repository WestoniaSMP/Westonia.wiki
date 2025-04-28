## Westonia Network services overview
```mermaid
graph TB
    style Prod fill:#1a7f37,stroke:#333,stroke-width:2px

    subgraph Prod ["<b>Service Overview</b>"]
        Database-prod[Database]
        DatabaseConfigurator-prod[Database Configurator]
        WestoniaAPI-prod[WestoniaAPI]
        redis-prod[redis]
        Proxy-prod[Proxy]
        Lobby-prod[Lobby]
        Roleplay-prod[Roleplay]
        Building-prod[Building]
        Website-prod[Website]

        Website-prod --> WestoniaAPI-prod
        Database-prod --> DatabaseConfigurator-prod
        WestoniaAPI-prod --> Database-prod
        redis-prod --> WestoniaAPI-prod
        Proxy-prod --> Lobby-prod
        Proxy-prod --> Roleplay-prod
        Proxy-prod --> Building-prod
        Lobby-prod -->|CRUD data| WestoniaAPI-prod
        Roleplay-prod -->|CRUD data| WestoniaAPI-prod
        Building-prod -->|CRUD data| WestoniaAPI-prod
        Lobby-prod -->|Session/Auth data| redis-prod
        Roleplay-prod -->|Session/Auth data| redis-prod
        Building-prod -->|Session/Auth data| redis-prod
    end
```

## Westonia Network Environment Overview

```mermaid
graph TB
    style Prod fill:#1a7f37,stroke:#333,stroke-width:2px
    style Test fill:#1e4a8a,stroke:#333,stroke-width:2px
    style Dev fill:#af4035,stroke:#333,stroke-width:2px

    subgraph Prod ["<b>Production Environment</b>"]
        Database-prod[Database]
        DatabaseConfigurator-prod[Database Configurator]
        WestoniaAPI-prod[WestoniaAPI]
        redis-prod[redis]
        Proxy-prod[Proxy]
        Lobby-prod[Lobby]
        Roleplay-prod[Roleplay]
        Building-prod[Building]
        Website-prod[Website]

        Website-prod --> WestoniaAPI-prod
        Database-prod --> DatabaseConfigurator-prod
        WestoniaAPI-prod --> Database-prod
        redis-prod --> WestoniaAPI-prod
        Proxy-prod --> Lobby-prod
        Proxy-prod --> Roleplay-prod
        Proxy-prod --> Building-prod
        Lobby-prod -->|CRUD data| WestoniaAPI-prod
        Roleplay-prod -->|CRUD data| WestoniaAPI-prod
        Building-prod -->|CRUD data| WestoniaAPI-prod
        Lobby-prod -->|Session/Auth data| redis-prod
        Roleplay-prod -->|Session/Auth data| redis-prod
        Building-prod -->|Session/Auth data| redis-prod
    end

    subgraph Test ["<b>Testing Environment</b>"]
        Database-test[Database]
        DatabaseConfigurator-test[Database Configurator]
        WestoniaAPI-test[WestoniaAPI]
        redis-test[redis]
        Proxy-test[Proxy]
        Lobby-test[Lobby]
        Roleplay-test[Roleplay]
        Building-test[Building]
        Website-test[Website]

        Website-test --> WestoniaAPI-test
        Database-test --> DatabaseConfigurator-test
        WestoniaAPI-test --> Database-test
        redis-test --> WestoniaAPI-test
        Proxy-test --> Lobby-test
        Proxy-test --> Roleplay-test
        Proxy-test --> Building-test
        Lobby-test -->|CRUD data| WestoniaAPI-test
        Roleplay-test -->|CRUD data| WestoniaAPI-test
        Building-test -->|CRUD data| WestoniaAPI-test
        Lobby-test -->|Session/Auth data| redis-test
        Roleplay-test -->|Session/Auth data| redis-test
        Building-test -->|Session/Auth data| redis-test
    end

    subgraph Dev ["<b>Development Environment</b>"]
        Database-dev[Database]
        DatabaseConfigurator-dev[Database Configurator]
        WestoniaAPI-dev[WestoniaAPI]
        redis-dev[redis]
        Proxy-dev[Proxy]
        Lobby-dev[Lobby]
        Roleplay-dev[Roleplay]
        Building-dev[Building]
        Website-dev[Website]

        Website-dev -->|CRUD data| WestoniaAPI-dev
        Database-dev --> DatabaseConfigurator-dev
        WestoniaAPI-dev --> Database-dev
        redis-dev --> WestoniaAPI-dev
        Proxy-dev --> Lobby-dev
        Proxy-dev --> Roleplay-dev
        Proxy-dev --> Building-dev
        Lobby-dev -->|CRUD data| WestoniaAPI-dev
        Roleplay-dev -->|CRUD data| WestoniaAPI-dev
        Building-dev -->|CRUD data| WestoniaAPI-dev
        Lobby-dev -->|Session/Auth data| redis-dev
        Roleplay-dev -->|Session/Auth data| redis-dev
        Building-dev -->|Session/Auth data| redis-dev
    end

    classDef default fill:#fff,stroke:#333,stroke-width:1px;


```

## Westonia Network Authentication Flow
### Website Authentication Flow
```mermaid

sequenceDiagram
    participant U as User
    participant WP as Westonia Portal
    participant API as WestoniaAPI
    participant D as Discord OAuth2 Server
    participant R as Redis

    U->>WP: Visit Westonia Portal
    WP->>API: Calls /api/v1/auth/GetToken
    API->>U: Redirect to Discord Authorization URL
    U->>D: Log in and authorize
    D->>API: Sends Authorization Code to /api/auth/discordCallback

    API->>API: Retrieve user identity and perform Claim Actions
    API->>R: Create JWT/Session and store in Redis
    R->>API: Confirm storage
    API->>U: Redirect to Westonia Portal with JWT/Session Token

```
---

### Westonia Minecraft Services Authentication Flow
```mermaid
sequenceDiagram
    participant U as User
    participant M as Minecraft Servers
    participant API as WestoniaAPI
    participant D as Discord OAuth2 Server
    participant R as Redis

    U->>M: Join Minecraft Server
    M->>API: Calls /api/v1/auth/GetToken
    API->>U: Request to authenticate via Discord
    U->>D: Log in and authorize
    D->>API: Sends Authorization Code to /api/auth/discordCallback

    API->>API: Retrieve user identity and perform Claim Actions
    API->>R: Create JWT/Session and store in Redis
    R->>API: Confirm storage
    R->>M: Publish event to notify Minecraft Servers
    M->>R: Retrieve JWT/Session Info from Redis
    M->>U: Notify user of successful authentication
```

---
## Westonia Detailed Authentication Flow
```mermaid
sequenceDiagram
    autonumber
    participant Player
    participant Plugin
    participant Backend
    participant Discord

    %% Spieler betritt Server
    Player->>Plugin: Minecraft Server Join
    Plugin->>Backend: Check existing GameSession
    alt Session valid
        Backend-->>Plugin: Session exists, JWT valid
        Plugin->>Plugin: Load BasePlayer & Session
        Plugin->>Player: Welcome back!
    else Session missing/expired
        Backend-->>Plugin: No valid session
        Plugin->>Player: Show Discord OAuth2 login link

        %% Spieler authentifiziert sich neu
        Player->>Discord: Authenticate via OAuth2
        Discord->>Backend: Redirect to /api/auth/callback with code
        Backend->>Discord: Exchange code for Access Token + Refresh Token
        Discord-->>Backend: Return Access/Refresh Token
        Backend->>Backend: Create OGSurvivalUser + GameUser
        Backend->>Backend: Create GameSession
        Backend->>Backend: Issue JWT (2h expiry)

        %% JWT und Session an Plugin schicken
        Backend->>Plugin: POST /auth/callback (uuid, name, jwt, profile)
        Plugin->>Plugin: Create BasePlayer & Session
        Plugin->>Player: Login Successful
    end

    %% Scheduled Token Refresh
    Note over Plugin: Scheduled Task every 30-60 min
    Plugin->>Plugin: Check Session expiry
    alt JWT close to expiry (<30min)
        Plugin->>Backend: POST /api/auth/refresh (current JWT)
        alt Refresh successful
            Backend-->>Plugin: Return new JWT (2h expiry)
            Plugin->>Plugin: Update Session with new JWT
        else Refresh failed (invalid, expired)
            Backend-->>Plugin: Refresh failed
            Plugin->>Player: Session expired. Please re-login.
            Plugin->>Plugin: Invalidate Session
        end
    else JWT still valid
        Plugin->>Plugin: No action needed
    end

    %% Normaler Spielbetrieb
    loop During gameplay
        Plugin->>Backend: Authenticated API Calls (with JWT)
        Backend->>Backend: Validate JWT (signature, expiry, claims)
        alt JWT valid
            Backend-->>Plugin: Success response
        else JWT expired/missing
            Backend-->>Plugin: 401 Unauthorized
            Plugin->>Plugin: Invalidate Session
            Plugin->>Player: Session expired. Please re-login.
        end
    end

    %% Discord Token Maintenance (unsichtbar)
    Note over Backend: Internally, Discord Access Token refreshed if needed
    Backend->>Discord: Refresh Access Token using Refresh Token (if expired)
    Discord-->>Backend: New Access Token

    %% Long inactivity (6 weeks)
    Note over Backend,Discord: Refresh Token may also expire after ~30 days
    Backend->>Backend: Cannot refresh, requires new login
