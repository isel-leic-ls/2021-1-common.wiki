## Goals ##

The Software Laboratory project is comprised by the analysis, design and implementation of an information system to manage movies and associated ratings and reviews. 
Its development is divided into 4 phases, with incremental requirements published before the beginning of each phase.

## Domain

* A _movie_ is characterized at least by a title and a release year. 
A movie may also have other attributes such as the genre, the set of cast and directors, and associated pictures.
Multiple movies can have the same title. However, no two movies released in the same year may have the same title.  

* A _rating_ is a number from 1 to 5 assigned to a movie.

* A _review_ is the evaluation of a movie by an movie critic. 
It is characterized by a review summary, the review complete text and a rating.

* A _user_ is caracterize by a name and an unique email.

## Management application

On the first phase, the interaction with the information system is done via the execution of commands on a console application.

If the application is executed with empty arguments, then it should enter into an interactive mode. In this mode, the application repeatedly reads a line from the standard input and executes the corresponding command. This repetition is stopped by the execution of the EXIT command.

If the application is called with arguments, then these are interpreted as a command. After the execution of the command defined by those arguments, the application must terminate.

Each command is defined using the following generic structure

```
{method} {path} {parameters}
```

where

* the `method` defines the type of action to perform (e.g. `GET` or `POST`).
* the `path` defines the resource on which the command is executed (e.g. `/users` or `/users/1500`).
* the `parameters` is a sequence of `name=value` pairs, separated by `&` (e.g. `name=First+Last&email=example@email.com`). The same name can appear multiple times.

Example: `POST /users name=First+Last&email=example@email.com` 

## Phase 1 requirements

For phase 1, the management application must support the following commands.

#### User Management

* `POST /users` - creates a new user, given the following parameters

  * `name` -  the user's name   
  * `email` - the user's unique email.

  This command returns the user's unique identifier.
 
* `GET /users/{uid}` - returns the details for the user identified by `uid`
   
* `GET /users` - returns the list of users.

#### Movies Management

* `POST /movies` - creates a new movie, given the following parameters
    * `title` - the movie's name.
    * `releaseYear` - the movie's release year.  

  This command returns the movie's unique identifier.

* `GET /movies` - returns a list with all movies.

* `GET /movies/{mid}` - returns the detailed information for the movie identified by `mid`.

* `POST /movies/{mid}/ratings` - submits a new rating for the movie identified by `mid`, given the following parameters
    * `rating` - integer between 1 and 5.

* `GET /movies/{mid}/ratings` - returns the rating information for the movie identified by `mid`.
This rating information include:
    * The rating average
    * The number of votes for each rating value

* `POST /movies/{mid}/reviews` - creates a new review for the movie identified by `mid`, given the following parameters
    * `uid` - user identifier 
    * `reviewSummary` - the review summary
    * `review` - the complete review
    * `rating` - the review rating

  This command returns the review unique identifier.

* `GET /movies/{mid}/reviews` - returns all the reviews for the movie identified by `mid`. The information for each review must not include the full review text.

* `GET /movies/{mid}/reviews/{rid}` - returns the full information for the review `rid` of the movie identified by `mid`.

* `GET /users/{uid}/reviews` - returns all the reviews made from the user identified by `uid`. The information for each review must not include the full review text.

* `GET /users/{uid}/reviews/{rid}` - returns the full information for the review `rid` made by the user identified by `uid`.

* `GET /tops/ratings` - returns a list with the movies, given the following parameters:
  * `n` - max number of movies to list;
  * `average` - two possible values:
    *  `highest`- movies with the highest average ratings
    *  `lowest`- movies with the lowest average ratings
  * `min` - minimum number of votes

### Other

* `EXIT /` - terminates the application.

## Path templates ##

In the previous command definitions, the command's path is defined by a _path template_, which is a string such as `/users/{uid}`, that simultaneously defines:
* A predicate over strings.
  * E.g. the string `/users/1500` satisfies the template `/users/{uid}`.
  * E.g. the string `/movies/123` does not satisfy the template `/users/{uid}`.
* A way to extract parameter values from a path that satisfies the predicate.
  * E.g. given the string `/movies/123/reviews/42` and the template `/movies/{mid}/reviews/{rid}`, then the _path parameter_ `mid` is `123` and the _path parameter_ `rid` is `42`.

## Non-functional requirements ##

The following non-functional requirements will be highly valued. 
* Readability.
* Testability, including on machines not belonging to the development team.

## Additional information ##

See [docs](https://github.com/isel-leic-ls/2021-1-common/tree/master/docs) for additional information about designing and implementing this application.

## Report

The phase 1 delivery must include a technical report, present in the repository `docs` folder, using the following [template](https://github.com/isel-leic-ls/2021-1-common/blob/master/docs/templates/tech-report-phase-1.md).


## Delivery date

The project must be delivery util November 7 (end of week 5), via the creation of a 0.1.0 tag on the GitHub repository. 