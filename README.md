# Banking Application

A console banking app in plain Java, built to practise object-oriented programming. There is no database and no framework: customers and transactions are kept in text files.

## What it does

| Option | What happens |
|---|---|
| **1. Create user** | Takes a name and password, and opens an account with a balance of 10,000 |
| **2. Deposit** | Signs you in and adds money |
| **3. Withdraw** | Signs you in and takes money out, as long as 1,000 stays in the account |
| **4. Fund transfer** | Signs you in and moves money to another customer |

The app does one action each time it runs, then saves and exits.

## Run it

You need a JDK. Run these from the project folder, because the app looks for `bank_db.txt` there.

```bash
./gradlew build                                    # Windows: gradlew.bat build
java -cp build/classes/java/main org.example.Main
```

## How it's organised

```
src/main/java/org/example/
  Main.java                          the menu
  bank/Bank.java                     customers in memory, and the opening balance
  bank/AccountActionHandler.java     deposit, withdraw, transfer
  customer/Customer.java             one customer
  customer/CustomerHandler.java      sign-up and sign-in
  customer/CustomerFileHandler.java  reads and writes bank_db.txt
  transaction/                       one <customer id>.txt history per customer
```

`bank_db.txt` holds made-up sample customers, one per line: id, account number, name, balance, password.

## Known limits

This is a learning project, not something to keep real money or passwords in.

- **A new customer isn't kept.** Sign-up writes them to `bank_db.txt`, but the save on exit rewrites the file without them.
- **Passwords aren't secure.** Each character is only shifted by one, which anyone can undo.
- **Transaction numbers don't go up,** so every entry in a history has the same number.
- **Names can't contain spaces,** because the file uses spaces to separate its fields.
