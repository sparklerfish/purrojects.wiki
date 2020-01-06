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
* `GET /api/comments` - returns comments on a project
* `GET /api/comments/:id` - returns comment on a project
* `POST /api/comments` - creates a comment on a project
* `PATCH /api/comments/:id` - edits a comment on a project
* `DELETE /api/comments/:id` - removes a comment on a project

### `steps`
* `GET /api/steps` - returns steps on a project
* `GET /api/steps/:id` - returns step on a project
* `POST /api/steps` - creates a step on a project
* `PATCH /api/steps/:id` - edits a step on a project
* `DELETE /api/steps/:id` - removes a step on a project