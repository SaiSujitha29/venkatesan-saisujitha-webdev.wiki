### **Problem Statement**
   With so many movies releasing everyday endless genres, it has become increasingly difficult to find a movie of our taste. How many of us spend more time looking for a movie we might like rather than actually watching one? Most people spend weekends have gone by where we sat with our friends watching trailers after trailers trying to choose the right movie.     

I propose a solution by providing the platform which helps us narrow down our possible choices from the countless movies. The application will also support communication with other users to follow their ratings, reviews and suggest similar movies. This would be a useful feature since reading a movie review from a user with similar movie taste has a possibility of relating more than others. Following fellow users would mean that movies they have recently watched would show up in your news feed that could possibly be your next one! 

### **API**
  I will be using The Movie Database (TMDb) I found in programmable web [TMDb](https://www.programmableweb.com/api/movie-database-tmdb) . The TMDb API has great documentation [here](https://developers.themoviedb.org/3/getting-started). 

### **Domain Objects**
  The application will have at least three domain objects are movies, reviews and playlists that are grouped according the genres and custom tastes that could be created by users and also possibly the favorite actors they could follow.

### **Domain Users**
  The application will have at least three user objects are admins, user (Fans who are also critics) and anonymous user.

### **Users their Goals and Relations with the other objects**
  The users should be able to communicate with other users, follow actors or other users who have similar movie tastes. They should also be contributing to the site by writing their own share of reviews to the movies they have watched. A possible addition could be that the number of review they can see would depend on their active status and contributions to the page. So, there could be incentives as to providing good reviews and having a high follower number. Users are not only restricted to following other users, they could also follow actors to have their home feed updated when their favorite actor has a new movie. Anonymous user on the other hand will have relation with the movie and the reviews. They would have a restricted number of reviews they could read and not be able to save their search options. They would only be able to see a user's profile and not be able to follow them. Admins on the other hand will have access to view all the current users in the application and be able to create and delete users and their limitations in accessing the application.