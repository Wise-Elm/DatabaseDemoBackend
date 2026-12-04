# Music Performance Tracking API

A Django REST Framework backend for tracking live music events. SQLite stores
the catalog, event lineups, submissions, and users' favorite bands.

## Local setup

From the repository root, with Python 3.9 or later and uv installed:

```sh
uv sync --locked
uv run manage.py migrate
uv run manage.py createsuperuser
uv run manage.py runserver
```

Open the [browsable API](http://127.0.0.1:8000/api/) to explore the routes,
[Django Admin](http://127.0.0.1:8000/admin/) to manage records, or the
[API login page](http://127.0.0.1:8000/api-auth/login/) to sign in with a
Django account.

## API routes

| Route | Methods | Access |
| --- | --- | --- |
| `/api/bands/`, `/api/venues/` | GET, POST | Public reads and signed-in creation |
| `/api/bands/<id>/`, `/api/venues/<id>/` | GET, PUT, PATCH, DELETE | Public reads and staff-only changes |
| `/api/events/` | GET, POST | Public reads and signed-in creation |
| `/api/events/<id>/` | GET, PUT, PATCH, DELETE | Public reads and changes by the submitter or staff |
| `/api/events/<id>/performances/` | POST | Add a band to the lineup as the event submitter or staff |
| `/api/favorites/` | GET, POST | List or follow bands as the signed-in user |
| `/api/favorites/<id>/` | GET, DELETE | Read or remove one of your own favorite records |
| `/api/events/favorite-upcoming/` | GET | List future events featuring bands you follow |

Event responses include the lineup. The server sets the event submitter from
the authenticated request. To add a performance, post a JSON object with a
`band` ID and optional `set_time` and `is_headliner` fields to the lineup
route. Use Django Admin to edit or remove individual performances. To follow a band, post
`{"band": 3}` to `/api/favorites/`, replacing `3` with the band's ID.

Filter the event list with `band` or `venue` IDs, a partial `city` name, a
`date` in `YYYY-MM-DD` format (UTC), or `upcoming=true`. For example:

```text
/api/events/?city=St.%20Paul&upcoming=true
```

Both upcoming queries filter by event time. They include canceled and
postponed events with future dates. Django Admin forms and the API validate
`scheduled`, `canceled`, and `postponed`. SQLite has no status check constraint.
Django protects venues linked to events and bands linked to performances.
The API returns HTTP 409 if staff try to delete either protected record.

## Database and demo

Use Django migrations to set up the application database.

```mermaid
erDiagram
    VENUE ||..o{ EVENT : hosts
    USER o|..o{ EVENT : submits
    EVENT ||..o{ PERFORMANCE : includes
    BAND ||..o{ PERFORMANCE : plays
    USER ||..o{ FAVORITE_BAND : follows
    BAND ||..o{ FAVORITE_BAND : is_followed_via

    USER {
        integer id PK
        varchar username UK
    }
    VENUE {
        integer id PK
        varchar name
        varchar address
        varchar city
        varchar state
        varchar country
    }
    BAND {
        integer id PK
        varchar name UK
        varchar genre
        varchar website
    }
    EVENT {
        integer id PK
        bigint venue_id FK
        integer submitted_by_id FK "nullable"
        varchar name
        datetime date_time
        varchar status
        varchar ticket_url
        datetime created_at
    }
    PERFORMANCE {
        integer id PK
        bigint event_id FK
        bigint band_id FK
        datetime set_time "nullable"
        boolean is_headliner
    }
    FAVORITE_BAND {
        integer id PK
        integer user_id FK
        bigint band_id FK
    }
```

Each event links to a venue and can record a submitting user. `Performance`
links bands to events with optional set times and headliner flags.
`FavoriteBand` links users to the bands they follow. The database enforces
unique band names, venue name and city pairs, event and band pairs, and user
and band pairs.

In Django Admin, create a venue, two bands, and a future event. Add both bands
through the event's inline performance form, then open `/api/events/` to see
the lineup. To demonstrate ownership, create two regular users in Admin and
assign one as the event's submitter. Sign in to the browsable API as that
user and edit the event. Then switch to the second user and verify that the
API denies the edit.

## Checks

```sh
uv run manage.py check
uv run manage.py test
```

The current checkout has no automated tests. The test runner reports zero
tests, so use the demo steps above to exercise the application manually.
