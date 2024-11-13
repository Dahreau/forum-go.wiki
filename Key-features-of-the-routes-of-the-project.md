# Overview

The routes.go file is a crucial component of the forum application's server-side logic. It defines the routing structure for handling various HTTP requests, mapping them to appropriate handlers, and managing authentication.

## Key Features
### 1. HTTP Handler Registration

The main function RegisterRoutes() creates an http.ServeMux instance and registers all the routes for the application:

```
func (s *Server) RegisterRoutes() http.Handler {
    mux := http.NewServeMux()
    // ... route registrations ...
    return s.authenticate(mux)
}
```

This centralized approach allows for easy management of all routes in one place allowing to clearly and easily change routes if ever necessary.

### 2. Asset Handling

We have included special handling for the different static assets of the file :

```
mux.Handle("/assets/", http.StripPrefix("/assets/", http.FileServer(http.Dir("./assets"))))
```

This ensures that all requests starting with /assets/ are served from the ./assets directory.

### 3. Authentication

The RegisterRoutes() function returns the result of calling s.authenticate(mux), indicating that all routes require authentication:

```
return s.authenticate(mux)
```

This ensures that only authenticated users can access most parts of the forum.

### 4. Comprehensive Route Coverage

The file includes handlers for a wide range of functionalities:

- User management (/login, /register, /logout)
- Post management (/posts/create, /posts/delete/{id})
- Comment management (/comment/delete/{id}, /comment/edit/{id})
- Category management (/categories/add, /categories/delete/{id})
- Admin panel (/adminPanel)
- Reporting (/report)

Each of these routes corresponds to specific functions within the Server struct, ensuring a clear separation of concerns.
This separation allows to easily work and eventually correct specific routes.

### 5. Custom Handlers

Several custom handlers are defined, such as:

```
func (s *Server) HomePageHandler(w http.ResponseWriter, r *http.Request)
```

These handlers manage the logic for each route, including data retrieval from the database and rendering of appropriate templates.

### 6. Error Handling

The code includes basic error handling within handlers, ensuring robustness:

```
if err != nil {
    http.Error(w, err.Error(), http.StatusInternalServerError)
    return
}
```

The above error message is a general use case error handling message but some more specific error handling has also been included for some of the more precise error we might encounter.

### 7. Redirects

The code uses redirects for various actions, such as after login/logout or when voting on posts:

```
http.Redirect(w, r, "/post/"+postID, http.StatusSeeOther)
```

This improves user experience by guiding them to relevant pages after actions or coming back to a previous page easily for ergonomic purposes ensuring a pleasant user experience throughout the forum website.

### 8. Health Check

Similarly to most key features of the project, an health check endpoint is implemented:

```
func (s *Server) healthHandler(w http.ResponseWriter, r *http.Request)
```

This allows for monitoring the application's status by tracking the essential data that runs the forum.

***

In conclusion, routes provids a comprehensive routing structure for the forum application, ensuring secure access control, efficient handling of various functionalities, and a smooth user experience. Its modular design makes it easy to maintain and extend as the application grows.