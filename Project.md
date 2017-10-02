As per my experience, the actually movie watching step is just one part of the whole process of 'Movie' Entertainment. Sometime to fully understand and have a good taste on the movie, people need to search for some background material before the movie, and read some analysis after to acquire the gist.

This Web Application I will be creating, is some kind of forum for movie lovers to write movie review or related material and post to share it to others.The proposed solution uses OMDB api to generate movie items. Based on which users could write corresponding review, or movie related material. Users can also follow and like each other for some kind of user reviewing. Therefore new users know who has a good reputation and whose post are better.

### The potential domain objects are:
* Movie item: A movie is an object containing the basic information about movie like name, year,cast, abstract description about the movie.
* Collection of Movies: A list of movies.
* Movie Post: Movie review or background related material about the movie.

### Potential human users:
* registered user:  search for and add movie, review movie, post new post, follow other users
* administrator: manage users and movie post
* anonymous user: can only search for movie info, and view posts from registered users

### Potential goals users can achieve 
* registered user: 
  1. can search for basic movie information 
  2. can add movie to his/her own movie collection 
  3. can remove movie from the collection.
  4. can post new post
  5. can edit old post
  6. can delete old post
  7. can add other users as friend
  8. can delete other users from friend
### Relationship between different types of Users
  1. user can view other users' post
  2. user can add other users as friend
  3. user can remove other users from friends

### Relationship between users and domain objects
  1. user search for movie information
  2. user add movie to his/her own collection
  3. user post review about movie
  4. user view other posts about movie

### Relation between domain objects
  1. Movie is the basic item of the domain object
  2. Movie collection consists of lots of movies
  3. Posts are created based on each movie
