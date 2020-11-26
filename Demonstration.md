# Demonstration Guide #

## Steps to reproduce in the phase 2 demonstration

Each group will have a maximum of 10 minutes for their demonstration.

1. Clone the group repo to a new folder.
1. Checkout the phase 2 tag (`0.2.*` tag).
1. Use gradle to clean and build the project.
1. Use gradle to clean and build the project again.
1. Run `OPTION /` command directly from the console (not from inside the application nor from the IDE). Ensure the application ends after showing the available commands.
1. List movies directly from the console. Ensure the application ends after showing an empty list.
1. Start the application without any parameters and execute the following commands from inside the application.
1. Create three movies
1. Try to add another without a releaseYear
1. Show the details of the first movie
1. List all movies, for each one of the following options: 
	* `text/plain` - output directly to the console.
	* `text/html` - output to a file.
1. Submit ratings for the first movie added:
	* rating 3 - 1 vote
	* rating 5 - 3 votes
	* try rating 7
1. Show the rating average and the number of votes for each rating value of the previous movie
1. Create two users
1. Create two reviews for the second movie, with rating values 1 and 4
1. List all reviews for the second movie using the `text/plain` format
1. List the two movies with the highest average raking using the `text/plain` format
1. List all movies using the `text/plain` format using a page of length 2, going through all the pages.
1. Exit the application.