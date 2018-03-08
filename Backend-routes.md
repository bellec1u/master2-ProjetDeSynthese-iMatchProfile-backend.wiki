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

* __GET__ `/imp/api/recruiter` : the list of all recruiters
* __GET__ `/imp/api/recruiter/{id}` : one recruiter

## Post

* __GET__ `/imp/api/posts` : the list of all posts
* __GET__ `/imp/api/posts/{id}` : one post identified by id
* __POST__ `/imp/api/posts/newPostFor/{id}` : add one post for the recruiter id
* __PUT__ `/imp/api/posts/{id}` : update one post
* __DELETE__ `/imp/api/posts/{id}` : delete one post