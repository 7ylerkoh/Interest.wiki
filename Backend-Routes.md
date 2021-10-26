# Backend Routes
## HTML
- `GET /` `StaticPagesController#root`
## API Endpoints
`users`
- `GET /api/users` - user signup
- `GET /api/users/:id` - user information

`session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

`saved`*
- `GET /api/saved` - returns all saved content
- `GET /api/saved/:id` - returns specified saved content
- `POST /api/saved/` - create
- `PATCH /api/saved/:id` - edit
- `DELETE /api/saved/:id` - delete

*All saved content including those not specified to a board is aggregated into a saved board.
