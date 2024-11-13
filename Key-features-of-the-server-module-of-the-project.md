## Server Structure: The Server 

The structure of the server encapsulates the main components of the application:

- Port number
- Database service
- User list
- Category list
- Post list
- Session ID

### Initialization

The NewServer() function creates a new instance of the Server structure.
It initializes the database connection and retrieves initial data (users, categories, posts)

### HTTP Server Configuration

Sets up an HTTP server with custom timeouts in case of prolonged user inactivity.
It also registers the defined routes using RegisterRoutes()

### Data Management

Manages user, category, and post data
Retrieves and stores data from/to the database

### Session Handling

Uses a predefined SESSION_ID for session management

### Error Handling

Implements error checking for database operations

### Route Registration

Allows for flexible route registration through the RegisterRoutes() method