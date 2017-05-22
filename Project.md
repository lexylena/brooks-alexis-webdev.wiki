# Project Description

## Problem Statement
Expanding one's knowledge of art history often seems like a daunting task for those who are not experts in the field. Learning about the most well renown masterpieces could entail a great deal of unguided, independent research, and this makes exploring the art world independently sometimes difficult. 
Modern day artists also often struggle to gain publicity and meet potential buyers for their artwork.

## Proposed Solution
In order to make art more easily accessible to the general population, this project will both provide information about the greatest masterpieces in French museums (provided by the [Images d'Art API](http://api.art.rmngp.fr/)) and allow present day artists to exhibit or display their work to other artists and art enthusiasts. It will allow those who wish to learn more about art discover other art that they may also enjoy. Users will be able to save specific artists and works (paintings, photographs, sculptures, etc.) as favorites and easily search/browse other similar works. They can also potentially buy artwork from other users who are artists. As a whole, this project will serve as an easier way for art enthusiasts to enjoy art and share their love for art with other users.

### Domain Objects
Main domain objects would include artwork, author/artist, style, and period. A piece of artwork has an author/artist (or possibly multiple authors if the work is collaborative). Each author/artist has many works. Each work has an artistic style (e.g. impressionism, cubism, dada, etc.), and each artist may have one or more styles. Each work and each artist has one period (when that work was made), and each period has many artists, works, and styles (although styles are usually mainly within a single period). 

Other potential domain object could include medium, collection, location (where the work currently is), and geography (where the work was originally made).

### Human Users
There could be three potential kinds of human users: anonymous users, regular users/art enthusiasts, and artists.

Anonymous users would be able to search the database of artworks, being able to search for a specific work or artist, or browse works based on some filter, such as exploring only cubism works or only artists from the Renaissance period. They could also search for specific users and view their profiles. If viewing the profile of an artist user, they would be able to view their works. If viewing a regular user's profile, an anonymous user would be able to view their artistic preferences, such as any works or artists they have saved as favorites.
An anonymous user would be able to look up information about specific works, see what other users (regular and artist users) saved as favorites, and potentially browse for current works that artists are selling. However, an anonymous user would not be able to contact other users or save any works or authors/artists as favorites.

Regular users (art enthusiasts) would be able to do everything the anonymous user could do. They would also be able to save specific works or artists as favorites. They could have other users as "friends", or possibly just "follow" other users, and then be able to see what works, artists, styles, etc. other users are exploring or are interested in. Regular users would also be to contact artist users in order to inquire about buying one of their works. 

Artist users would have all of the same capabilities of anonymous users and regular users. Additionally, artist users would be able to upload images of their own work and add it to the art database. In this way, the artist user could also become an author/artist domain object. They would also be able to advertise their work to potential buyers (other users).