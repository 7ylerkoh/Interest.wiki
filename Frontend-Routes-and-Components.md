# Frontend Routes and Components

- General
  - `/`
    - `Splash`
  - `/login`
    - `SessionForm` - modal
  - `/register`
    - `SessionForm` - modal

- `/users`
  - `/users/:userId`
    - `followers` - modal
    - `followees` - modal
    - `/users/:userId/settings` - profile settings
    - `/users/:userId/edit` - home feed tuner
    - `/users/:userId/saved`
      - `/users/:userId/saved/boards`
        - `/users/:userId/saved/boards/edit`
      - `/users/:userId/saved/pins`
        - `/users/:userId/saved/pins/edit`
- `/create`
  - `/create/board`
    - `/create/board/edit`
  - `/create/pin`
    - `/create/pin/edit`
    - `/users/:userId/create`
      - `/users/:userId/create/board`
      - `/users/:userId/create/pin`
