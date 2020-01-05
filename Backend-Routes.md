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

### `steps`
* `GET /api/projects/:id/steps` - returns steps on a project
* `GET /api/projects/:id/steps/:id` - returns step on a project
* `POST /api/projects/:id/steps` - creates a step on a project
* `PATCH /api/projects/:id/steps/:id` - edits a step on a project
* `DELETE /api/projects/:id/steps/:id` - removes a step on a project
