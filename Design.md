                                                 Movie Theatre Booking System
                                              CS5200 Database Management Systems
                                                        Spring 2020

                                                       Harsh Janyani
                                               Naga Santhosh Kartheek Karnati
                                                       Vivek Kandregula
                                                  Srinath Neelakantan Iyer

1. **Introduction:**
Online movie ticket booking is widely used in our daily lives, it has made watching movies and booking tickets easy, convenient and on the go. Online ticket booking is a system which enables customers to browse and book movie tickets on the internet using a web browser. Customers find a movie they’re interested to watch by simply entering the movie’s name in the search bar and proceed to buy tickets. They can also perform other actions like checking movie ratings/reviews and leave comments on a particular movie.

2. **Problem Statement:**
Our aim is to build a similar web application that serves as an online movie ticket booking system. We will include the functionalities that a user can perform in the system as mentioned in the paragraph above. Each application has its own domain users and objects. The users and objects in our application are as follows:

2.1. **Domain Users:**
* **User:** 
User is a parent class. It consists of three child classes: Admin, Manager and Customer.

* **Admin:**
Admin is one of the roles in the system.Its main functions are to create, view  and edit domain users such as Managers , Customers and domain objects such as tickets and movies. 

* **Manager:**
Manager is one of the roles in the system.Its main functions are to create, view  and edit domain users such as Customers and domain objects such as tickets and movies. 

* **Customer:**
A customer can browse movies, book tickets, can cancel tickets if not needed, view movie ratings and finally leave comments about a particular movie. In order to book tickets, a new customer must create an account (sign-up) and login as a follow up to complete the process. An existing customer can simply login to book tickets for a movie.

2.2. **Domain Objects:**
* **Movie:** 
In our application, a movie has a movie name, show time, release date and genre, rating accompanied by the review of the movie. A customer can view or browse the numerous available movies. A movie has tickets which can be bought by customers. They are managed by a manager and an admin. 
* **Tickets:**
Once purchased by a customer, a ticket comprises the customer’s username, ticket type, seat number, section, movie name and movie time. Before a ticket is bought, a customer can look at the number of tickets available for a movie too. 
* **Comments:**
Customers can leave comments about a the movie theater.
* **Reviews:**
Customers can view rating/reviews of certain movie using the API.

3. **UML Diagram:**

[Project Report - UML Diagram](https://docs.google.com/document/d/1YHVHkMxu8diDXY0GizEl5oFlgKZj9hfmeOnUOWhMwf0/edit?ts=5e9d145c)

3.1. **Nouns that are candidate classes or attributes:**
* Classes and attributes are described with the form: Class_name(Attribute1, Attribute2…).
* Users(id, user_name, password)
* Admin()
* Customer (first_name, last_name, email, phone, dob)
* Manager(first_name, last_name, email, phone, dob)
* Movie(id, movie_name, movie_time, details, genre)
* Tickets(id, user_name, no_of_tickets, ticket_type, seat_no, section, movie_name, movie_time)
* Comments(id, user_name, comments)
* There is an enumeration class: Ticket Type

3.2. **Verbs as candidate relations between classes:**
* User books tickets
* Movie has tickets
* Manager manages movies
* Movie has reviews
* Customer reads reviews
* Customer writes comments
* Manager manages customer
* Above are the relations b/w classes in the final UML diagram.

3.3. **Generalization/Specialization:**
* Manager is a user
* Admin is a user
* Customer is a user
* Manager, Admin and Customer are special cases of users.

3.4. **Aggregations and compositions:**
* There is an aggregation b/w User and Ticket (a Ticket can exist even without a user).
* There is a composition b/w Movie and Ticket (a Ticket cannot exist without a movie).
* Aggregation b/w User and Ticket is a strong-weak (1-*) relation and the composition b/w Movie and Ticket is a strong-weak (1-*) relation.

3.5. **Data types of attributes:**
* Ticket type enumeration has values: Standard, Gold and Platinum.
* Refer to the UML diagram for data types of other attributes.


3.6. **Cardinality:**
* User books tickets: strong-weak (1-*)
* Movie has tickets: strong-weak (1-*)
* Manager manages movies: weak-weak (*-*)
* Movie has reviews: strong-weak (1-*)
* Customer reads reviews: strong-weak (1-*)
* Customer writes comment: strong-weak (1-*)
* Manager manages customer: strong-weak (1-*)
* Understand 1 to * relations as one class having multiple instances of the other class. 

4. **Conclusion:**
The movie-booking website was successfully implemented wherein a user can register and book/update the movie tickets and keep a track of it. All the registration information was saved in a database which can be accessed by an admin or the manager as they possess the ability to perform CRUD operations on the existing customers as well as on the domain objects (movies). This project made use of Java Server pages (JSP) based on JDBC and HTML for implementation as well as MySQL to store huge datasets of movies and helped us utilize and practice all the concepts we learnt throughout this course. This project is at a development stage which can still be improved by incorporating a payment gateway, hosting it on a remote server, building a better looking GUI etc. but it is the fundamental concepts that this project is built on and we hope to learn much more about database optimization and website development in the future.

