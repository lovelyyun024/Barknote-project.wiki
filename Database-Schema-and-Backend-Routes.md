# Database Schema

![Untitled](https://github.com/lovelyyun024/evernote-clone/assets/65863771/dda8b6ca-22b7-430e-ad59-bbb5725a0a19)

# Backend Routes

**Users**
GET /api/users/
* Returns the information for all users

GET /api/users/:id
* Returns the information for one user

**Sessions**

GET /api/auth/
* Returns the information for the logged in user

POST /api/auth/signup
* Signs a new user up

POST /api/auth/login
* Logs in a user

DELETE /api/auth/
* Logs out a user