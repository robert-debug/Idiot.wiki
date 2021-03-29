# Welcome to the Orbis Tertius wiki!

Orbis Tertius is a Genius clone, name subject to change.....


# Feature List

  * Features for the minimum viable product include:
    - Hosting on Heroku
    - New Account Creation, Login and Logout
    - Tracks with lyrics
    - CRUD Annotations of lyrics
    - CRUD Comments on Tracks
  * Future Features
    - Likes
    - Search by Track name, Artist, and lyrics
    - Artist Pages
    - Tags
    - Annotations highlighting in lyrics

# Database Schema

  ## USERS
    ID PK INT
    USERNAME STRING UNIQUE
    EMAIL STRING UNIQUE
    HASHED-PASSWORD STRING-BINARY

  ## TRACKS
    ID PK INT
    TITLE STRING
    ARTIST STRING
    LYRICS STRING

  ## ANNOTATIONS
    ID PK INT
    BODY STRING
    userID FK >- USERS.ID
    trackID FK >- TRACKS.ID

  ## COMMENTS
    ID PK INT
    BODY STRING
    userID FK >- USERS.ID
    trackID FK >- TRACKS.ID

  ## BONUS

  ## LIKES
    ID PK INT
    userID FK >- USERS.ID
    annotationsID FK >- ANNOTATIONS.ID

  ## TAGS
    ID PK INT
    TAG STRING
    
  ## TAG-TRACKS
    ID PK INT
    tagID FK >- TAGS.ID
    trackID FK >- TRACKS.ID

# [Routes](https://github.com/robert-debug/Orbis-Tertius/wiki/Routes)
  * Route List 
