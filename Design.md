# Class Diagram
![Class Diagram](https://github.com/husky95msp/cs5200_summer2018_the_wolves/blob/master/Diagrams/class_diag.jpg)
### Description
A user is person who has an account on our website. An artist ans a reviewer are also a type of user. They too need to have an account on the website. They can perform the basic functions as a user as well as their specialized function. 
They are represented as a specialization/generalization.

A user can also follow any other user including artist or reviewer. It is represented as a self reference association.
A user can also 'like' one or more tracks which will be stored in a 'Like' table. A single track can be liked by many uses.
A user can create 0 or more playlists. Playlists are comprised of tracks. A playlist can also be empty.

An artist can upload an album. An album has to be constituted by one or more tracks. A track can exist independently too as a single.

A reviewer can provide a review for a track. A review can be textual or a rating. One reviewer can provide a single review for a particular track

A track has a Genre which is an enumeration type.

An anonymous user can only search for tracks, artists, etc. He/she does not have his/her own data. They do not invoke any database operation. They just make call to the API.

An admin can control everything. Ex: delete local user profiles, delete someone's liked songs, etc.

# Sequence Diagrams

## Users to users
### Figure
![user and user](https://github.com/husky95msp/cs5200_summer2018_the_wolves/blob/master/Diagrams/user_user_seq%20(1).jpeg)
### Description
User can query for an artist in the website. The name of the artist should be returned by the website.
All types of users including artist and reviewers can follow other users. A 'Follow' button will be provided for each user if a user queries them.

## Users to domain objects
### Figure
![user and domain](https://github.com/husky95msp/cs5200_summer2018_the_wolves/blob/master/Diagrams/user_domain_seq.jpg)
### Description
A user can like a song to add to his liked songs table. He can also like another user's playlist.
A reviewer can provide a review for a track or an album of an artist. A review can be textual or a rating.
An artist can upload a track. He can either create a new album and add track to it, add track to an existing album or mark the track as single.

## Domain objects to domain objects
### Figure
![domain to domain ](https://github.com/husky95msp/cs5200_summer2018_the_wolves/blob/master/Diagrams/Domain_to_domain.jpg)
### Description
A track can be added to any playlist and a playlist contains multiple tracks, the playlist record is updated in the database whenever a new track is added to it.
A review can belong to any selected track. a review is created for a track whenever a reviewer interacts with the write review button in the website UI, and the record of track and it's associated review is stored/ updated in the database.
A review can also belong to a certain playlist. a review is created for a playlist whenever a reviewer interacts with the write review button in the website UI, and the record of playlist id and it's associated review is stored/ updated in the database. Reviews of any track/playlist is listed under the track/playlist page.

## System to API
### Figure
![System and API](https://github.com/husky95msp/cs5200_summer2018_the_wolves/blob/master/Diagrams/system_api_seq.jpg)
### Description
All the queries done by the user in the search bar of the website will invoke the Spotify API to fetch results. Additional results can also be fetched from the database. Ex: a new created song by the artist. The API will return the data to the website where it will be appropriately rendered and displayed to the user.