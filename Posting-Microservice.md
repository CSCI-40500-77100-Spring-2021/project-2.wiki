# Microservice to allow user to perform CRUD (Create, Retrieve, Update, Delete) Operations on a Forum Post that they create through cUNITY.
Microservice is designed using Python Flask for the implementation and API, and uses SQLite from the SQLAlchemy library to maintain the database of user posts. 

![diagram](https://user-images.githubusercontent.com/43976085/118063233-a8811500-b366-11eb-9464-ca6e10256072.png)

# REST API Documentation
### endpoints 
#### /posts
GET: returns all the posts stored in JSON format. \
Response contains a JSON list of posts, each post contains a course, title, author, and content.

POST: allows user to create a new forum post. \
Parameters:
* "course": name of the course you are posting for, ex: "math100"
* "title": title of your post, ex: "Need Help with HW2" 
* "author": author of the post, ex: "John Smith" 
* "content": content of the post, ex: "Looking for someone to help me with math100, homework 2. I can't understand how to do addition."
 

#### /posts/{course} 
\ {course} must be a string \
GET: returns all posts that share the same course name

#### /posts/{post_id}
GET: returns a single post of the id specified
PUT: edits the information of the post with the specified {post_id} \
Optional Parameters: 
* "course" may be specified to be changed
* "title" may be specified to be changed
* "author" may be specified to be changed
* "content" may be specified to be changed

DELETE: deletes the forum post from the database \


# Microservices Characteristics
* Self-Contained: This microservice has no external dependencies, and works independent of our main cUNITY app. The data is managed in its own SQL database.
* Lightweight: Uses REST protocols for API interaction.
* Implementation-independent: Python Flask is used to write the microservice. Our main cUNITY app uses Javascript. 
* Independently deployable: Microservice is deployed on AWS Lambda independently of our main application. The API is publicly accessible.
* Business-oriented: Needed an easy and convenient way to allow users to make forum posts lightweight and quick.

# Data Consistency
The application's posts are cross referenced into the main MongoDB database that runs with our cUNITY app. This allows only authorized users to create posts that make it to the cUNITY page. 
Data from this microservice is not maintained to be consistent by another database.

# Calling the microservice
Our application calls the microservice synchronously in order to show the information from the database. By making synchronous calls, the user is not left with other options to make different calls. 

The Query Service REST API link is: https://cunityapi.herokuapp.com/ To communicate using curl, type curl -v  https://cunityapi.herokuapp.com/