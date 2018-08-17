We have created the following users with following roles:

**Admin**
username : admin,
password : admin

**User**
username : alice,
password : pass

**Artist**
username : bob,
password : pass

 **Reviewer**
username : charlie,
password : pass





1. **User related to another user**:
We have provided a functionality for a user to follow or unfollow(if already following) another user.
Login as any user. Click on the user tab under the search panel.
Type in something in the search bar to search for a user. You will see a list of matching users. 
On each user tile you will find a follow button(unfollow button if you are already following that user) on the right. 
Click on the follow button. You are now following that user.
You can check it by clicking on your profile. Select 'Profile'. Select 'following'. 
You will see the list of users who you are following.
You can also check this by selecting all rows of the 'follows' table in the SQL database.

2. **User searches domain objects**
Any user (including anonymous users) can search for a track by it's title or by typing the name of the artist.
A list of tracks is displayed. However, an anonymous user will be prompted to login if he chooses to like a track. We have not provided an option for anonymous user to create a playlist or add track to a playlist.
A logged in user can also search for other users. 
A user tab will appear under the search bar if you are logged in. Here, you can search for other users.

3. **A user views details of domain object**
Login as any user. Search for a track.
Click on any track from the list if tracks. Here, you can see the reviews and rating given for the track along with the name of the reviewer who gave them.
If you have logged in as a reviewer, you are given an option to add a review for the track as well.
You can also search for a user. Click on the user to view him/her. Here, you can see the details of the user as well as the songs he/she has marked as favorite.

4. **User views related domain objects**
A user has an option to mark any track as a favorite. The user can then view his/her favorite tracks in the "Favorites" tab besides his/her profile icon.
Similarly, the user can view all the playlists he/she created in the "Playlist" tab. He can also view all the tracks that comprise a playlist by clicking on the playlist name.

5. **User views related user**
A user can view his/her followers and the users he/she is following.
Login as any user (say user1). Search for a user(say user3) and follow them.
Now login as a different user (say user2). Follow user1 while logged in as user2.
Now login back as user1.
Go to the "Profile" tab by clicking your profile icon and selecting "Profile".
Here, you can see your user1's followers (user2 in this case) and the users he/she is following (user3 in this case) in the respective tabs.

6. **User related to domain object**
We have provided functionality for a user to mark and add a track to his "favorites" collection. Additionally, the user can also create a playlist and add tracks to it or any other previously created playlist.

 Login as an user. Search for a track. Click on the "star" icon to mark the track as a liked track. 
Click on the "Favorites" tab on the top right corner of the screen. You should see the track you liked in this page. You can similarly unlike the track by simply clicking on the star icon again. 
You can also check this functionality by selecting rows from the "likes" table in the MySQL database.

 To create a playlist, login as any user. Switch over to the "Playlist" tab. Create a new playlist by adding a name for it. A playlist will be created for the logged in user.
Now, search for a track. Click on add to playlist icon. Select the name of the playlist you just created.
The track is now added to the playlist. Go to the "Playlist" tab again and click on the name of the playlist you created earlier. You should be able to see the track in the playlist.
To verify this select rows from the "track_playlist" and "playlist" table.

7. **Domain object related to another domain object**

We have provided a functionality to add a track to playlist. A user can add select a track and add it to an already created playlist.
Login as any user. Search for a track. Click on "add to playlist" icon. Choose a playlist. Add track to it.
If the playlist is not already created, create a playlist first by going to the "Playlist" tab.
To check if the track is added to the playlist, navigate to the "Playlist" tab. Click on the name of the playlist you added the track to. You should be able to see the track in the playlist.

A reviewer can also add a review for a track. When a user clicks on a track, he can see all the reviews the track has and by whom it was reviewed by.
Login as a reviewer(_____). Search for a track. Click on it. Add a review and submit.
Now login as any user. Search for the same track. Click on it. You should be able to see a review for the track given by _____. Similarly, multiple reviews are displayed for a track if they are submitted.

8. **Admin creates user**
Admin can also create a user. The functionality is same as registering a user.
Login as admin. Go to the create user tab. Fill in the necessary fields for the user. Click on submit. The new user will be created. 
To verify this, select rows of the "user" table. You will find the new created user here.

9. **Admin lists all users**
Login as admin. Select the "Admin Panel" tab. You must be able to view all users here.

10. **Admin edits/updates user**
Login as admin. Select the "Admin Panel" tab. You will see a list of users. You will also see an edit button for each user.
Click on it. You will be redirected to a form. Enter the new user data and click on update.
The user will be updated.

11. **Admin deletes user**
Login as admin. Select the "Admin Panel" tab. You will see a list of users. You will also see an "delete" button for each user.
Click on it. The user will be deleted and removed from the list.
Verify this by clicking on the admin panel again or by re-logging in.