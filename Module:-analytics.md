Module: Analytics

The Notary project contains an `analytics` module for generating and analyzing data about the web site and server.

## Function tracking/Logging

Decorator: `@analytics.trace`

Every time a page is loaded or an API call is made, the arguments that were passed in and the returned value were saved. If the function raised an error, that error is noted and then then error is reraised. The functionality of this will be expanded, including into timing the functions.

## Runtime unittest coverage 
#### not yet implemented

Decorator: `@analytics.test([<list of valid returns>])`

When a function is called, the response is compared to a list of possible JSON validation schemas. The test passes if it matches one of the schemas, otherwise it fails. I'd like to combine this with the coverage module to have a continually updating estimate of test coverage based on these run time tests.

## Image based page-load tracking
#### not yet implemented

In the base.html file, include a 1 pixel by 1 pixel image. Every time a user loads the image, record what user (cookie) requested the image, and which page it was loaded from. This may be implemented by using similar functionality to the `@analytics.trace` decorator on a static-file delivery route.

# Client Side/Javascript

## User Timer
#### not yet implemented

Keep track of how long a page is loaded for a user, and use that to estimate the pages that are important to a user.

## Click Tracking
#### not yet implemented

Use onclick methods to track where a user is acting within a page, with the end goal of trying to find ways to offer help to a user that seems lost on the site for example.
