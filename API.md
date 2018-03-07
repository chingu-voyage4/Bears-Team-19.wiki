# The API
## Content
- Users API
- Projects API

## Format
For now the only format supported will be JSON.

# Users API
## Endpoints
- `/api/users`
- `/api/users/:id`

## Data
Proposed structure for user:
- `displayName`: string
- `name`: string
- `stack`: array of strings, similar to keywords in project
- `dateCreated`: date the account was created, read-only
- `projectsOwned`: array of projects they created
- `projectsJoined`: array of projects they joined as a team member
- `email`: string in email format
- `github`: string in url format?
- `dateFormat`: preferred format for displaying dates (do we need this?)

## HTTP requests
### `/api/users`
GET: get the list of all users. Is it needed?

### `/api/users/:id`
GET: get a user's details

POST: add a user

PUT: update a user

DELETE: delete a user - do we need this?

# Projects API
## Endpoints
- `/api/projects`
- `/api/projects/:id`

## Data
Structure of a project:
- `title`: string - not too long, should fit on one to two lines on screen
- `author`: should identify the user who created it
- `keywords`: array of strings
- `description`: text

## HTTP requests
### `/api/projects`

GET: get a list of all projects

### `/api/projects/:id`

GET: get a project

POST: add a project

PUT: update a project

DELETE: delete a project