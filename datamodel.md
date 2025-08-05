# 📦 AMC Premiere Finder App - Data Model

This schema outlines the core entities and their relationships for the app. It assumes support for user accounts, geolocation, movie data, and notifications.

---

## 🧑‍💻 Users

| Field             | Type       | Description                              |
|------------------|------------|------------------------------------------|
| user_id          | UUID       | Unique identifier for the user           |
| name             | String     | Optional user name                       |
| email            | String     | Optional user email                      |
| location         | GeoPoint   | Current or saved user location           |
| zipcode          | String     | Fallback if location access denied       |
| created_at       | Timestamp  | When the account was created             |
| preferences      | JSON       | Stored preferences (genres, alerts, etc) |

---

## 🏙️ Theaters

| Field             | Type       | Description                              |
|------------------|------------|------------------------------------------|
| theater_id       | String     | AMC's unique identifier for the theater  |
| name             | String     | Name of the AMC theater                  |
| address          | String     | Full address                             |
| city             | String     | City                                     |
| state            | String     | State abbreviation                       |
| zipcode          | String     | Zip code                                 |
| latitude         | Float      | Latitude coordinate                      |
| longitude        | Float      | Longitude coordinate                     |
| phone            | String     | Contact number (optional)                |
| website_url      | String     | Link to the theater’s AMC page           |

---

## 🎥 Movies

| Field             | Type       | Description                              |
|------------------|------------|------------------------------------------|
| movie_id         | String     | Unique movie identifier (AMC or TMDB)    |
| title            | String     | Movie title                              |
| synopsis         | Text       | Short summary                            |
| genre            | String[]   | Array of genres                          |
| rating           | String     | MPAA rating (e.g., PG-13, R)             |
| runtime_mins     | Integer    | Duration in minutes                      |
| poster_url       | String     | Image link                               |
| release_date     | Date       | Official U.S. premiere date              |
| cast             | String[]   | Array of main cast members               |
| trailer_url      | String     | Optional video URL                       |

---

## 🕒 Showtimes

| Field             | Type       | Description                              |
|------------------|------------|------------------------------------------|
| showtime_id      | UUID       | Unique ID for this showtime              |
| movie_id         | String     | FK to `Movies.movie_id`                  |
| theater_id       | String     | FK to `Theaters.theater_id`              |
| show_date        | Date       | Date of showing                          |
| show_time        | Time       | Time of showing                          |
| is_premiere      | Boolean    | If this is a premiere showing            |
| ticket_url       | String     | Deep link to AMC ticketing               |

---

## ⭐ Favorites

| Field             | Type       | Description                              |
|------------------|------------|------------------------------------------|
| favorite_id      | UUID       | Unique record ID                         |
| user_id          | UUID       | FK to `Users.user_id`                    |
| movie_id         | String     | FK to `Movies.movie_id`                  |
| added_at         | Timestamp  | When it was favorited                    |

---

## 🔔 Notifications

| Field             | Type       | Description                              |
|------------------|------------|------------------------------------------|
| notification_id  | UUID       | Unique notification ID                   |
| user_id          | UUID       | FK to `Users.user_id`                    |
| movie_id         | String     | FK to `Movies.movie_id`                  |
| notify_type      | String     | Type (`email`, `push`)                   |
| notify_at        | Timestamp  | When the user should be notified         |
| delivered        | Boolean    | Whether notification was sent            |

---

## 🌐 LocationSessions (optional for analytics)

| Field             | Type       | Description                              |
|------------------|------------|------------------------------------------|
| session_id       | UUID       | Unique session ID                        |
| user_id          | UUID       | FK to `Users.user_id`                    |
| latitude         | Float      | Lat coordinate of user                   |
| longitude        | Float      | Lon coordinate of user                   |
| lookup_radius    | Integer    | Radius used in miles                     |
| timestamp        | Timestamp  | Time of location-based query             |

---

## 🔗 Entity Relationships

- A **User** can favorite many **Movies**.
- A **Movie** can have many **Showtimes** at many **Theaters**.
- A **Theater** can host many **Showtimes**.
- A **User** can have many **Notifications** tied to their favorite or tracked **Movies**.
- A **User** can run multiple **LocationSessions** over time.

---

Would you like an Entity-Relationship Diagram (ERD) next or JSON schema for Firebase or NoSQL support?
