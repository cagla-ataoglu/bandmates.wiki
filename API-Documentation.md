# API documentation of microservices
- [auth](https://github.com/cagla-ataoglu/bandmates/wiki/API-Documentation#auth)
- profile
- post
- gig
- follow
- message

***

## Auth
### signup
**Request:**
```
username: must be an unique string
password: must be over 8 characters and include an uppercase letter, a lowercase letter, a number and a symbol
email: must be a valid email address
```
### signin
**Request:**
```
username: an existing username
password: the correct password
```
**Response:**
```
tokens: the authentication tokens
```
### validate
**Request:**
```
token: the authentication token
```
**Response:**
```
user_info: the decoded token
```
### change_password
**Request:**
```
access_token: the authentication token
old_password: the correct old password
new_password: the new password, subject to the same limits as the old one
```