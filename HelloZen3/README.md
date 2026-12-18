# Querying With Actian Zen

*Tutorial 3: Filter, sort, summarize, and join your data with SQL, from C++ over ODBC.*

This is the third post in our Actian Zen tutorial series. If you're just joining us, here are the first two:

1. [Hello World With Actian Zen](https://www.actian.com/blog/developer/hello-world-with-actian-zen/) covers installing Visual Studio and Zen and connecting to the DEMODATA sample database.
2. [Go Beyond Hello World: Perform CRUD Operations With Actian Zen](https://www.actian.com/blog/developer/go-beyond-hello-world-perform-crud-operations-with-actian-zen/) covers inserting, reading, updating, and deleting records.

## Key Takeaways

- Using SQL to get the right rows, in the right order, summarized the way you need them.
- This tutorial runs five queries against DEMODATA from a C++ console app: `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY` with aggregates, and `JOIN`.
- One small helper function runs any query and prints whatever comes back, so each new query is just a SQL string.
- The same ideas (filtering, sorting, scoring, joining) are the foundation for the vector search tutorials coming next in this series.

In this post:

- [Introduction](#introduction)
- [Before you start](#before-you-start)
- [1. Create a new project](#1-create-a-new-project)
- [2. Connect to Zen and set up a query helper](#2-connect-to-zen-and-set-up-a-query-helper)
- [3. SELECT: choose what you get back](#3-select-choose-what-you-get-back)
- [4. WHERE: filter the rows](#4-where-filter-the-rows)
- [5. ORDER BY: sort the results](#5-order-by-sort-the-results)
- [6. Aggregate functions: summarize the data](#6-aggregate-functions-summarize-the-data)
- [7. GROUP BY: summarize per group](#7-group-by-summarize-per-group)
- [8. JOIN: combine tables](#8-join-combine-tables)
- [9. Parameterized queries](#9-parameterized-queries)
- [10. Build and run](#10-build-and-run)
- [11. Understand the code](#11-understand-the-code)
- [Summary](#summary)
- [Try it yourself](#try-it-yourself)
- [What's next: vector search](#whats-next-vector-search)

## Introduction

So far we've connected to Zen, and we've created, read, updated, and deleted records. That's enough
to build something, but real applications spend their time asking most complex questions of their
data. For instance: Which courses are in the Art department? What are the longest ones? How many
courses does each department offer? Which department does this course belong to?

In this tutorial, you'll learn to retrieve, filter, sort, summarize, and combine data
in Actian Zen, using five short queries against the DEMODATA sample database.

You don't need to be a SQL expert, but this post does assume you know the basics.
If you've used any other SQL database, you'll be fine.

## Before you start

You'll need the same setup as the first two tutorials: Visual Studio Community
with the C++ desktop workload, Actian Zen Enterprise Server v17 AI, and
the DEMODATA sample database. The installation steps
are all in [Hello World With Actian Zen](https://www.actian.com/blog/developer/hello-world-with-actian-zen/).
You don't need to have finished the CRUD tutorial to follow this one, but it's worth a read, because
we'll lean on a few ideas from it (especially parameters).

## 1. Create a new project

As before, you can add this to your existing Visual Studio solution so all the examples live together.

1. Open your solution from the earlier tutorials.
2. In **Solution Explorer**, right-click the solution and choose **Add** > **New Project**.
3. Pick the **Console App** template with **C++** as the language and **Windows** as the platform.
4. Name it `HelloZen3` and select **Create**.
5. Right-click `HelloZen3` and choose **Set as Startup Project**, so Ctrl+F5 runs this one.

You'll paste in the full program in step 10. For now, let's walk through the pieces.

## 2. Connect to Zen and set up a query helper

The connection code is the same
as in [the first tutorial](https://www.actian.com/blog/developer/hello-world-with-actian-zen/): set up
the ODBC handles, connect to DEMODATA, and allocate a statement.

```cpp
SQLAllocHandle(SQL_HANDLE_ENV, SQL_NULL_HANDLE, &env);
SQLSetEnvAttr(env, SQL_ATTR_ODBC_VERSION, (SQLPOINTER)SQL_OV_ODBC3, 0);
SQLAllocHandle(SQL_HANDLE_DBC, env, &db);
SQLCHAR connection[] = "Driver={Pervasive ODBC Interface};DBQ=DEMODATA;";
if (!SQL_SUCCEEDED(SQLDriverConnectA(db, nullptr, connection,
    SQL_NTS, nullptr, 0, nullptr, SQL_DRIVER_NOPROMPT))) {
    std::cerr << "Connection failed!\n";
    return 1;
}
SQLAllocHandle(SQL_HANDLE_STMT, db, &stmt);
```

What's new is a helper function called `runQuery`. In the first tutorial, we
wrote code for exactly one query: we knew the columns, so we wrote a buffer
for each one. This time we're running five different queries, each with different
columns. Rather than write fetching code five times, `runQuery` handles any
query. It takes a title and a SQL string, runs the SQL, prints
the column headings, and prints every row in the result set.

```cpp
bool runQuery(SQLHSTMT stmt, const char* title, SQLCHAR* sql) {
    // just a label for clarify
    std::cout << "\n" << title << "\n";

	// execute the query, report any errors
    if (!SQL_SUCCEEDED(SQLExecDirectA(stmt, sql, SQL_NTS))) {
        SQLCHAR state[6], message[256];
        SQLINTEGER code;
        SQLSMALLINT length;

        if (SQL_SUCCEEDED(SQLGetDiagRecA(SQL_HANDLE_STMT, stmt, 1,
            state, &code, message, sizeof(message), &length)))
            std::cerr << "SQL error (" << state << "): " << message << "\n";
        return false;
    }

    // how many columns are there?
    SQLSMALLINT columns;
    SQLNumResultCols(stmt, &columns);

    // display headings based on column names
    for (SQLUSMALLINT i = 1; i <= columns; i++) {
        SQLCHAR heading[64]{};
        SQLDescribeColA(stmt, i, heading, sizeof(heading),
            nullptr, nullptr, nullptr, nullptr, nullptr);
        std::cout << (i > 1 ? " | " : "") << heading;
    }
    std::cout << "\n";

    // Display all rows as text
    SQLRETURN result;
    while (SQL_SUCCEEDED(result = SQLFetch(stmt))) {
        for (SQLUSMALLINT i = 1; i <= columns; i++) {
            SQLCHAR value[256]{};
            SQLLEN length;

            SQLGetData(stmt, i, SQL_C_CHAR, value, sizeof(value), &length);
            std::cout << (i > 1 ? " | " : "")
                << (length == SQL_NULL_DATA ? "NULL" : (char*)value);
        }
        std::cout << "\n";
    }

    SQLCloseCursor(stmt);
    return result == SQL_NO_DATA;
}
```

We'll take this apart in [Understand the code](#11-understand-the-code). For now, the
idea is simple: give it SQL, and it shows you what comes back. That lets us focus on 
the SQL for the rest of the post.

## 3. SELECT: choose what you get back

`SELECT` is where every query starts. You say which columns you want and which table they come from:

```cpp
SQLCHAR query1[] =
    "SELECT TOP 5 Name, Description, Credit_Hours "
    "FROM Course "
    "ORDER BY Name";
if (!runQuery(stmt, "1. SELECT", query1)) return 1;
```

Asking for specific columns (instead of `SELECT *`), means you only fetch
what you need. It's always a good idea to select only the fields you need. It's less
data to move around, and makes your query more declarative and easier to understand.

`TOP 5` limits the result to the first five rows. It's how Zen limits
row counts, and it's handy while you're experimenting, because you don't have to scroll
through a whole table. We add an `ORDER BY` here because "the first five" doesn't mean
much unless the rows come back in a known order. (We'll come back to sorting in a moment).

## 4. WHERE: filter the rows

`WHERE` narrows the results to rows that match a condition:

```cpp
SQLCHAR query2[] =
    "SELECT Name, Description "
    "FROM Course "
    "WHERE Dept_Name = 'Art' ORDER BY Name";
if (!runQuery(stmt, "2. WHERE", query2)) return 1;
```

Here we only want courses in the Art department. Text values go in single
quotes. The `=` is just one of the comparison operators you can use. You also
have `<>` (not equal), `<`, `>`, `<=`, and `>=`, plus `LIKE` for patterns, `IN` for a
list of values, and `BETWEEN` for ranges. Combine conditions with `AND` and `OR`.

## 5. ORDER BY: sort the results

Without an `ORDER BY`, a database is free to return rows in whatever order is
convenient, and that order can change. So, whenever order matters, use `ORDER BY`:

```cpp
SQLCHAR query3[] =
    "SELECT TOP 5 Name, Credit_Hours "
    "FROM Course "
    "ORDER BY Credit_Hours DESC, Name";
if (!runQuery(stmt, "3. ORDER BY", query3)) return 1;
```

Sorting is ascending by default. Add `DESC` for descending. You can sort by more
than one column. This example query puts the highest credit hours first, and where two courses
tie, it falls back to sorting by `Name`. Combined with `TOP 5`, it gives you the five
courses with the most credit hours.

## 6. Aggregate functions: summarize the data

So far, every query has returned individual rows. **Aggregate functions** collapse many rows into one value:

- `COUNT` counts rows
- `SUM` adds up the values in a column
- `AVG` averages them

On their own, they work on the whole table. For example, if you paste this into the SQL editor
in Zen Control Center, you'll get a single number:

```sql
SELECT COUNT(*) FROM Course;
```

The example program uses `COUNT` and `AVG`. `SUM` works the same way, and you can try it yourself at the end.

## 7. GROUP BY: summarize per group

Often you will want one number *per category*. That's what `GROUP BY` does. It splits the rows into
groups, and then each aggregate is calculated separately for each group:

```cpp
SQLCHAR query4[] =
    "SELECT Dept_Name, COUNT(*) AS Course_Count, "
    "AVG(Credit_Hours) AS Avg_Credits "
    "FROM Course "
    "GROUP BY Dept_Name ORDER BY Dept_Name";
if (!runQuery(stmt, "4. GROUP BY / Aggregates", query4)) return 1;
```

This returns one row per department, with the number of courses it offers and the
average credit hours. A few notes:

- `AS` gives a column a friendlier name (often called an "alias"). Those names are what `runQuery` prints in its headings.
- Every column in the `SELECT` list must be either inside an aggregate function or listed in `GROUP BY`. Here, `Dept_Name` is the group, and `COUNT` and `AVG` are the aggregates.
- You can still sort the grouped results with `ORDER BY`.

## 8. JOIN: combine tables

A course knows which department it belongs to, but the `Dept` table is where the department
itself lives. A `JOIN` connects the two:

```cpp
SQLCHAR query5[] =
    "SELECT TOP 5 c.Name, c.Description, d.Name AS Department "
    "FROM Course c "
    "INNER JOIN Dept d ON c.Dept_Name = d.Name "
    "ORDER BY c.Name";
if (!runQuery(stmt, "5. JOIN", query5)) return 1;
```

Here's what's going on:

- `Course c` and `Dept d` give each table a short **alias**, so we can write `c.Name` and `d.Name` and keep straight which `Name` we mean (since both tables have a column called `Name`).
- `INNER JOIN ... ON c.Dept_Name = d.Name` matches each course to the department row whose name is the same. An inner join only returns rows that have a match on both sides.
- `d.Name AS Department` renames the department's name in the output so it isn't confused with the course name.

It's worth poking around the other tables in Zen Control Center. There are plenty of other
relationships in DEMODATA to practice on.

## 9. Parameterized queries

You may have noticed that the queries above have their values written right into the
SQL, like `'Art'`. That's fine for a tutorial where we control every query. But if a value ever comes
from a user, a file, or anywhere else you don't control, **don't build the SQL string by pasting it in**. That's
how SQL injection happens.

Instead, use a parameter, like we did in [Go Beyond Hello World: Perform CRUD Operations With Actian Zen](https://www.actian.com/blog/developer/go-beyond-hello-world-perform-crud-operations-with-actian-zen/). Put a `?` where the value goes:

```sql
SELECT Name, Description FROM Course WHERE Dept_Name = ?
```

Then bind the value with `SQLBindParameter` before executing the statement, and
call `SQLFreeStmt(stmt, SQL_RESET_PARAMS)` when you're done so the binding doesn't carry
over. The CRUD post walks through the binding step by step, and the same technique
works in a `WHERE` clause on any query. The example program in this post keeps literal values
to stay short, so treat this as the habit to build into your own code.

## 10. Build and run

Here's the complete program. Replace the contents of `HelloZen3.cpp` with it. You can also clone [the HelloZen GitHub repo](https://github.com/actian-devs/HelloZenAI).

```cpp
#include <iostream>
#include <windows.h>
#include <sql.h>
#include <sqlext.h>
#pragma comment(lib, "odbc32.lib")

// function to execute any query and display its results
bool runQuery(SQLHSTMT stmt, const char* title, SQLCHAR* sql) {
    // just a label for clarify
    std::cout << "\n" << title << "\n";

	// execute the query, report any errors
    if (!SQL_SUCCEEDED(SQLExecDirectA(stmt, sql, SQL_NTS))) {
        SQLCHAR state[6], message[256];
        SQLINTEGER code;
        SQLSMALLINT length;

        if (SQL_SUCCEEDED(SQLGetDiagRecA(SQL_HANDLE_STMT, stmt, 1,
            state, &code, message, sizeof(message), &length)))
            std::cerr << "SQL error (" << state << "): " << message << "\n";
        return false;
    }

    // how many columns are there?
    SQLSMALLINT columns;
    SQLNumResultCols(stmt, &columns);

    // display headings based on column names
    for (SQLUSMALLINT i = 1; i <= columns; i++) {
        SQLCHAR heading[64]{};
        SQLDescribeColA(stmt, i, heading, sizeof(heading),
            nullptr, nullptr, nullptr, nullptr, nullptr);
        std::cout << (i > 1 ? " | " : "") << heading;
    }
    std::cout << "\n";

    // Display all rows as text
    SQLRETURN result;
    while (SQL_SUCCEEDED(result = SQLFetch(stmt))) {
        for (SQLUSMALLINT i = 1; i <= columns; i++) {
            SQLCHAR value[256]{};
            SQLLEN length;

            SQLGetData(stmt, i, SQL_C_CHAR, value, sizeof(value), &length);
            std::cout << (i > 1 ? " | " : "")
                << (length == SQL_NULL_DATA ? "NULL" : (char*)value);
        }
        std::cout << "\n";
    }

    SQLCloseCursor(stmt);
    return result == SQL_NO_DATA;
}

int main() {
    SQLHENV env;
    SQLHDBC db;
    SQLHSTMT stmt;

    // connect to Zen
    SQLAllocHandle(SQL_HANDLE_ENV, SQL_NULL_HANDLE, &env);
    SQLSetEnvAttr(env, SQL_ATTR_ODBC_VERSION, (SQLPOINTER)SQL_OV_ODBC3, 0);
    SQLAllocHandle(SQL_HANDLE_DBC, env, &db);
    SQLCHAR connection[] = "Driver={Pervasive ODBC Interface};DBQ=DEMODATA;";
    if (!SQL_SUCCEEDED(SQLDriverConnectA(db, nullptr, connection,
        SQL_NTS, nullptr, 0, nullptr, SQL_DRIVER_NOPROMPT))) {
        std::cerr << "Connection failed!\n";
        return 1;
    }
    SQLAllocHandle(SQL_HANDLE_STMT, db, &stmt);

    // 1. SELECT: Retrieve courses
    SQLCHAR query1[] =
        "SELECT TOP 5 Name, Description, Credit_Hours "
        "FROM Course "
        "ORDER BY Name";
    if (!runQuery(stmt, "1. SELECT", query1)) return 1;
    system("pause");

    // 2. WHERE: Filter by department
    SQLCHAR query2[] =
        "SELECT Name, Description "
        "FROM Course "
        "WHERE Dept_Name = 'Art' ORDER BY Name";
    if (!runQuery(stmt, "2. WHERE", query2)) return 1;
    system("pause");

    // 3. ORDER BY: Sort by credit hours
    SQLCHAR query3[] =
        "SELECT TOP 5 Name, Credit_Hours "
        "FROM Course "
        "ORDER BY Credit_Hours DESC, Name";
    if (!runQuery(stmt, "3. ORDER BY", query3)) return 1;
    system("pause");

    // 4. AGGREGATES: Summarize courses by department
    SQLCHAR query4[] =
        "SELECT Dept_Name, COUNT(*) AS Course_Count, "
        "AVG(Credit_Hours) AS Avg_Credits "
        "FROM Course "
        "GROUP BY Dept_Name ORDER BY Dept_Name";
    if (!runQuery(stmt, "4. GROUP BY / Aggregates", query4)) return 1;
    system("pause");

    // 5. JOIN: Combine courses with their departments
    SQLCHAR query5[] =
        "SELECT TOP 5 c.Name, c.Description, d.Name AS Department "
        "FROM Course c "
        "INNER JOIN Dept d ON c.Dept_Name = d.Name "
        "ORDER BY c.Name";
    if (!runQuery(stmt, "5. JOIN", query5)) return 1;
    system("pause");

    // CLEANUP
    SQLFreeHandle(SQL_HANDLE_STMT, stmt);
    SQLDisconnect(db);
    SQLFreeHandle(SQL_HANDLE_DBC, db);
    SQLFreeHandle(SQL_HANDLE_ENV, env);

    return 0;
}
```

Press **Ctrl+F5**. The program runs one query, prints a title, a row of column headings, and the
rows, then waits for you to press a key. Each result looks like this, with columns separated by `|`:

```text
1. SELECT
Name | Description | Credit_Hours
...rows from the Course table...
Press any key to continue . . .
```

You'll see five of these in a row, labeled `1. SELECT` through `5. JOIN`. Compare what you see with the
SQL in each section above.

If you want to double-check anything, open Zen Control Center, open a SQL editor on DEMODATA, and run
the same query there. The results should match.

## 11. Understand the code

The SQL is the interesting part of this tutorial, but `runQuery` is worth a closer look, because it
works with *any* query, and that's different from what we've done before.

**It checks for errors first.** `SQLExecDirectA` runs the query. If it fails, the helper pulls the
SQL state and message out of ODBC with `SQLGetDiagRecA`, prints them, and returns `false`. `main` stops
as soon as one query fails.

**It asks the result how many columns it has.** In the first tutorial we knew we were selecting three
columns. Here we don't. `SQLNumResultCols` tells us how many columns came back,
and `SQLDescribeColA` gets each column's name for the headings. That's why the `AS` names in the
aggregate and join queries show up as headings.

**It reads every column as text.** For each row, it calls `SQLGetData` once per column and asks
for `SQL_C_CHAR`. ODBC converts numbers and other types to text for us, so one buffer works for
every column. That's perfect for a program that just displays results. If your program needs to do
math with a value, ask for the real type instead, like we did with `SQL_C_USHORT` for credit hours in
the first tutorial. This program also doesn't use `SQLBindCol`, which is the other way ODBC can map
columns to variables. It simply asks for each column with `SQLGetData` as it goes.

**It handles NULLs.** If the length that comes back is `SQL_NULL_DATA`, the column was NULL, and the
helper prints `NULL`.

**It checks until the end of the record set.** `SQLFetch` returns `SQL_NO_DATA` when there are no more
rows. Returning `result == SQL_NO_DATA` means the helper reports success only if it reached the end
of the results normally, not because something went wrong in the middle.

**It cleans up after itself.** `SQLCloseCursor` closes the result set so the same statement handle
can run the next query.

A few shortcuts to be aware of, since this is tutorial code:

- The text buffers are fixed sizes: 64 characters for headings and 256 for values. A longer value would be cut off, and the code doesn't check for that.
- If something fails, the program returns without freeing its ODBC handles. A real application should clean up on every exit path.
- As mentioned earlier, the queries use literal values. Use parameters for anything that comes from outside your code.

### Simplifying data access with C++ libraries

Working with raw ODBC means a lot of handles, buffers, and return codes. That's deliberate here, so you can see what's happening. As your applications get more complex, though, you may want something
that cuts down on the boilerplate.

Two open-source C++ libraries are worth a look:

- [**SOCI**](https://github.com/SOCI/soci) handles SQL execution, parameter binding, and mapping database rows to C++ objects.
- [**nanodbc**](https://github.com/nanodbc/nanodbc) is a lightweight C++ wrapper around ODBC.

Both can talk to databases through a generic ODBC connection, so they're worth exploring for
Zen applications. Compatibility with individual Zen features isn't guaranteed, so test them against your own queries before relying on them.

## Summary

You started with a table of raw rows and turned it into answers:

- **`SELECT`** picks the columns you want
- **`WHERE`** keeps only the rows that match
- **`ORDER BY`** puts them in the order you want
- **Aggregates** like `COUNT` and `AVG` boil many rows down to a number
- **`GROUP BY`** does that once per category
- **`JOIN`** brings related tables together

## Try it yourself

- **Change the filter.** Swap `'Art'` for another department, or use `Credit_Hours >= 4`, a `LIKE` pattern on `Name`, or a combination with `AND` and `OR`.
- **Flip the sort.** Change `DESC` to `ASC`, or sort by a different column.
- **Try `SUM`.** Add `SUM(Credit_Hours)` to the `GROUP BY` query to see total credit hours per department.
- **Try more tables.** Explore `Class` and others in Zen Control Center and write a join of your own.
- **Break one on purpose.** Misspell a column name and watch `runQuery` report the error.
- **Add a parameter.** Rewrite the `WHERE` query to use `?`, following the steps in [Go Beyond Hello World: Perform CRUD Operations With Actian Zen](https://www.actian.com/blog/developer/go-beyond-hello-world-perform-crud-operations-with-actian-zen/).

To go deeper into SQL, start with the [Zen v17 documentation](https://docs.actian.com/zen/v17/),
which covers Zen's SQL syntax and extensions.
Any good general SQL reference will teach you the rest, since most of what you've learned
here works in other databases too.

## What's next: vector search

Everything in this tutorial (`WHERE`, `ORDER BY`, `JOIN`) is about to get a lot more interesting.

That's because the Zen v17 AI edition you installed in the first tutorial can search
by *meaning*, not just by exact values. This is called **vector search**. Instead of asking
"which rows have this exact text," you ask "which rows are most similar to this?" and get
back the closest matches.

You can do this from SQL. Zen has a function called **`vector_collection_search`** that
you use in the `FROM` clause of a query, a bit like a table. For each match, it returns a
score in a column called **`SIMILARITY_SCORE`**, which tells you how close the match
is. Because it's a column, you can treat it like any other:

- filter on it with `WHERE`, to throw away weak matches
- sort on it with `ORDER BY ... DESC`, to put the best matches first
- join the results to ordinary tables, to bring in the rest of the data about each match

You can see a Python example in [Build a Support Ticket Search Tool With Python](https://www.actian.com/blog/build-a-support-ticket-search-tool-with-python/), if you'd like a preview.
It uses `vector_collection_search`, filters and sorts on `SIMILARITY_SCORE`, and joins the results to a regular table.

The next few posts in this series will be about vector search in Zen AI: setting up a
collection, getting data into it, and querying it with `vector_collection_search` from C++.

### References

- [Hello World With Actian Zen (Tutorial 1)](https://www.actian.com/blog/developer/hello-world-with-actian-zen/)
- [Go Beyond Hello World: Perform CRUD Operations With Actian Zen](https://www.actian.com/blog/developer/go-beyond-hello-world-perform-crud-operations-with-actian-zen/)
- [Actian Zen v17 documentation](https://docs.actian.com/zen/v17/)
- [Actian: Zen v17 ODBC API support](https://docs.actian.com/zen/v17/odbc/intro.htm)
- [Build a Support Ticket Search Tool With Python](https://www.actian.com/blog/build-a-support-ticket-search-tool-with-python/)
- [SOCI](https://github.com/SOCI/soci) 
- [nanodbc](https://github.com/nanodbc/nanodbc)