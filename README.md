# 💳 Banking System (C++ & MySQL)

## 📌 Overview
This is a **console-based Banking System** built using **C++** and **MySQL**.  
It is a **minor-level project** that demonstrates how to integrate C++ applications with a MySQL database.  

The system supports:
- Creating bank accounts
- Viewing account details
- Depositing money
- Withdrawing money
- Transferring funds between accounts
- Logging transactions into a database

---

## 🗄️ Database Setup
1. Open MySQL and create the database:
   ```sql
   CREATE DATABASE BankingDB;
   USE BankingDB;
   ```
2. Craete the Database table
```sql
CREATE TABLE Accounts (
    account_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(50) UNIQUE NOT NULL,
    balance DOUBLE DEFAULT 0.0
);
```

3. Create the Transactions table:
```sql
   CREATE TABLE Transactions (
    transaction_id INT AUTO_INCREMENT PRIMARY KEY,
    account_id INT,
    type VARCHAR(20),
    amount DOUBLE,
    date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (account_id) REFERENCES Accounts(account_id)
);
```

4. Create The header File Which Have all Class Found In the Code Section
5. Create the Main Function With Name Anything You want

6. run This Querry
  ```bash
   g++ BankingSystem.cpp -o BankingSystem `mysql_config --cflags --libs`
  ./BankingSystem
  ```



#Your Project is Ready
When You run The Program You see
```markdown
--- Banking System Menu ---
1. Create Account
2. View Account
3. Deposit
4. Withdraw
5. Transfer
6. Exit
```

🔑 Example Usage

1. Create an account with name, email, and initial deposit.

2. View account details using Account ID.

3. Deposit or withdraw funds.

4. Transfer money between accounts.

5. Check transactions in the Transactions table.




🛠️ Technologies Used

1 . C++

2. MySQL

3. Linux (Ubuntu)

4. g++ Compiler

   👤 Author

Nishant Jha
📧 nishant.jha.aiml.2022@mitmeerut.ac.in
🌐 GitHub: nishant-jha72
