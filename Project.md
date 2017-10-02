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
  7. can follow other users
  8. can unfollow other users
### Relationship between different types of Users


