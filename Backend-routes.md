## Authentication

* __POST__ `/imp/api/login` : get an authentication token after providing proper credentials

## Candidate

* __GET__ `/imp/api/candidates` : the list of all candidates
* __GET__ `/imp/api/candidates/{id}` : one candidate identified by id
* __GET__ `/imp/api/candidates/{id}/offers` : 
* __POST__ `/imp/api/candidates/{id}` : 
* __PUT__ `/imp/api/candidates/{id}` :
* __PUT__ `/imp/api/candidates/{id}/offers` :
* __DELETE__ `/imp/api/candidates/{id}` :
* __DELETE__ `/imp/api/candidates/{id}/offers` :

## Recruiter

* __GET__ `/imp/api/recruiters` : the list of all recruiters
* __GET__ `/imp/api/recruiters/{id}` : one recruiter
* __GET__ `/imp/api/recruiters/{id}/posts` : 
* __POST__ `/imp/api/recruiters` : 
* __POST__ `/imp/api/recruiters/{id}/posts` :

## Post

* __GET__ `/imp/api/posts` : the list of all posts
* __GET__ `/imp/api/posts/{id}` : one post identified by id
* __GET__ `/imp/api/posts/{id}/bySkills` : 
* __GET__ `/imp/api/posts/{id}/candidatebyMandatorySkills` : 
* __GET__ `/imp/api/posts/{id}/associatedCandidate` : 
* __GET__ `/imp/api/posts/{id}/isMyPost` : 
* __POST__ `/imp/api/posts/{id}/associatedOneCandidate` : 
* __PUT__ `/imp/api/posts/{id}` : update one post
* __DELETE__ `/imp/api/posts/{id}` : delete one post

## Skills

* __GET__ `/imp/api/skills` : the list of all skills

## Conversations

* __GET__ `/imp/api/conversations/forUser/{id}` : all conversations availables for an user identified by id
* __POST__ `/imp/api/conversations/{id1}/{id2}` : create a new message from user id1 to user id2
* __POST__ `/imp/api/conversations/{idUser}/ownerOf/{idPost}` : create a new message from user idUser and the owner of the post idPost

## Notifications

* __GET__ `/imp/api/notifications/user/{id}` : 
* __PUT__ `/imp/api/notifications/{id}` : 
