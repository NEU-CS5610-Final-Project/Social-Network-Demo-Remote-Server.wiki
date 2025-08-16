# Core API Endpoints Summary
## **Movie Data Endpoints**

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/tmdb/latest` | Get latest movies in TMDB |
| GET | `/api/tmdb/popular` | Get the trending movie |
| GET | `/api/tmdb/search` | Get the movie search result |
| GET | `/api/tmdb/poster` | Get the movie poster image url link |
| GET | `/api/tmdb/config` | Get the movie poster image config |
| GET | `/api/details/:did` | Aggregate movie details with local data |
| GET | `/api/tmdb/details/:did` | TMDB movie details proxy |

## **Social Feature Endpoints**

For current logged in user.

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/follow/:uid` | Follow a user |
| DELETE | `/api/follow/:uid` | Unfollow a user |
| DELETE | `/api/follow/:uid/follower` | Remove a follower (for deleted user follower) |
| GET | `/api/feed/following-reviews` | Get following feed |

## **Movie Interaction Endpoints**

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/liked/:mid` | Like a movie |
| DELETE | `/api/liked/:movieID` | Unlike a movie |
| POST | `/api/movievotes/:movieID` | Rate a movie |
| PUT | `/api/movievotes/:mvid` | Update movie rating |
| DELETE | `/api/movievotes/:movieID` | Delete current user's rate for movie |
| GET | `/api/movievotes/:movieID/count` | Get total rating count for the movie |
| GET | `/api/movievotes/:movieID/average` | Get the average users' rating for the movie |
| GET | `/api/movievotes/:movieID/currentUser` | Get current user's rating for the movie |

## **Review System Endpoints**

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/reviews` | Create a review |
| PUT | `/api/reviews/:rid` | Update a review |
| DELETE | `/api/reviews/:rid` | Delete a review |
| GET | `/api/reviews/movie/:movieID` | Get all reviews for movie |
| POST | `/api/reviewvote/:rvid` | Vote on a review |

## **User System Endpoints**

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/users/signin` | Try to sign in |
| POST | `/api/users/signup` | Try to sign up |
| POST | `/api/users/signout` | Sign out the current user |
| POST | `/api/users/profile` | Check the current sign in information |
| GET | `/api/users/profile/:uid` | Get the user profile data |
| PUT | `/api/users/:uid` | Update the user's profile data |
| PUT | `/api/users/:uid/password` | Update the user's password |
| DELETE | `/api/users/:uid` | Delete the user |
| GET | `/api/users/:uid/following` | Get the user's following list |
| GET | `/api/users/:uid/followers` | Get the user's follower list |
| GET | `/api/users/:uid/liked` | Get the user's liked list |
| GET | `/api/users/:uid/reviews` | Get the user's reviews list |
| GET | `/api/users/:uid/votedMovies` | Get the user's movie rating list |
| GET | `/api/users/:uid/votedReviews` | Get the user's review vote list |
| GET | `/api/users/search` | Get users search result |