# Backend Routes

## HTML

- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
- `GET /api/user` - used to receive all the articles of one user
- `POST /api/users` - sign up user to backend

### `session` 
- `GET /api/session` - restores signed in users
- `POST /api/session` - logs a user in
- `DELETE /api/session` - logs a user out

### `articles`
- `GET /api/articles/:id` - get info about one article
- `PATCH /api/articles/:id/update` - logged in user can change their own article
- `DELETE /api/articles/:id` - logged in user can destroy their own article

### `tags`
- `POST /api/tags` - add tag to article
- `DELETE /api/tags/:id` - remove tag from article

### `claps`
- `POST /api/claps/:` - clap an article
- `DELETE /api/claps/:id` - unclap an article
