### Software Engineering - Library Reservation System
***

1. Topic
2. Requirement analysis
3. System modeling
4. Architectural Design
5. Implementation
6. Demo
7. Testing
8. Members
***

1. Topic
* "Library Program"
* A program that systematically manages loans and returns for users. <br>
It allows librarians to manage libraries conveniently.<br>
This topic was selected to provide convenience and help users manage their books.
***

2. Requirement analysis
* Functional Requirement
* ![1](https://user-images.githubusercontent.com/67234937/121791889-ba85fa00-cc29-11eb-819d-6e25c288dde0.jpg)

* Non-functional Requirement
<br> a. Usability
<br> It will organize a simple UI so that users can see the program functions briefly. 
<br> In addition the server of the program will be built separately, reducing size and data of program.
<br><br> b. Reliability
<br> Programs used by users and administrators in this program are separated from each other.
<br> For the stability of the program we used a tool like Jmeter. This allowed us to test a lot of   
concurrent connections and constantly modify the code.
<br><br> c. Performance
<br> Searching for books and displaying search information should be done within 5 seconds. 
<br> In addition, the user’s information, book loan / return status, and changes in the book DB are   
immediately reflected on the database server.
***

3. System Modeling
* Scenarios
* <img width="395" alt="2" src="https://user-images.githubusercontent.com/67234937/121791957-54e63d80-cc2a-11eb-83c8-3cf0db7a1ef2.PNG">

* Interaction models
* ![3](https://user-images.githubusercontent.com/67234937/121791958-5a438800-cc2a-11eb-8817-21edf1e51f17.png)
* ![4](https://user-images.githubusercontent.com/67234937/121791959-5f083c00-cc2a-11eb-8974-198fb24f4630.png)

* Structure models
* ![5](https://user-images.githubusercontent.com/67234937/121791961-63ccf000-cc2a-11eb-9a26-592219340665.jpg)

* State model
* User <br> ![6](https://user-images.githubusercontent.com/67234937/121791965-67607700-cc2a-11eb-9b76-09869df16767.png)
* Administrator <br> ![7](https://user-images.githubusercontent.com/67234937/121791975-7b0bdd80-cc2a-11eb-8cf5-32548990002a.png)

***
4. Architecture Design
* ![8](https://user-images.githubusercontent.com/67234937/121791985-a0005080-cc2a-11eb-89b1-94dcced3344d.png)
* ![9](https://user-images.githubusercontent.com/67234937/121791990-a7275e80-cc2a-11eb-9242-5322eceaab94.png)

***
5. Implementation
* ## Android Studio + MySQL
* User <br> 
* Administrator <br>  


