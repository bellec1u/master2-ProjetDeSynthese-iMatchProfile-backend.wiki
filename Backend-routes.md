## Candidate

* __GET__ `/imp/api/candidates` : the list of all candidates
* __GET__ `/imp/api/candidates/{id}` : one candidate identified by id

## Recruiter

* __GET__ `/imp/api/recruiter/{id}` : one recruiter

* __GET__ `/imp/api/recruiter/{id}/posts` : the list of posts created by a recruiter identified by id

## Post

* __GET__ `/imp/api/posts` : the list of all posts
* __GET__ `/imp/api/posts/{id}` : one post identified by id
* __POST__ `/imp/api/posts` : create one post
* __PUT__ `/imp/api/posts/{id}` : update one post
* __DELETE__ `/imp/api/posts/{id}` : delete one post