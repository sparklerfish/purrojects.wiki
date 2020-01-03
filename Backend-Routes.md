# Backend Routes

## HTML

* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of projects and comments
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `projects`
* `GET /api/projects` - returns relevant projects
* `GET /api/projects/:id` - returns project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edits a project
* `DELETE /api/projects/:id` - removes a project

### `comments`
* `GET /api/projects/:id/comments` - returns comments on a project
* `GET /api/projects/:id/comments/:id` - returns comment on a project
* `POST /api/projects/:id/comments` - creates a comment on a project
* `PATCH /api/projects/:id/comments/:id` - edits a comment on a project
* `DELETE /api/projects/:id/comments/:id` - removes a comment on a project

### `keywords`
* `GET /api/projects/:id/keywords` - returns keywords on a project
* `GET /api/projects/:id/keywords/:id` - returns keyword on a project
* `POST /api/projects/:id/keywords` - creates a keyword on a project
* `DELETE /api/projects/:id/keywords/:id` - removes a keyword on a project
