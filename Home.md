This Spring Boot app is the backend to a parkinglot app.
To run the app open a cmd, navigate to the root of the project via command line and execute the command "mvn spring-boot:run".
To be honest, I build this app on an old computer and the cmd doesn't work here, so if the above line doesn't work, just open the project in your favourite java code editor and run MyAppApplication.java from there (you will need Spring Boot for that).



Once the app is running, you can:

- view the database on http://localhost:8080/h2 (assuming H2 is installed on your pc). 
username: sa
password: 1234

- use Postman for get, post and put requests on http://localhost:8080.

The Parkinglot has 300 parking spaces. Spaces 1-100 are on the first floor, ect.
When a new vehicle enters the parking lot, it is added to the database alongside the information of the parking space(s) it occupies. If it requests to occupie an already occupied parking space, it will result in an error. A bus can only park on the first floor (spaces 1-100), and it occupies 4 adjacent spaces. A car occupies one space. Two motorbikes can occupie one space.
The cost of the parkinglot: 1st hour 3$, 2nd and 3rd hours 2$, 4th hour and above 1$ per hour.