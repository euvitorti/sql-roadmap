# What is a Relational Database Management System (RDBMS)?

A relational database is a way of storing data where information is organized into **tables** that are connected to each other through predefined relationships.

Each table is made of:

* **Rows**, which represent individual records (for example, one customer)
* **Columns**, which represent attributes of those records (such as name, email, or address)

Because the structure is tabular and standardized, data can be accessed, combined, and analyzed in many different ways without changing how it is physically stored.

Tables can be **joined** together to extract meaningful insights. For instance, you can connect customers to their purchases to understand buying patterns. In short, a relational database stores structured data with clear and well-defined relationships.

---

## Why are relational databases important?

Before relational databases existed, data was commonly stored using hierarchical models, similar to folder trees. Although these systems could handle large amounts of data, they were:

* Hard to modify
* Difficult to query relationships
* Tightly coupled to specific applications
* Dependent on technical specialists

The relational model solved these problems by separating **data storage** from **data usage**. Users and applications no longer need to worry about where or how data is physically stored. They can focus on querying and manipulating data logically, which made databases more flexible, powerful, and accessible.

---

## Benefits of relational databases

### 1. Data integrity

Relational databases enforce rules that keep data **accurate, consistent, and reliable**. This is done through constraints such as:

* Primary keys
* Foreign keys
* NOT NULL
* UNIQUE
* CHECK
* DEFAULT values

These rules ensure that data follows business logic. Additionally, relational databases allow advanced logic through **triggers** and **stored procedures**, which automatically execute code when certain actions occur in the database.

---

### 2. Security

Relational database systems provide fine-grained access control. Administrators can define:

* Who can read data
* Who can modify data
* Who can delete data

Permissions can be applied at very detailed levels, even down to specific columns or rows, making relational databases highly secure.

---

### 3. Backup and disaster recovery

Most relational databases support data export and import, making backups easy to create. Modern cloud-based databases go further by continuously replicating data, allowing systems to recover lost information very quickly in case of failure.

---

### 4. Community and ecosystem

Many relational databases are open source and widely adopted. They benefit from strong communities that constantly improve the software. This ecosystem provides tools, libraries, documentation, and long-term support, making relational databases easier to learn and use.

---

## How do relational databases work?

Relational databases allow applications to retrieve and combine data dynamically, without needing to change the underlying table structures.

Key components include:

---

### Data model

Data is represented using **tables**, which usually map to real-world entities like users, orders, or products.

* Columns define the type of data (attributes)
* Rows store actual values
* Each row is uniquely identified by a **primary key**

Relationships between tables are created using **foreign keys**, which reference primary keys in other tables. This allows data from multiple tables to be linked logically. For example, an order can reference the customer who placed it.

---

### SQL (Structured Query Language)

SQL is the standard language used to interact with relational databases. It became an official standard in the 1980s and is supported by all major relational database systems.

With SQL, you can:

* Insert, update, and delete data
* Query and filter records
* Manage database structures and permissions

SQL uses readable, English-like keywords and integrates easily with programming languages such as Java, Python, and others.

---

### Transactions

A transaction is a sequence of one or more SQL operations treated as a single unit of work.

Transactions follow an **all-or-nothing** principle:

* If every operation succeeds, the transaction is committed
* If any operation fails, all changes are rolled back

This guarantees that partial updates never leave the database in an inconsistent state.

---

## ACID compliance

Relational databases follow the ACID principles to ensure reliability:

* **Atomicity**: A transaction must fully succeed or fully fail.
* **Consistency**: Data must always follow defined rules and constraints.
* **Isolation**: Concurrent transactions do not interfere with each other.
* **Durability**: Once a transaction is committed, its changes are permanent.

---

## Types of databases

Different databases are optimized for different data models:

* **Relational**: Data stored in tables with fixed schemas
* **Key-Value**: Data stored as simple key and value pairs
* **Document**: Data stored as documents (JSON, XML)
* **Graph**: Data stored as nodes and relationships, ideal for complex connections

---

## Relational vs Non-Relational (NoSQL) databases

The main difference lies in **data structure**.

Relational databases:

* Use tables with fixed schemas
* Store structured data
* Rely heavily on SQL
* Enforce strong consistency and integrity

Non-relational (NoSQL) databases:

* Do not use tables
* Support flexible or schema-less data
* Store data as documents, key-value pairs, or graphs
* Are designed for scalability and specific use cases

While relational databases traditionally follow ACID, many NoSQL databases use a more flexible consistency model (often called BASE). However, modern NoSQL systems can also support strong consistency and ACID-like guarantees.
