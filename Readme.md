# **Registration Form Deployment**


## **Introduction :**
Registration Form Deployment is a basic web application project that demonstrates how a user registration form is hosted and executed on a cloud server. The application allows users to enter their details through a web form, which is processed using server-side scripting and stored in a database. This project helps in understanding web server configuration, backend processing, and real-time deployment using cloud technologies.

![](./img/ChatGPT%20Image%20Dec%2016,%202025,%2006_38_01%20PM.png)

---

## **Project Objective :**

This project aims to design and deploy a simple registration form on a cloud server using AWS EC2. It focuses on hosting a PHP-based form with the Nginx web server and securely storing user registration data in a MySQL/MariaDB database. The project also demonstrates basic server configuration, database connectivity, and deployment of a web application in a cloud environment.


---

## **Technologies Used :** 
* AWS EC2 – Cloud server for deployment
* Amazon Linux – Server operating system
* Nginx Web Server – Hosting the application
* MySQL / MariaDB – Database to store user details
*  PHP – Backend form processing
* HTML – Registration form structure
---


## **Deployment Steps :**

## **Step 1 :**
* Launch an AWS EC2 instance and connect to it using SSH.<br>
![](./img/Screenshot%202025-12-15%20183817.png)

---

## **Step 2 :**
* Update system packages<br> < sudo yum update >


---

## **Step 3 :**
* Install Required Software<br>
__1. Install Nginx :__<br> < sudo yum install nginx -y > <br> < sudo systemctl start nginx > <br> < sudo systemctl enable nginx > <br>
__2. Install MariaDB :__ <br> < sudo yum install mariadb-server -y > <br> < sudo systemctl start mariadb-server > <br> < sudo systemctl enable mariadb-server > <br>
__3. Install PHP :__<br> < sudo yum install php-fpm -y > <br> < sudo systemctl start php-fpm > <br> < sudo systemctl enable php-fpm > <br> 

---

## **Step 4 :**
* Navigate to the HTML directory and create the following files:<br> 
1. signup.html – Registration form page

![](./img/ss%202.jpg) <br>

2. submit.php – Submission confirmation page

![](./img/Screenshot%20(55).png)

![](./img/Screenshot%20(56).png)

---

## **Step 5 :**
* Access the database using the command:<br>< sudo mysql > <br>This will open the MySQL command-line interface.

---

## **Step 6 :**
* Change the root user password with the following command:<br> < ALTER USER 'root'@'localhost' IDENTIFIED BY 'root'; >

---

## **Step 7 :**
* Create a database named FCT and select it for use:<br>< CREATE DATABASE FCT; >
< USE FCT; >

---

## **Step 8 :**
* Create a table named student in the FCT database to store registration data.<br>
< create table student(id int primary key auto_increment , name varchar(15), email varchar(50), website varchar(300), comment varchar(300), gender varchar(15), unique(email)); >

---

## **Step 9 :**
* Show tables and describe the student table to verify :<br> 
* After that Exit the MySQL Command Line using exit command  <br>

![](./img/Screenshot%202025-12-15%20192315.png)<br>

---


## **Step 10 :**
* Install the PHP MySQL connector:<br> < sudo yum install php8.4-mysqlnd.x86_64 -y >

---

## **Step 11 :** 
* Restart services to apply changes: 
< sudo systemctl restart nginx > 
< sudo systemctl restart php-fpm >

---

## **Step 12 :**
* Access the public IP of the server in a web browser to open the registration page<br>
![](./img/Screenshot%202025-12-15%20191310.png)
<br>
* Submit the registration form.<br>
![](./img/Screenshot%202025-12-15%20191339.png)

---


## **Step 13 :** 
* Check the database for updated entries:
< sudo mysql -u root -p > 
< USE FCT; >
< SELECT * FROM student; > <br>
![](./img/Screenshot%202025-12-16%20174251.png)<br>

---

## **Conclusion :** 
This project successfully demonstrates how to deploy a functional registration form on a cloud server. Users can submit data through the form, which is securely stored in a database. The project provides hands-on experience with server setup, PHP-MySQL integration, Nginx configuration, and basic cloud deployment, making it an excellent learning project.

---