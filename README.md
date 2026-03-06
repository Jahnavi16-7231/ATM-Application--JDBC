🏧 ATM Application using JDBC (Console-Based)


📌 Project Description
This is a console-based ATM mini project developed using Java and JDBC. The application demonstrates how Java connects to a MySQL database using JDBC to securely store, retrieve, and update user account data such as account number, PIN, and balance. This project focuses purely on backend logic and database connectivity, with no frontend/UI.

🎯 Objective
The main goal of this project is to understand:

How JDBC works

How Java interacts with a relational database

How to perform CRUD operations using SQL

How banking operations are handled at the backend level


🛠️ Technologies Used

Java

JDBC (Java Database Connectivity)

MySQL

VS Code

Git & GitHub

MySQL Connector/J 9.6.0


🗄️ Database Connectivity (JDBC)
The application uses JDBC API to connect Java with MySQL:

Database credentials are securely accessed using environment variables: DB_URL, DB_USERNAME, DB_PASSWORD

DriverManager is used to establish the database connection

PreparedStatement is used to prevent SQL Injection


📋 Features

✔ Create a new bank account

✔ Check account balance

✔ Deposit money

✔ Withdraw money

✔ PIN-based authentication

✔ Data stored permanently in MySQL


🧾 Database Table Structure

    sqlCREATE DATABASE atmdb;

    USE atmdb;

    CREATE TABLE atm (
    acc_no  INT PRIMARY KEY,
    name    VARCHAR(50),
    pin     INT,
    balance DOUBLE
    );

⚙️ How the Application Works

User selects an option from the ATM menu

Java application takes input using Scanner

JDBC connects to the MySQL database

SQL queries are executed using PreparedStatement

Results are fetched using ResultSet

Data is updated and stored securely in the database


🔐 Security Practices Used

Prepared Statements — prevents SQL Injection

Environment Variables — for database credentials

PIN Verification — for sensitive operations


🚀 How to Run the Project
1. Clone the repository
git clone https://github.com/yourusername/ATM-Application.git
cd ATM-Application
2. Create the database and table in MySQL


       sqlCREATE DATABASE atmdb;

       USE atmdb;

       CREATE TABLE atm (
       acc_no INT PRIMARY KEY,
       name VARCHAR(50),
       pin INT,
       balance DOUBLE
       );

3. Download MySQL Connector/J

   Go to: https://dev.mysql.com/downloads/connector/j/

   Select Platform Independent → ZIP

   Extract and copy mysql-connector-j-9.6.0.jar into the lib/ folder

4. Configure VS Code classpath

    In .vscode/settings.json:
 
       json{

       "java.project.referencedLibraries": [
        "lib/**/*.jar"
       ]
   
       }

6. Set environment variables
   
      In PowerShell:

       $env:DB_URL = "jdbc:mysql://localhost:3306/atmdb"

       $env:DB_USERNAME = "root"

       $env:DB_PASSWORD = 'your_password'
7. Compile and Run
   
       javac -cp "lib\mysql-connector-j-9.6.0.jar" src\App.java -d bin

       java -cp "bin;lib\mysql-connector-j-9.6.0.jar" App

📁 Project Structure

ATM-Application/

├── .vscode/

    └── settings.json

├── lib/

    └── mysql-connector-j-9.6.0.jar

├── src/

    └── App.java

├── bin/

    └── README.md


📚 Learning Outcomes

Hands-on experience with JDBC

Understanding backend banking logic

Writing clean and secure SQL queries

Real-time Java–Database interaction


👩‍💻 Author

Jahnavi

GitHub: @Jahnavi16-7231
