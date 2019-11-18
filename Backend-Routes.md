## API Endpoints
### `users`
* `GET /api/users/current` - returns the current logged-in user if there is one
* `POST /api/users/register` - sign up a new user
* `POST /api/users/login` - log in
* `DELETE /api/users/logout` - log out
### `snippets`
* `GET /api/snippets` - returns all snippets
* `POST /api/snippets` - create/save a snippet
* `GET /api/snippets/user/:user_id` - returns all public snippets created by a particular user
* `GET /api/snippets/:id` - returns a particular snippet
* `PATCH /api/snippets/:id` - edit a snippet (creator of snippet)
* `DELETE /api/snippets/:id` - delete a snippet (creator of snippet)
### `comments`
* `GET /api/comments/snippet/:snippet_id` - returns all comments on a snippet
* `POST /api/comments` - post a comment on a particular snippet
* `PATCH /api/comments/:id` - edit a comment (author of comment)
* `DELETE /api/comments/:id` - remove a comment (author of comment AND owner of snippet)
### `favorites`
* `GET /api/favorites/user/:user_id` - returns all snippets favorited by a particular user
* `POST /api/favorites/snippet/:snippet_id` - favorite a snippet
* `DELETE /api/favorites/snippet/:snippet_id/` - favorite a snippet
### `claps`
* `POST /api/claps/snippet/:snippet_id` - clap (like) a snippet
* `DELETE /api/claps/snippet/:snippet_id` - unclap a (unlike) snippet
### `fan` (follow)