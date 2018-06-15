# Description
## Problem statement
There are millions and millions of songs present till date consisting of multiple genres, composed by countless artists and bands. According to a study, it would take 304 years to listen 24/7 all the songs present just in spotify. Filtering through all this ocean of music and finding out which are your favorites is quite a cumbersome task.  There is a need for a platform which can make this task easy and fun to do. 
## Proposed solution
A web based application which acts as a social platform for all music lovers to search, browse, or like the tracks, artists, albums and even the playlist created by other users. A subset of users which act as official reviewers have the ability to rate a song based on their expertise in the associated genre. Users can create playlists and make it public, which then other users can follow or like. An other subset of users which are artists can create and upload their own songs/ albums to the website. All the pre-existing data about tracks, album, artists, etc. will be taken from the rich external database and API of spotify.
## Potential Domain Objects
### 1. Playlist
A playlist is a collection of multiple tracks which can be composed my multiple artists. A member of the website can create his/her own playlist. A playlist has a name, total number of songs, total number of artist/reviewer endorsements.
### 2. Review
A review is an object which contains contains a review for any given track and can only be written by the 'reviewer' type of human user.Many reviewers can review a single track. Additionally reviewers can also rate a track within range 1 to 10. 
### 3. Track
A Track is an object which contains the title of the associated song, it's genre, the track's cover art, the composer (Artist) of that song, and the album which that song belongs to. 
### 4. Album
An album is an object which is a collection of tracks by an artist/band. It contains the name of the album, the popularity of that album, the album_art(cover image) of the album.
## Potential Human Users
### 1. Member
A member is a human user which has registered and logged into the website. A member has facility to like any song he/she prefers. Additionally a member can create and save a playlist. Members has access to their profiles, where they can change their password, profile image etc. An anonymous user can register to the website by entering information firstname, lastname, username, password
### 2. Artist
### 3. Reviewer
## User Goals
### 1. Member
    1. Like a track
    2. Follow another user
    3. Create a playlist
### 2. Artist
    1. Create an Album
    2. Upload a new song
    3. Delete his/her album
### 3. Reviewer
    1. Write a review of an album/track.
    2. Rate a track (as a critic)
    3. Rate an album (as a critic)

## User to User Relations
### 1. Member
    
    1. A member can follow another member which can be an artist, a reviewer or just another member.
### 2. Artist
    
    1. An artist has followers which are members/reviewers.
    2. An artist uploads a track which can be liked/reviewed by other type of users.
### 3. Reviewer
    
    1. A reviewer can follow artists like an ordinary member
    2. A reviewer can rate albums/tracks of members who are artists

## User to Domain Object Relations
### 1. Member
    1. A member can create a playlist
    2. A member can like a track
    3. A member can follow another member/artist
### 2. Artist
    1. Artist can create a track and optionally add it to an album
    2. 
### 3. Reviewer
    1. A reviewer can write a review for a track
    2. A reviewer can rate a track

## Domain Object to Domain Object Relations
### 1. Track
    1. A track can be added to a playlist
### 2. Playlist
    1. Tracks constitute a playlist
### 3. Reviews
    1. Reviews can be given for a track

