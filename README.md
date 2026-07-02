# Simple Bank System (Console Application)

A simple, file-based console application built in C++ to simulate basic banking operations. This project demonstrates practical knowledge of file handling, data manipulation, structural programming, and procedural logic in C++.

## Features

### 1. Main Menu (Client Management)
* **Show Client List:** Displays a formatted table of all registered clients in the system.
* **Add New Client:** Formats and appends new client records to the file while checking for duplicate account numbers.
* **Delete Client:** Marks a specific client for deletion and updates the underlying file.
* **Update Client Info:** Modifies existing information (PIN, Name, Phone, Balance) for a specific account.
* **Find Client:** Searches and fetches a client's profile instantly using their unique Account Number.

### 2. Transactions Menu (Financial Extension)
* **Deposit:** Adds a specific monetary amount to a client's balance.
* **Withdraw:** Deducts an amount from a client's account after validating that it does not exceed the available balance.
* **Total Balances:** Calculates and displays the cumulative balance of all accounts currently stored in the system.

## Data Persistence
The system stores and retrieves data permanently using a plain text file (`Clients.txt`). Records are separated by a custom delimiter (`#//#`), ensuring that client data is retained safely even after closing the program.

## Core Concepts Applied
* Object/Record Parsing (String splitting and custom tokenization)
* Data structures utilizing `std::vector` and dynamic structures (`struct`)
* File Stream manipulation (`fstream`) with various modes (`ios::in`, `ios::out`, `ios::app`)
* Input validation and stream control
* Clean layout formatting using `std::setw`

## How to Run
1. Clone the repository.
2. Compile the main code file using any standard C++ compiler (C++11 or higher recommended).
3. Ensure a `Clients.txt` file is present in the same execution directory if you want to preload existing data.
4. Run the executable.
