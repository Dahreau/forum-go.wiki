The code implements a database interaction service using SQLite. It provides methods for creating, retrieving, updating, and deleting users, posts, comments, and categories.

# Key points:
The project uses a database/sql package for database operations, it implements Service interface for consistent database interactions as well as
utilising SQLite with foreign key support.

## User Management
It is possible via database interactions to create and retrieve users, find users by their email adress or username as well as updating and deleting said information.
The user sessions are managed using nullable fields

## Post and Comment System
Like for the users it is possible to add, retrieve, edit and delete posts and their contents, it is also possible within a post to handle comment posting and comment deletion.
The project includes a voting system so that user can up or downvotes posts and comments by liking or disliking them.

## Category Management
Same as before it is possible to add, retrieve, edit and delete categories, these categories can be chosen upon the creation of a post, as such the categories and posts tables are associated through a junction table named PostCategory.

## Data Modeling
Data modeling defines structures for the tables of the database respectively User, Post, Comment, Category, and all junction and related entities.
For the mapping of the database, embeded structures are used.

## Health Checks
Health checks have been implemented for database connection status in order to provide various statistics like open connections, wait events, and connection closures allowing us to track essential data to the good working of the database.

## Error Handling and Logging
In case of an unwanted error, proper error handling throughout the database service has been implemented, it allows for a more precise error message for an ulterior correction.
It primarly uses logging for important operation and errors/error messages.

## Code Organization
To organize the logic of the code we split it into a service layer.
It uses dependecy injection for database connection management.