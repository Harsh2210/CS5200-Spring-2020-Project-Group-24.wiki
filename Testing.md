**Installation and Configuration** :-

1. Download Eclipse IDE and while installing select this: Eclipse IDE for Java and Report Developers.
2. Download Tomcat v9.0
3. Clone/Download this project.
4. In Eclipse create a new Dynamic Web Project "MovieBooking". Set Target Run time as Apache Tomcat v9.0 
5. Copy and Replace the Web Contents folder from the downloaded project to the newly created Dynamic Web project. 
6. In Eclipse, navigate to Window-> Web Browser-> Chrome so that the project will directly open on the selected browser. 
   This should be manually done since the internal browser of Eclipse does not support few operations.
7. Before running the project run the SQL file to create all the tables. And use the movie.csv file provided to import data in the SQL tables.
8. Data can be imported by selecting the movie table from the list of tables in database. Then right click and select import data wizard. 
   Later select import from file as movie.csv and start the import process. This will import all the movies from csv to sql.
9. Open the project and right click the home.html file and click Run As->Run on Server.
10. If the above method does not work, then copy the link of the localhost:8080/MovieBookinh/Home.html and paste it any browser. 


**Username/Passwords for Users** :-

* Admin Login: admin/admin
* Customer Login: alice/alice or bob/bob
* Manager Login: charlie/charlie or dan/dan

**Testing** :-

1. A user related to another user : Manager can use CRUD function on Customers by logging as Manager. Customers can see other customers comments on "About us" page.
2. A user searches for a list of domain objects that match a criteria : Users can search any movies using the search bar on the "Now Showing" Page. If a movie is found, details for the same are seen in a table else if movie not found is seen.
3. A user views details of a particular domain object listed in the search results : Users can view details of movies by hovering over the movie name in the "Now Showing" page or Users can search any movies using the search bar on the "Now Showing" Page. If a movie is found, details for the same are seen in a table else if movie not found is seen.
4. A user views all domain objects related to the user : Customers can view list of movies in the "Now Showing" page and they can view their booked tickets by logging to their profile. Customers can also see other customers comments on "About us" page .Customers can also see reviews/rating of movie on "Reviews" page.
5. A user views all other users related to the user : Manager can see all registered customers and their bookings. Managers can perform CRUD operations on customers tickets and profiles.
6. A user related to a domain object : A customer can buy tickets and update/delete their tickets by logging to their profile. Managers can book tickets for a user and manager their tickets.
7. A domain object related to another domain object : One Movie has many tickets booked under it can be seen under view tickets.
8. An admin creates a user : Using the admin credentials, admin can login in and create Managers and Customers and update/delete their profiles.
9. An admin lists all users : Using the admin credentials, admin can login in and view all managers and customers by selecting the view managers or customers.
10. An admin edits/updates a particular user : Using the admin credentials, admin can login in and update Managers and Customers profile.
11. An admin removes a user : Using the admin credentials, admin can login in and delete Managers and Customers profile.