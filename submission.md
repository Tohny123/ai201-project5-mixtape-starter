# AI Usage Documentation

For this project, I wanted to limit the use of AI as much as possible, so I could test myself to see if I could navigate the codebase.

AI Usage was limited to the following:
- The VS Code Autocomplete functionallity was used to help me auto-complete code and assist with writing the documentation faster
- AI autocomplete in Google search was used to help me understand some of the syntax in the libraries which I had trouble understanding, such as some esoteric syntax in python 

I didn't want AI to be a crutch for me, as I wanted to develop my skills in a real world scenario.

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

#### Root Cause Analysis:
1. Issue number: 5
2. Reproduction: I ran the tests and noticed that the test for get_playlist_songs was failing because it was only returning 4 songs, while the test expected 5, so I decided to investigate further. I ran an api call to the /playlists/<playlist_id>/songs endpoint and confirmed that the API was indeed returning the incorrect number of songs. The API returned 6 when there were 7 songs in the playlist
3. How I found the root cause: I then opened the mixtape.db in a sqlite db viewer to get the user information I needed to test the bug. In there, I noticed that the playlist did contain the full number of songs, so I hypothesised that the issue lied in the function that was returning the songs for the playlist. I then looked at the code for the get_playlist_songs function in the playlist_service.py file and noticed that in line 66, the function call wasn't iterating through the entire list of songs, it was excluding the last song in the list.
4. The root cause: The root cause of the bug was that the get_playlist_songs function in the playlist_service.py file was excluding the last song in the list when returning the songs for a playlist. This was due to the use of slicing `songs[:-1]`, which omitted the last song from the returned list.
5. The fix: I changed the code to include all of the songs in the list by modifying the return statement to `return [song.to_dict() for song in songs]`. This change ensures that all songs in the playlist are returned, including the last one. I also checked the API again and confirmed that it was now returning the correct number of songs in the playlist. After making this change, I ran the tests again, and they all passed successfully. I also checked the other functions in the /playlists endpoint to ensure that they were not affected by this change, and they were all functioning correctly.


### Bug 2 
#### Root Cause Analysis:
1. Issue number: 2
2. Reproduction: I ran an api query to the /feed/<user_ID>/activity endpoint and I noticed that the results were showing listening events from today and yesterday, which is consistent with the bug report.
3. How I found the root cause: I then looked at the code in the get_activity_feed function in the feed_service.py file, and I noticed that the query was not filtering the results to only include listening events from today.
4. The root cause: The root cause of the bug was that the get_activity_feed function in the feed_service.py file was not filtering the results to only include listening events from today. This was due to the absence of a filter condition in the query that retrieves the listening events.
5. The fix: I added a filter condition to the query in the get_activity_feed function to only include listening events from today. This was done by adding a filter that checks if the timestamp of the listening event is greater than or equal to the start of the current day.
I used the get_friends_listening_now function to base my fixes off of, since this function includes a filter to only include listening events from today, and I added the same filter at line 93 to the get_activity_feed function. After making this change, I ran the tests again, and they all passed successfully. I also checked the API again and confirmed that it was now returning only the listening events from today, as expected.




### Bug 4
#### Root Cause Analysis:
1. Issue number: 4
2. Reproduction: I ran an api query to the /songs/<song_id>/rate endpoint and I noticed that the rating was being logged, but when I looked inside of the DB there was no notification being generated for that rating, which is consistent with the bug report. I also used the API to test if rating a song generates a notification, and it does not. The rating has been logged, but there is no notification generated for that rating stored inside of the DB.
3. How I found the root cause: I looked through the notification_service.py file to see what causes a notification, and I noticed that, although there are notifications being returned for when a song is added to be a notification, there is NOT a notification being generated when a song is rated.
4. The root cause: The root cause of the bug was that there was no code to generate a notification when a song is rated. There was no call to the create_notification function in the rate_song function, which is responsible for handling the rating of a song. This means that when a user rates a song, the system does not create a notification for that action.
5. The fix: At line 103-108 in the notification_service, I added a function call to the notification creation function to generate a notification when a song is rated, and I added the body of the notification to include the username of the rater, the title of the song, and the score that was given. The DB shows the notification and the API returns the notification when I query for it. No other endpoints were affected by this change.




