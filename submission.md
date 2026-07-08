# Codebase Map

#### app.py
This is the main entry point of the application. It initializes the app, sets up routes, and starts the server
- It first gets the SQLITE Database from the DATABASE_URL and initializes the database connection.

IT then registers all of the routes for the app:
These are
- /songs 
- /play 
- /users
- /feed

It registers the blueprints for all of these routs and runs the app

#### models.py
This file contains the database models for the application. It defines the structure of the database tables and their relationships. The models include:
- User: Represents a user in the application with attributes like their ID, username, and email as well as information about what songs they are listening to.
- Tag: A tag that can be associated with songs, allowing for categorization and filtering.
- Song: Represents a song in the application with attributes like its ID, title, artist, and associated tags. 
- ListeningEvent: This is the event that is created when a user listens to a song. It contains information about the user_id, the song_id, and the timestamp of when the listening event occurred.
- Rating: The rating that a user can give to a song. It contains information about the user_id, the song_id, and the score given.
- Playlist: Represents a playlist created by a user, containing a list of songs. It has attributes like its ID, name, and the user who created it.
- Notification: Represents a notification that can be sent to a user. It contains information about the user_id, the message, and if it has been read.

It also defines the relationships between these models, such as the many-to-many relationship friends, songs, and playlist entries 

#### seed_data.py
This file is responsible for seeding the database with initial data. It contains functions to create sample users, songs, tags, and other entities in the database. This is useful for testing and development purposes.

### Services Folder

This folder contains the services that handle the business logic of the application. Each service corresponds to a specific model and provides methods for interacting with the database.

This folder contains the following services:
feed_service.py: This service handles the "friends listening now" feed, and the activity feed, so it contains methods to retrieve the latest listening events and activities of friends as well as the general activity feed

playlist_service.py: This service manages operations related to playlists, including creating(create_playlist) and accessing(get_playlist_songs, get_playlist, get_user_playlists) a playlist 

notifications_service.py: This service handles operations related to notifications, which are generated when friends interact with a user's shared songs. There are a few different types of notifications:
    - add_to_playlist: This notification is generated when a friend adds a song to a user's playlist.
    - rate_song: This notification is generated when a friend rates a song that the user has shared.
This function also contains getters for the notifications for a user

search_service.py: This service handles the search functionality of the application. It provides a method to search a song based on title or artist name, and to get a song by its ID

streak_service.py: This service manages the listening streak of users. A streak increments when a user listens on consecutive calendar days. It resets to 1 if a day is skipped. It contains a getter for the current streak as well as methods to update the streak and record a listening event for a user

### Routes Folder
This folder contains the route handlers for the application. Each route corresponds to a specific endpoint and handles incoming requests, interacting with the services to perform the necessary operations.

### Data flow I noticed

All of the routing logic is contained within seperate files, each file containing the routes for a different endpoint. Every file in the routes folder contains a function call to their respective service 

# Bugs Fixed

### Bug 5 
When running the tests, the test for get_playlist_songs fails because it only returns 4 songs, and the test expects 5.

This is consistent with the behavior of the bug report, so I decided to start looking here 

I Opened the mixtape.db in a sqlite db viewer to get the user information I needed to test the bug

I ran the API with one of the playlists and I saw that the API was indeed returning the incorrect number of songs, so I decided to look at the code for the get_playlist_songs function in the playlist_service.py file

In line 66, the function call isn't iterating through the entire list of songs, it is excluding the last song in the list. I changed the code to include all of the songs in the list and ran the tests again, and they all passed.

I also ran the API again and confirmed that the API was now returning the correct number of songs in the playlist.

### Bug 2 
I ran an api query to the /feed/<user_ID>/activity endpoint and I noticed that the results were showing listening events from today and yesterday, which is consistent with the bug report.

I then looked at the code in the get_activity_feed in the feed_service py file and I noticed that the query was not filtering the results to only include listening events from today, so I added a filter to the query to only include listening events from today and ran the tests again, and they all passed.

I used the get_friends_listening_now function to base my fixes off of, since this function includes a filter to only include listening events from today, and I added the same filter at line 93 to the get_activity_feed function.


### Bug 4
I looked through the notification_service.py file to see what causes a notification, and I noticed that, although there are notifications being returned for when a song is added to be a notification, there is NOT a notification being generated when a song is rated.

I decided to test if rating a song generates a notification, and I noticed that it does not. I then tested the API to see if rating a song generates a notification, and it does not.

The rating has been logged, but there is no notification generated for that rating 

I then looked at the code in the rate_song function and I noticed that there is no code to generate a notification when a song is rated, so I added the code to generate a notification when a song is rated and ran the tests again, and they all passed.

At line 103-108 in the notification_service, I added a function call to the notification creation function to generate a notification when a song is rated, and I added the body of the notification to include the username of the rater, the title of the song, and the score that was given.