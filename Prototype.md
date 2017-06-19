# User to User Relations
In order to test the relations between curator-users and artist-users, several tests will have to be performed. By creating two curator users and one artist user, all of the user relations can be demonstrated. Let's call the two curator users C1 and C2, and the artist user A1. At the start of the tests, none of the users have any relations/associations to each other.

### Scenarios
C1 signs in, searches for C2 by username, and adds C2 as a friend. C1 is now listed under C2's friends list, and C2 is now listed under C1's friends list.

C1 signs in, searches for A1 by name or artwork, and follows A1. A1 is now listed under C1's list of followed artists.

___
# User to Domain Object Relations
Users are related to domain objects in several ways. The following scenarios will use the same users as above (C1, C2, and A1), as well as the following domain objects: a collection, selection, artwork, and comment, to be referred to as COL, SEL, ART, and COM, respectively. 

### Scenarios
A1 creates a new artwork (ART), and it is now listed in his portfolio in his profile.

C1 creates a new collection (COL) and adds C2 as a curator. Both C1 and C2 have COL listed in their profiles as one of their collections. 

C2 is browsing artworks and finds ART. C2 creates a new selection (SEL) for COL of the artwork ART. SEL is now listed in COL.

C1 sees that C2 added SEL to COL. C1 wants to say something about ART, so C1 adds a comment (COM) to SEL. C2 views SEL and now sees not only ART and his personal description of ART (written when creating SEL (optional)), but also C1's COM.