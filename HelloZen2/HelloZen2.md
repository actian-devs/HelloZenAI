# Go Beyond Hello World: Perform CRUD Operations With Actian Zen

*Tutorial 2: Create, read, update, and delete records from C++ using ODBC.*

This is the second post in our Actian Zen tutorial series. If you haven't read the first one, [Hello World With Actian Zen](https://www.actian.com/blog/developer/hello-world-with-actian-zen/), start there. It covers installing Visual Studio and Zen, and it gets you connected to the sample DEMODATA database.

In this post:

- [Introduction](#introduction-take-the-next-step-in-database-development)
- [Before you start](#before-you-start)
- [1. Create a new project](#1-create-a-new-project)
- [2. Set up a sample table](#2-set-up-a-sample-table)
- [3. Connect to Zen](#3-connect-to-zen)
- [4. Create: insert a record](#4-create-insert-a-record)
- [5. Read: get a record back](#5-read-get-a-record-back)
- [6. Update: change a record](#6-update-change-a-record)
- [7. Delete: remove a record](#7-delete-remove-a-record)
- [8. Build and run](#8-build-and-run)
- [9. Verify the results](#9-verify-the-results)
- [10. Understand the code](#10-understand-the-code)
- [Summary](#summary-working-with-crud)
- [Try it yourself](#try-it-yourself)

## Introduction: Take the Next Step in Database Development

If you're new to Zen, or new to databases in general, there's a lot to learn. A good place to start is **CRUD**: **C**reate, **R**ead, **U**pdate, and **D**elete. Those are the four basic things you do with data. Add a new row, look one up, change it, get rid of it. Most of the database code you write will be some mix of those four.

In this tutorial, you'll do all four with Actian Zen, using C++ and ODBC.

### A quick word about Btrieve 2

ODBC and SQL aren't the only way to talk to Zen. Zen has a native interface called **Btrieve 2**. It skips the SQL layer and works with records directly, in a more NoSQL-style way. That can mean better performance or more flexibility, depending on what you're building.

For this tutorial we're sticking with ODBC. SQL is familiar to a lot of developers, and what you learn here carries over to other databases.

But, if you’re curious about Btrieve 2, start with the [Zen v17 documentation](https://docs.actian.com/zen/v17/btrieve2api/btrieve2api.htm).

### What you should know

You'll need a little SQL: `SELECT`, `INSERT`, `UPDATE`, and `DELETE` at a basic level. If you need to write something more advanced, an AI coding assistant like GitHub Copilot can help you get going. If you've worked with other SQL databases, most of what you know will carry over here. Every database has its own quirks and extensions, though, so check the Zen documentation when something behaves differently than you expect.

## Before you start

You'll need the same setup as the first tutorial: Visual Studio Community with the C++ desktop workload, Actian Zen Enterprise Server v17 AI, and the DEMODATA sample database. Everything is covered in [Hello World With Actian Zen](https://www.actian.com/blog/developer/hello-world-with-actian-zen/), so if you haven't set it up yet, go there first and come back.

Then follow these 10 steps to perform your first CRUD operations with Actian Zen:

## 1. Create a new project

You can put this in the same Visual Studio solution as `HelloZen1`, so both examples live side by side, which is how it's structured in the [complete example code on GitHub](https://github.com/actian-devs/HelloZenAI).

1. In Visual Studio, open your existing solution from the first tutorial.
2. In **Solution Explorer**, right-click the solution, then choose **Add** > **New Project**.
3. Pick the **Console App** template with **C++** as the language and **Windows** as the platform.
4. Name it `HelloZen2` and select **Create**.
5. Right-click `HelloZen2` and choose **Set as Startup Project**, so Ctrl+F5 runs this one and not `HelloZen1`.

You'll replace the contents of `HelloZen2.cpp` with the full example in step 8. First, let's look at the pieces.

## 2. Set up a sample table

Let's make a new table just for this tutorial: `TutorialCustomers`. Each customer has an ID, a name, and a shoe size.

```sql
CREATE TABLE IF NOT EXISTS TutorialCustomers
  (ID IDENTITY, Name VARCHAR(50), ShoeSize INTEGER, PRIMARY KEY (ID))
```

A few things to notice:

- **`IDENTITY`** is a column type that numbers rows for you. Each time you insert a row, Zen assigns the next available ID.
- **`PRIMARY KEY (ID)`** says that ID uniquely identifies a row. Zen also builds an index on it, which comes up again when we get to reading.
- **`IF NOT EXISTS`** means the statement does nothing if the table is already there, so you can run the program as many times as you like.

The program in this tutorial runs this statement for you when it starts, so there's nothing to do before your first run. In a real application, creating a table is usually a one-time setup job, not something every run of your program does. You can run it once in Zen Control Center (ZenCC), or from a script, for example. The statement is the same either way, so feel free to paste it into ZenCC's SQL editor if you'd like to create the table yourself.

## 3. Connect to Zen

The connection code is the same as in the first tutorial: set up the ODBC handles, then connect to DEMODATA with a connection string.

```cpp
SQLAllocHandle(SQL_HANDLE_ENV, SQL_NULL_HANDLE, &env);
SQLSetEnvAttr(env, SQL_ATTR_ODBC_VERSION, (SQLPOINTER)SQL_OV_ODBC3, 0);
SQLAllocHandle(SQL_HANDLE_DBC, env, &db);

SQLCHAR connection[] = "Driver={Pervasive ODBC Interface};DBQ=DEMODATA;";

if (!SQL_SUCCEEDED(SQLDriverConnectA(db, nullptr, connection,
    SQL_NTS, nullptr, 0, nullptr, SQL_DRIVER_NOPROMPT))) {
    std::cerr << "Connection failed!\n";
    SQLFreeHandle(SQL_HANDLE_DBC, db);
    SQLFreeHandle(SQL_HANDLE_ENV, env);
    return 1;
}

SQLAllocHandle(SQL_HANDLE_STMT, db, &stmt);
```

Our new table lives inside DEMODATA, but it's separate from the sample tables that are already there. If you want a refresher on any of these lines, the [first tutorial](https://www.actian.com/blog/developer/hello-world-with-actian-zen/) walks through them.

One new thing in this example is a small helper function that runs a SQL statement and prints the error if something goes wrong. We'll use it for every operation, so we only have to write the error handling once:

```cpp
bool execute(SQLHSTMT stmt, SQLCHAR* sql) {
    SQLRETURN result = SQLExecDirectA(stmt, sql, SQL_NTS);

    if (!SQL_SUCCEEDED(result)) {
        SQLCHAR state[6], message[256];
        SQLINTEGER code;
        SQLSMALLINT length;

        if (SQL_SUCCEEDED(SQLGetDiagRecA(SQL_HANDLE_STMT, stmt, 1,
            state, &code, message, sizeof(message), &length)))
            std::cerr << "SQL error (" << state << "): " << message << "\n";
        else
            std::cerr << "SQL execution failed.\n";
    }

    return SQL_SUCCEEDED(result);
}
```

It returns `true` if the statement worked and `false` if it didn't, so the calling code can stop early.

The program also defines a simple struct to hold a customer in memory:

```cpp
struct Customer {
    int id;
    std::string name;
    int shoeSize;
};
```

This is not _required_ for basic ODBC operations, but it makes the code easier to read and organize.

## 4. Create: insert a record

First up is **Create**. We'll make a `Customer` and insert it:

```cpp
Customer customer{ 0, "Alice", 8 };
SQLLEN textLength = SQL_NTS;

SQLBindParameter(stmt, 1, SQL_PARAM_INPUT, SQL_C_CHAR,
    SQL_VARCHAR, 50, 0, customer.name.data(),
    customer.name.size() + 1, &textLength);
SQLBindParameter(stmt, 2, SQL_PARAM_INPUT, SQL_C_SLONG,
    SQL_INTEGER, 0, 0, &customer.shoeSize, 0, nullptr);

SQLCHAR insert[] = "INSERT INTO TutorialCustomers (Name, ShoeSize) VALUES (?, ?)";
if (!execute(stmt, insert)) return 1;
SQLFreeStmt(stmt, SQL_RESET_PARAMS);
```

### Why the question marks?

The SQL has `?` where the values go. Those are **parameters**. Instead of building a string like `"... VALUES ('" + name + "', ...)"`, we send the SQL and the values separately, and ODBC fills them in.

This matters because of **[SQL injection](https://en.wikipedia.org/wiki/SQL_injection)**. If you paste user input straight into a SQL string, a malicious user could alter the intended query. With parameters, the database always treats those values as plain data and never as SQL. Even if sample code doesn't always show this, parameterization should _always_ be used.

### Binding the parameters

Each `SQLBindParameter` call tells ODBC where to find one value:

- The second argument is the parameter number: which `?` this call fills, counting from 1. In the insert, `1` fills the first `?` (the name) and `2` fills the second (the shoe size).
- `SQL_C_CHAR` or `SQL_C_SLONG` is the C++ type of the value.
- `SQL_VARCHAR` or `SQL_INTEGER` is the type of the database column it goes into.
- Then comes a pointer to the value itself. For the name, `textLength` is set to `SQL_NTS`, which tells ODBC the text is null-terminated.

After the insert, `SQL_RESET_PARAMS` clears the bindings so they don't carry over to the next statement.

### Getting the new ID

We didn't pick an ID because `IDENTITY` did it for us. But we'll need that ID to find the row again, so we ask Zen for it:

```cpp
SQLCHAR identity[] = "SELECT @@IDENTITY";
if (!execute(stmt, identity)) return 1;
SQLFetch(stmt);
SQLGetData(stmt, 1, SQL_C_SLONG, &customer.id, sizeof(customer.id), nullptr);
SQLCloseCursor(stmt);

std::cout << "Inserted " << customer.name << " with ID " << customer.id << "\n";
```

`@@IDENTITY` returns the ID generated by the last insert on this connection. We read it into `customer.id`, then call `SQLCloseCursor` to say we're done with this result set.

## 5. Read: get a record back

Next is **Read**. We'll look up the customer by ID:

```cpp
SQLBindParameter(stmt, 1, SQL_PARAM_INPUT, SQL_C_SLONG,
    SQL_INTEGER, 0, 0, &customer.id, 0, nullptr);

SQLCHAR select[] = "SELECT ID, Name, ShoeSize FROM TutorialCustomers WHERE ID = ?";
if (!execute(stmt, select)) return 1;

Customer found{};
char name[51]{};

if (SQL_SUCCEEDED(SQLFetch(stmt))) {
    SQLGetData(stmt, 1, SQL_C_SLONG, &found.id, sizeof(found.id), nullptr);
    SQLGetData(stmt, 2, SQL_C_CHAR, name, sizeof(name), nullptr);
    SQLGetData(stmt, 3, SQL_C_SLONG, &found.shoeSize, sizeof(found.shoeSize), nullptr);
    found.name = name;

    std::cout << "Found: " << found.id << " - " << found.name
        << ", Shoe Size: " << found.shoeSize << "\n";
}

SQLCloseCursor(stmt);
SQLFreeStmt(stmt, SQL_RESET_PARAMS);
```

This is the same fetch-and-get-data pattern from the first tutorial. The difference is the `WHERE ID = ?` filter, so we get one row back instead of the whole table. We copy each column into a `Customer` struct. The name goes into a `char` buffer first, with room for 50 characters plus the terminating null, and then into the `std::string`.

### A note on indexes

We're searching by `ID`, which is the primary key, so Zen can use the index it built for that column to find the row quickly instead of scanning the whole table. On a table with five rows you won't notice the difference, but on a table with millions you will. If you often search by some other column, like `Name`, you can add an index on it. We won't go into indexes in this tutorial, but they're worth learning about as your tables grow.

## 6. Update: change a record

Now **Update**. We'll change our customer in memory, then save the changes to the database:

```cpp
customer.name = "Bob";
customer.shoeSize = 10;

SQLBindParameter(stmt, 1, SQL_PARAM_INPUT, SQL_C_CHAR,
    SQL_VARCHAR, 50, 0, customer.name.data(),
    customer.name.size() + 1, &textLength);
SQLBindParameter(stmt, 2, SQL_PARAM_INPUT, SQL_C_SLONG,
    SQL_INTEGER, 0, 0, &customer.shoeSize, 0, nullptr);
SQLBindParameter(stmt, 3, SQL_PARAM_INPUT, SQL_C_SLONG,
    SQL_INTEGER, 0, 0, &customer.id, 0, nullptr);

SQLCHAR update[] = "UPDATE TutorialCustomers SET Name = ?, ShoeSize = ? WHERE ID = ?";
if (!execute(stmt, update)) return 1;
SQLFreeStmt(stmt, SQL_RESET_PARAMS);

std::cout << "Updated customer " << customer.id << " to "
    << customer.name << ", Shoe Size: " << customer.shoeSize << "\n";
```

Three parameters this time: the new name, the new shoe size, and the ID of the row to change. Parameter numbers match the order of the `?` marks in the SQL.

Don't leave out the `WHERE` clause on an `UPDATE`. Without it, the statement changes **every row** in the table.

## 7. Delete: remove a record

Last is **Delete**:

```cpp
SQLBindParameter(stmt, 1, SQL_PARAM_INPUT, SQL_C_SLONG,
    SQL_INTEGER, 0, 0, &customer.id, 0, nullptr);

SQLCHAR remove[] = "DELETE FROM TutorialCustomers WHERE ID = ?";
if (!execute(stmt, remove)) return 1;
SQLFreeStmt(stmt, SQL_RESET_PARAMS);

std::cout << "Deleted customer " << customer.id << "\n";
```

Same warning as above: Always include a `WHERE` clause when deleting specific records. Without it, you risk deleting **every row** in the table.

## 8. Build and run

Here's the complete program, also [available on GitHub to clone](https://github.com/actian-devs/HelloZenAI).

```cpp
#include <iostream>
#include <string>
#include <windows.h>
#include <sql.h>
#include <sqlext.h>
#pragma comment(lib, "odbc32.lib")

// Represents a database row. ODBC maps its fields manually.
struct Customer {
    int id;
    std::string name;
    int shoeSize;
};

// function to execute SQL, check for errors
bool execute(SQLHSTMT stmt, SQLCHAR* sql) {
    SQLRETURN result = SQLExecDirectA(stmt, sql, SQL_NTS);

    if (!SQL_SUCCEEDED(result)) {
        SQLCHAR state[6], message[256];
        SQLINTEGER code;
        SQLSMALLINT length;

        if (SQL_SUCCEEDED(SQLGetDiagRecA(SQL_HANDLE_STMT, stmt, 1,
            state, &code, message, sizeof(message), &length)))
            std::cerr << "SQL error (" << state << "): " << message << "\n";
        else
            std::cerr << "SQL execution failed.\n";
    }

    return SQL_SUCCEEDED(result);
}

int main() {
    SQLHENV env;
    SQLHDBC db;
    SQLHSTMT stmt;

    // CONNECT TO ZEN
    SQLAllocHandle(SQL_HANDLE_ENV, SQL_NULL_HANDLE, &env);
    SQLSetEnvAttr(env, SQL_ATTR_ODBC_VERSION, (SQLPOINTER)SQL_OV_ODBC3, 0);
    SQLAllocHandle(SQL_HANDLE_DBC, env, &db);

    SQLCHAR connection[] = "Driver={Pervasive ODBC Interface};DBQ=DEMODATA;";
    // For databases requiring authentication:
    // SQLCHAR connection[] = "Driver={Pervasive ODBC Interface};DBQ=myDatabase;UID=myUser;PWD=myPassword;";

    if (!SQL_SUCCEEDED(SQLDriverConnectA(db, nullptr, connection,
        SQL_NTS, nullptr, 0, nullptr, SQL_DRIVER_NOPROMPT))) {
        std::cerr << "Connection failed!\n";
        SQLFreeHandle(SQL_HANDLE_DBC, db);
        SQLFreeHandle(SQL_HANDLE_ENV, env);
        return 1;
    }

    SQLAllocHandle(SQL_HANDLE_STMT, db, &stmt);

    // SETUP: Create the table if it doesn't exist
    SQLCHAR setup[] = "CREATE TABLE IF NOT EXISTS TutorialCustomers "
        "(ID IDENTITY, Name VARCHAR(50), ShoeSize INTEGER, PRIMARY KEY (ID))";
    if (!execute(stmt, setup)) return 1;

    // CREATE: Insert a Customer object
    Customer customer{ 0, "Alice", 8 };
    SQLLEN textLength = SQL_NTS;

    SQLBindParameter(stmt, 1, SQL_PARAM_INPUT, SQL_C_CHAR,
        SQL_VARCHAR, 50, 0, customer.name.data(),
        customer.name.size() + 1, &textLength);
    SQLBindParameter(stmt, 2, SQL_PARAM_INPUT, SQL_C_SLONG,
        SQL_INTEGER, 0, 0, &customer.shoeSize, 0, nullptr);

    SQLCHAR insert[] = "INSERT INTO TutorialCustomers (Name, ShoeSize) VALUES (?, ?)";
    if (!execute(stmt, insert)) return 1;
    SQLFreeStmt(stmt, SQL_RESET_PARAMS);

    // Get the automatically generated ID.
    SQLCHAR identity[] = "SELECT @@IDENTITY";
    if (!execute(stmt, identity)) return 1;
    SQLFetch(stmt);
    SQLGetData(stmt, 1, SQL_C_SLONG, &customer.id, sizeof(customer.id), nullptr);
    SQLCloseCursor(stmt);

    std::cout << "Inserted " << customer.name << " with ID " << customer.id << "\n";
    system("pause");

    // READ: Retrieve a Customer object by ID.
    SQLBindParameter(stmt, 1, SQL_PARAM_INPUT, SQL_C_SLONG,
        SQL_INTEGER, 0, 0, &customer.id, 0, nullptr);

    SQLCHAR select[] = "SELECT ID, Name, ShoeSize FROM TutorialCustomers WHERE ID = ?";
    if (!execute(stmt, select)) return 1;

    Customer found{};
    char name[51]{};

    if (SQL_SUCCEEDED(SQLFetch(stmt))) {
        SQLGetData(stmt, 1, SQL_C_SLONG, &found.id, sizeof(found.id), nullptr);
        SQLGetData(stmt, 2, SQL_C_CHAR, name, sizeof(name), nullptr);
        SQLGetData(stmt, 3, SQL_C_SLONG, &found.shoeSize, sizeof(found.shoeSize), nullptr);
        found.name = name;

        std::cout << "Found: " << found.id << " - " << found.name
            << ", Shoe Size: " << found.shoeSize << "\n";
        system("pause");
    }

    SQLCloseCursor(stmt);
    SQLFreeStmt(stmt, SQL_RESET_PARAMS);

    // UPDATE: Modify the Customer object and save changes.
    customer.name = "Bob";
    customer.shoeSize = 10;

    SQLBindParameter(stmt, 1, SQL_PARAM_INPUT, SQL_C_CHAR,
        SQL_VARCHAR, 50, 0, customer.name.data(),
        customer.name.size() + 1, &textLength);
    SQLBindParameter(stmt, 2, SQL_PARAM_INPUT, SQL_C_SLONG,
        SQL_INTEGER, 0, 0, &customer.shoeSize, 0, nullptr);
    SQLBindParameter(stmt, 3, SQL_PARAM_INPUT, SQL_C_SLONG,
        SQL_INTEGER, 0, 0, &customer.id, 0, nullptr);

    SQLCHAR update[] = "UPDATE TutorialCustomers SET Name = ?, ShoeSize = ? WHERE ID = ?";
    if (!execute(stmt, update)) return 1;
    SQLFreeStmt(stmt, SQL_RESET_PARAMS);

    std::cout << "Updated customer " << customer.id << " to "
        << customer.name << ", Shoe Size: " << customer.shoeSize << "\n";
    system("pause");

    // DELETE: Remove the customer by ID.
    SQLBindParameter(stmt, 1, SQL_PARAM_INPUT, SQL_C_SLONG,
        SQL_INTEGER, 0, 0, &customer.id, 0, nullptr);

    SQLCHAR remove[] = "DELETE FROM TutorialCustomers WHERE ID = ?";
    if (!execute(stmt, remove)) return 1;
    SQLFreeStmt(stmt, SQL_RESET_PARAMS);

    std::cout << "Deleted customer " << customer.id << "\n";
    system("pause");

    // CLEANUP
    SQLFreeHandle(SQL_HANDLE_STMT, stmt);
    SQLDisconnect(db);
    SQLFreeHandle(SQL_HANDLE_DBC, db);
    SQLFreeHandle(SQL_HANDLE_ENV, env);

    return 0;
}
```

Press **Ctrl+F5**. The program performs one task at a time and then waits for you. After each step you'll see "Press any key to continue . . ." in the console, and the program won't move on until you press a key. Your output should look something like this:

```text
Inserted Alice with ID 1
Press any key to continue . . .
Found: 1 - Alice, Shoe Size: 8
Press any key to continue . . .
Updated customer 1 to Bob, Shoe Size: 10
Press any key to continue . . .
Deleted customer 1
Press any key to continue . . .
```

(Your ID may not be 1 if you've run the program before. Zen hands out the next available number each time).

## 9. Verify the results

Those pauses are there so you can check the database yourself. Keep the console window open, switch to **Zen Control Center**, open a SQL editor on DEMODATA, and run:

```sql
SELECT * FROM TutorialCustomers;
```

Run it again at each pause, then press a key in the console to move on:

| After this step | What you should see in ZenCC                 |
| --------------- | -------------------------------------------- |
| Create          | One row: Alice, shoe size 8                  |
| Read            | The same row. Reading doesn't change data.   |
| Update          | The same ID, now Bob with shoe size 10       |
| Delete          | An empty table                               |

If you don't see the data you expect, a likely cause is a different database than the one the program connected to, so make sure you're querying DEMODATA. If the query itself fails in ZenCC, you may not have run the program far enough to create the table yet.

## 10. Understand the code

You've seen each piece. Here's how they fit together, in case you want to reuse the pattern:

**One helper runs all the SQL.** The `execute` function wraps `SQLExecDirectA`, and if something fails, it uses `SQLGetDiagRecA` to print the SQL state and message that ODBC reports. Every statement goes through it, so errors get reported the same way every time. The calling code checks the `true` or `false` it returns and bails out when something fails.

**Parameters keep data and SQL apart.** Each `?` in a statement matches a `SQLBindParameter` call, numbered from 1 in the order they appear. The values never get stitched into the SQL string. That's what protects you from SQL injection, and it also saves you from fiddling with quotes and escaping.

**Statements get reused, so clean up between uses.** We use a single statement handle for the whole program. That means tidying up after each statement: `SQLCloseCursor` finishes a result set you've read, and `SQLFreeStmt(stmt, SQL_RESET_PARAMS)` clears the old parameter bindings before the next set. Forget either one and you can get confusing errors on the next statement.

**ODBC doesn't map objects for you.** There's no automatic conversion between a `Customer` and a row. You bind each field going in and copy each column coming out. That's more typing than some libraries or OR/Ms make you do, but we're not adding any other libraries yet to keep things simple.

**Each statement saves on its own.** By default, ODBC commits each statement as soon as it succeeds. That's why you can see each change in ZenCC at every pause. For more complex groups of statements that should be run atomically, you'll need a transaction.

**Release what you allocate.** Like the first tutorial, the program ends by freeing the statement, disconnecting, and freeing the connection and environment handles.

## Summary: working with CRUD

You've now done all four things a database does with your data:

- **Create** with `INSERT`, which adds a row and lets `IDENTITY` pick the ID
- **Read** with `SELECT`, which finds a row by its primary key
- **Update** with `UPDATE`, which changes the values in an existing row
- **Delete** with `DELETE`, which removes the row

Zen handled all of it through plain ODBC and SQL. If you've used another SQL database, most of this probably felt familiar.

## Try it yourself

Now that it works, break it and bend it:

- **Break it on purpose.** Change a table name in one of the statements to something that doesn't exist, run the program, and read the error that `execute` prints. Then put it back.
- **Add a field.** Add a column to the table, like `Email` or `City`, and carry it through the insert, select, and update.
- **Insert more than one customer,** then write a `SELECT` that loops over all of them, like the first tutorial did with `Course`.
- **Try your own database.** Swap `DEMODATA` in the connection string for a database of your own, and add credentials if it needs them. The commented-out line in the code shows how.

**Next up**: Querying with Zen. You’ve seen how to put data in and take it out one row at a time. In Tutorial 3, we’ll get more out of it: filtering with `WHERE`,
sorting with `ORDER BY`, summarizing with `COUNT`, `SUM`, and `AVG`, grouping rows, and joining tables together, all against the DEMODATA sample database. After that, we’ll start looking at vector search.

### References

- [Hello World With Actian Zen (Tutorial 1)](https://www.actian.com/blog/developer/hello-world-with-actian-zen/)
- [Actian Zen v17 documentation](https://docs.actian.com/zen/v17/)
- [Actian: Zen v17 ODBC API support](https://docs.actian.com/zen/v17/odbc/intro.htm)
- [Actian: Installing Zen Enterprise Server on Windows](https://docs.actian.com/zen/v17/getstart/02instnt.htm)
- [HelloZen repository on GitHub](https://github.com/actian-devs/HelloZenAI)