### **Introduction**
   With so many movies being released everyday, it has become increasingly difficult to find a movie you like. The whole process can be somewhat overwhelming. Have you ever spent more time looking for a movie to watch rather than actually watching one? People tend to watch a handful of trailers blindly, hoping to find a movie they will like, but this is not always a successful endeavor. Sometimes the constant promotion of a movie by corporate businesses can hinder one’s ability to tell if they actually would like a movie or not.

###**Purpose statement**
  My partner and I propose a solution to this problem by providing a web application to which helps users narrow down their choices, and make the process more efficient. One effective way to make it easier would be to support communication between users, where users are given the ability to review movies and other users are able see these reviews and potentially write their own. Users with similar tastes could follow each other in order to further speed up the process. Sometimes, the continuous promotion material of a movie by corporate businesses can hinder one’s ability to tell if they actually would like a movie or not. It is far more reliable to trust the review of people who share similar tastes. We also thought it would be exciting to provide a space for actors to post about their upcoming, current, and previous movies. This would provide a more intimate relationship between fans (normal users) and celebrity users. Reviewers would have the ability to follow both other reviewers and celebrities, and vice versa.

### **API**
  I will be using The Movie Database (TMDb) I found in programmable web [TMDb](https://www.programmableweb.com/api/movie-database-tmdb) . The TMDb API has great documentation [here](https://developers.themoviedb.org/3/getting-started). 

### **Domain Objects**
  Our web application will have at least three domain objects: Movies, Reviews, Posts. All users will be able to query the API for movies. Reviewers will be able to review movies, but not post about them. The posting functionality will be given to Celebrities (or Actors), who will post about the movies they have been in. Celebrities can also review movies if they wish to.

### **Domain Users**
  The application will have at least three user objects: Admin, Reviewers, and Celebrities. We will also account for Anonymous Users who are not logged in/registered users of the web application.

(At least) Three goals “Reviewers” could accomplish using our website:
1. Search movies in the database and navigate to the details page
2. Follow other Reviewers or Celebrities
3. Write, edit, delete reviews about movies, given the movie a rating out of 5
4. View other posts and reviews

(At least) Three goals “Celebrities” could accomplish using our website:
1. Search movies in the database and navigate to the details page
2. Follow other Celebrities or Reviewers
3. Write, edit, delete posts about their upcoming movies, either a text, photo or video.
4. View other posts and reviews



### 1. **Users their Goals and Relations with the other objects**
  The users should be able to communicate with other users, follow actors or other users who have similar movie tastes. They should also be contributing to the site by writing their own share of reviews to the movies they have watched. A possible addition could be that the number of review they can see would depend on their active status and contributions to the page. So, there could be incentives as to providing good reviews and having a high follower number. Users are not only restricted to following other users, they could also follow actors to have their home feed updated when their favorite actor has a new movie. Anonymous user on the other hand will have relation with the movie and the reviews. They would have a restricted number of reviews they could read and not be able to save their search options. They would only be able to see a user's profile and not be able to follow them. Admins on the other hand will have access to view all the current users in the application and be able to create and delete users and their limitations in accessing the application.