# API documentation of microservices
- [auth](https://github.com/cagla-ataoglu/bandmates/wiki/API-Documentation#auth)
- [profile](https://github.com/cagla-ataoglu/bandmates/wiki/API-Documentation#profile)
- [post](https://github.com/cagla-ataoglu/bandmates/wiki/API-Documentation#post)
- [gig](https://github.com/cagla-ataoglu/bandmates/wiki/API-Documentation#gig)
- [follow](https://github.com/cagla-ataoglu/bandmates/wiki/API-Documentation#follow)
- [message](https://github.com/cagla-ataoglu/bandmates/wiki/API-Documentation#message)

### update_looking_for_members
**Request:**
```
username: username of the band
looking_for_members: boolean flag
```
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

***

## Profile
### create_musician_profile
**Request:**
```
username: username of the new user
display_name: display name of the user
location: location of the user
```
### create_band_profile
**Request:**
```
username: username of the new user
display_name: display name of the user
location: location of the user
```
### get_profile
**Request:**
```
username: username of the user
```
**Response:**
```
profile: profile of the user with the given username
```
### update_display_name
**Request:**
```
username: username of the user
display_name: new display name
```
### update_location
**Request:**
```
username: username of the user
location: new location
```
### add_genre
**Request:**
```
username: username of the user
genre: new genre
```
### remove_genre
**Request:**
```
username: username of the user
genre: genre to be removed
```
### add_instrument
**Request:**
```
username: username of the musician
instrument: new instrument
```
### remove_instrument
**Request:**
```
username: username of the musician
instrument: instrument to be removed
```
### add_member
**Request:**
```
username: username of the band
genre: new member
```
### remove_member
**Request:**
```
username: username of the band
genre: member to be removed
```
### update_looking_for_gigs
**Request:**
```
username: username of the musician
looking_for_gigs: boolean flag
```
### update_looking_for_members
**Request:**
```
username: username of the band
looking_for_members: boolean flag
```
### search_profiles_by_prefix
**Request:**
```
prefix: the search query
```
**Response:**
```
profiles: profiles with the given prefix in their username
```

***

## Post
### create_post
**Request:**
```
content: the image or video to be uploaded
description: description to be added to the post
```
**Response:**
```
post: the created post
```
### get_post_by_id
**Request:**
```
post_id: id of the post
```
**Response:**
```
post: the post with the given id
```
### download_post_content
**Request:**
```
post_id: id of the post
```
**Response:**
```
content: the content of the post with the given id
```
### display_posts
**Response:**
```
posts: all posts in the database
```
### clear_all_posts
### delete_post
**Request:**
```
post_id: id of the post
```
### edit_post_description
**Request:**
```
post_id: id of the post
description: new description
```
### get_posts_by_usernames
**Request:**
```
usernames: list of usernames
```
**Response:**
```
posts: posts from users with the given usernames
```

***

## Gig
### post_gig
**Request:**
```
gig_name: name of the gig
date: date the gig will happen
band_username: username of the band performing the gig
venue: venue of the gig
genre: main genre of the gig
looking_for: instrument that the gig needs
```
### get_gig_postings
**Response:**
```
posts: all gig postings
```
### get_gig
**Request:**
```
gig_id: id of the gig
```
**Response**
```
gig: the gig with the given id
```
### update_gig
**Request:**
```
gig_id: id of the gig
update_data: the gig data to be updated
```
### delete_gig
**Request:**
```
gig_id: id of the gig
```

***

## Follow
### send_follow_request
**Request:**
```
follower: an existing user's username
following: an existing user's username
```
### get_follow_requests
**Request:**
```
username: username of the user
```
**Response:**
```
requests: a list of the follow requests belonging to user
```
### create_follow
**Request:**
```
follower: an existing user's username
following: an existing user's username
```
### delete_follow
**Request:**
```
follower: an existing user's username
following: an existing user's username
```
### get_followings
**Request:**
```
username: username of the user
```
**Response:**
```
followings: a list of usernames being followed by the given user
```
### get_followers
**Request:**
```
username: username of the user
```
**Response:**
```
followers: a list of usernames who are following the given user.
```

***

## Message
### received_message
**Request**
```
action: action to be taken. can be either join, leave, or message
chat_id: id of the chat to be join, leave or send a message to
username: username of the sender
message: text content of the message
```
### create_chat
**Request**
```
usernames: list of usernames of users to form the chat
chat_name: name of the chat
is_group: boolean flag, whether the chat is a group or not
```
**Response**
```
chat_id: id of the created chat
```
### get_user_chats
**Request**
```
username: username of the user
```
**Response**
```
chats: list of chats that the user is a part of
```
### get_messages
**Request**
```
chat_id: id of the chat
```
**Response**
```
messages: list of messages in the chat
```