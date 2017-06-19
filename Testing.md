# Curator-User Tests
## Test Setup
1. Register for a curator account by filling out the appropriate information. Make sure to select "Curator" for account type.
2. On your profile, find the "Friends" section, and confirm that the user "Test Friend" is not listed.
3. On your profile, find the "Followed Artists" section, and confirm that the user "Test Artist" is not listed.


___
## User to User Relations
### User Search
1. In the top navigation search bar, search for the user "Test Artist"
2. In the search results, find the "Users" search results section.
3. Click on the profile image of Test Artist to navigate to the profile.
4. Click on the "Follow Artist" button to add Test Artist to the list of artists you follow.
5. In the top navigation search bar, search for the user "Test Friend"
6. Find the user Test Friend in the results and navigate to the profile.
7. Click on the "Add Friend" button to add Test Friend to your friends list.

### Viewing A User's Friends
1. Navigate to your profile using the user menu.
2. On your profile, find the "Friends" section, and confirm that the user "Test Friend" is now listed.
3. At the bottom of the "Friends" section, click on the link "View All Friends". Confirm that you are now longer on the profile page, but on a page that lists all of the user's friends.
4. Repeat Step 3 on a different user's profile.

### Viewing A User's Followed Artists
1. Navigate to your profile.
2. On your profile, find the "Followed Artists" section, and confirm that the user "Test Artist" is now listed.
3. At the bottom of the "Followed Artists" section, click on the link "View All Followed Artists". Confirm that you are now longer on the profile page, but on a page that lists all of the user's followed artists.
4. Repeat Step 3 on a different user's profile.

### Viewing a User's Collections
1. Navigate to your profile.
2. On your profile, find the "Collections" section, and confirm that there are 0 collections.
3. At the bottom of the section, click on the link "View All Collections". Confirm that you are now on a page listing all of your collections.
4. Repeat on Test Friend's profile.

___
## User to Domain Object Relations
### Creating Collections 
1. Navigate to "View All Collections" on your profile.
2. Create a new collection by clicking on the "New Collection" button.
3. Fill out the appropriate information, with the collection name being "Test Collection", and add Test Friend as a curator to the collection as well. 
4. Navigate back to your profile. Confirm that the new collection is now shown under your "Collections" section.
5. Navigate to Test Friend's profile. Confirm that the new collection is shown under their "Collections" section.

### Object Search
1. In the navigation search bar, search for an artist, artwork, or a keyword.
2. Confirm that the search results are listed (as expected).

### Object Details
1. After searching for an artist, artwork, or keyword, click on the image of a result under the "Artworks" section.
2. Confirm that you are now on a page showing the details of that specific artwork, including (at minimum) an enlarged image, the title, artist, date, and medium.

### Adding Artwork to a Collection
1. On an artwork details page, click on the "Add to Collection" dropdown button.
2. Confirm that a modal titled "New Selection" has appeared.
3. Confirm that all of your collections are listed under the collection options.
4. Select Test Collection as the collection, and fill out the remaining necessary information.

### Viewing a Collection
1. Navigate to your profile, and click on the cover image of Test Collection under the "Collections" section.
2. Confirm that only the artwork just selected is displayed (no other artworks have yet been added to this collection).
3. Repeat this test on Test Friend's profile.

### Viewing a Selection
1. Navigate to Test Collection.
2. Click on the artwork selected in the "Adding Artwork to a Collection" test.
3. Confirm that you are now on a page showing the selection details, including the same details displayed in the artwork details page and the description you wrote when selecting this artwork. 
4. Confirm that comments (or the ability to comment) is listed below the selection details, then add a comment.
5. Repeat steps 1-3 from Test Friend's profile. Confirm that your comment is displayed.



___
# Admin-User Tests
## Test Setup
1. Login as the test_admin user (username: test_admin, password: test_admin).
2. In the navigation bar, click on Admin.

### All Users
1. Confirm that all users are listed in the displayed users table.

### Create User
1. Click on the "Create User" button.
2. Create a new curator user with the username "new_user", first name "New", and last name "User".
3. Confirm that new_user is listed in the users table.
4. Confirm that you can either search for new_user or login as new_user.
5. Confirm that new_user's profile displays "New User" as their name.

### Update User
1. Navigate to Admin page.
2. Click on "new_user" in the users table.
3. Change the first name to "Changed".
4. Navigate to new_user's profile and confirm that their name is now "Changed User".

### Remove User
1. Navigate to Admin page.
2. Find new_user in the users table.
3. Click on the delete button for new_user.
4. Confirm that new_user's profile no longer exists.






