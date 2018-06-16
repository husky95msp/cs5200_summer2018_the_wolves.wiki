# Class Diagram
![Class Diagram](https://github.com/husky95msp/cs5200_summer2018_the_wolves/blob/master/Diagrams/class_diag.jpg)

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


## System to API
### Figure
![System and API](https://github.com/husky95msp/cs5200_summer2018_the_wolves/blob/master/Diagrams/system_api_seq.jpg)
### Description
All the queries done by the user in the search bar of the website will invoke the Spotify API to fetch results. Additional results can also be fetched from the database. Ex: a new created song by the artist. The API will return the data to the website where it will be appropriately rendered and displayed to the user.