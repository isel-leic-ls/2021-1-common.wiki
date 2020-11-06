## Introduction ##

This document describes the requirements for the second phase of the Software Laboratory project.

## Requirements ##

### Command request structure ###

On phase 1, the command request structure was composed by three components: method, path and parameters.

~~~
{method} {path} {parameters}
~~~

For phase 2, this structure is added with a new _optional_ component, called _headers_, placed after the path and before the parameters.

~~~
{method} {path} {headers} {parameters}
~~~

The headers component is composed by a sequence of name-value pairs, where each pair is separated by the '|' character. 
The name is separated from the value by the ':' character.
An example is

~~~
accept:text/plain|file-name:movies.html
~~~

### Multiple visualisation formats ###

All the `GET` method commands must support the `accept` header, defining the format for the outputted representation:

* `text/plain`- plain text, similar to what was used in the first phase.
* `text/html` - Hypertext Markup Language (HTML).

An usage example is `GET /movies accept:text/html`

If the `accept` header is absent, then the `text/plain` format should be used.

The `GET` methods must also support the `file-name` header, defining the file system location for the outputted representation.
If this header is absent, then the representation is written into the standard output.

### Paging ###

The `GET \movies` command should support _paging_, i.e., the ability to return a subsequence of the original sequence.
This paging is defined by two parameters (name-value pairs in the `parameters` list):

* `top` - length of the subsequence to return.
* `skip` - start position of the subsequence to return.

Both these parameters are optional.
For instance the command `GET /movies accept:text/html skip=6&top=3` returns the movies subsequence starting at the seventh movie and ending on the ninth movie, using the HTML format.

### Additional Commands ###

* `OPTION /` - presents a list of available commands and their description.

* `DELETE /movies/{mid}/review/{rid}`- deletes the review with `rid` made to the movie with `mid`

## Report ##

The technical report created for phase 1 should be updated and/or extended with the relevant technical information.
The sections developed for phase 1 can be improved or changed.
There should **not** be a separate report for phase 2.
The goal is to have a single report, updated through all the project phases.

There isn't any template for phase 2.

## Delivery date ##

The phase 2 must be delivered until the end of week 8 (28 November), via the creation of a 0.2.0 tag on the GitHub repository.
