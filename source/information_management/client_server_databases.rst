Client-Server Databases
=======================

A **client-server database** is a database architecture in which a central database server manages and stores data, while multiple client applications connect to this server over a network to access and manipulate that data.

The basic purpose of this architecture is to:

- Provide a **centralized, consistent** data store for an organization.
- Allow **multiple users** to work with the same data simultaneously.
- Enable **controlled access**, security, and reliability through a dedicated database management system (DBMS).

.. admonition:: Key Idea
    :class: tip

    In a client-server database, the server focuses on storing and managing data, while clients focus on interacting with users and sending requests to the server.


Client vs. Server Responsibilities
++++++++++++++++++++++++++++++++++

.. grid:: 1
    :gutter: 3

    .. grid-item-card:: Server Responsibilities

        The database server** runs a DBMS and is responsible for:

        .. grid:: 1
            :class-row: surface
            :gutter: 3

            .. grid-item-card:: Data storage

                Maintaining tables, indexes, and metadata.

            .. grid-item-card:: Query processing

                Interpreting and executing SQL queries.

            .. grid-item-card:: Transaction management

                Ensuring atomicity, consistency, isolation, and durability (ACID).

            .. grid-item-card:: Concurrency control

                Managing simultaneous access by multiple clients.

            .. grid-item-card:: Security and access control

                Enforcing user roles, privileges, and authentication.

            .. grid-item-card:: Backup and recovery

                Protecting data against failures.

    .. grid-item-card:: Client Responsibilities

        The **client** is typically an application (desktop, web, or mobile) that connects to the database server. It is responsible for:

        .. grid:: 1
            :class-row: surface
            :gutter: 3

            .. grid-item-card:: User interaction

                Presenting forms, reports, and dashboards.

            .. grid-item-card:: Business logic

                Implementing rules such as validation, calculations, and workflows.

            .. grid-item-card:: Sending queries

                Constructing SQL statements and transmitting them to the server.
            
            .. grid-item-card:: Displaying results

                Formatting and presenting data returned by the server.

        .. important::

            Clients do not need to know how data is physically stored or indexed. They only need to know how to send requests and interpret the results.


Standalone vs. Client-Server Databases
++++++++++++++++++++++++++++++++++++++

A **standalone database** (also called a **local** or **desktop database**) is installed and used on a single machine. The application and the database engine run on the same computer, and data is typically accessed by one user at a time.

In contrast, a **client-server database** separates the database engine from the client application and allows multiple users to connect over a network.

+------------------+---------------------------+-------------------------------------------------------+
| Aspect           | Standalone Database       | Client-Server Database                                |
+==================+===========================+=======================================================+
| Location of data | Local machine             | Central server                                        |
+------------------+---------------------------+-------------------------------------------------------+
| Number of users  | Typically single user     | Multiple concurrent users                             |
+------------------+---------------------------+-------------------------------------------------------+
| Access method    | Direct local access       | Network-based access (LAN, WAN, internet)             |
+------------------+---------------------------+-------------------------------------------------------+
| Management       | Limited administration    | Dedicated DBMS with advanced administration           |
+------------------+---------------------------+-------------------------------------------------------+
| Scalability      | Restricted to one machine | Designed to scale with hardware and network resources |
+------------------+---------------------------+-------------------------------------------------------+

.. admonition:: Example Scenario
    :class: hint

    Consider a medium-sized retail company with several branches. The company needs to manage customer records, product inventories, and sales transactions.

    A **client-server solution** might use a PostgreSQL database server located at the head office. Each branch has client applications (e.g. point-of-sale systems) that connect to the central server via a secure network. When a sale is made, the client application sends an SQL ``INSERT`` statement to record the transaction and an ``UPDATE`` statement to adjust inventory levels. The server processes these requests, ensures transaction integrity, and stores the data centrally.

    This architecture allows managers to run consolidated reports across all branches, ensures consistent inventory data, and provides a single point for backup and security management.


Client-Server Database Architecture
+++++++++++++++++++++++++++++++++++

Client-server database architecture describes how responsibilities for **user interaction**, **application/business logic**, and **data storage** are distributed across different components in a system. Understanding this structure is essential for evaluating database systems in terms of reliability, scalability, efficiency, and security.

.. grid:: 1
    :gutter: 3

    .. grid-item-card:: Two-Tier Architecture

        In a **two-tier architecture**, the system is divided into two: **client layer**, runs the user interface and often some business logic; and, **database server layer**, stores data and executes queries.

        The client application connects directly to the database server, typically using SQL over a network. This model is common in small to medium systems, such as desktop inventory application that connects directly to a central database.

        .. admonition:: Example
            :class: hint

            A university uses a desktop application for course registration. The application installed on staff PCs contains forms and some validation rules (client layer). It connects directly to an Oracle database (database server layer) to retrieve and update student records using SQL.

    .. grid-item-card:: Three-Tier Architecture

        A **three-tier architecture** introduces an additional layer between client and database: **client layer**, user interface; **application/business logic layer**, server-side application that implements rules and workflows; and, **database server layer**, DBMS responsible for data storage, indexing, transactions, and security.

        The client does not talk directly to the database. Instead, it sends requests to the application server, which then interacts with the database. This separation improves scalability, maintainability, and security.

        .. admonition:: Example
            :class: hint

            An online banking system uses:

            - A web browser or mobile app as the **client layer**.
            - A web application server that enforces rules (e.g. daily transfer limits) as the **application/business logic layer**.
            - A secure relational database storing accounts, transactions, and audit logs as the **database server layer**.


Layers in Client-Server Architecture
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. grid:: 1
    :gutter: 3

    .. grid-item-card:: Client Layer

        The **client layer** is responsible for:

        - Presenting data to users.
        - Collecting input and performing basic validation.
        - Sending requests to the application or database server.

    .. grid-item-card:: Application/Business Logic Layer

        The application/business logic layer contains the rules that define how the organization operates:

        - Implements workflows.
        - Enforces business constraints.
        - Coordinates data access by constructing and executing queries on the database.

    .. grid-item-card:: Database Server Layer

        The **database server layer** is managed by a DBMS and is responsible for:

        - Storing and organizing data using schemas and indexes.
        - Ensuring transaction reliability (ACID properties).
        - Managing security (authentication, authorization, encryption).
        - Optimizing query performance.


Data Flow Between Client and Server
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In both two-tier and three-tier architectures, data flows through a series of steps:

1. The user performs an action on the client.
2. The client sends a request:
    - In two-tier: directly to the database.
    - In three-tier: to the application server.
3. The application server (if present) applies business logic and issues queries to the database.
4. The database server processes the query, accesses stored data, and returns results.
5. The application server formats the results and sends them back to the client.
6. The client displays the data to the user in a suitable format.

.. admonition:: Design and Analysis
    :class: tip

    When designing or evaluating a database system, consider where validation, security checks, and business rules are implemented. Moving critical logic from the client to the application and database layers usually improves reliability, scalability, and protection from sensitive information.


Database Server
+++++++++++++++

A **database server** is a dedicated computer system that stores, managers, and provides controlled access to data afor multiple users and applications. It acts as the central point where data is kept, processed, and protected, ensuring that information is available, consistent, and secure.

In an organizational environment, application servers, web servers, and client machines connect to the database server to retrieve, insert, update, or delete data. This separation of roles allows applications to focus on business logic while the database server focuses on data management.

.. admonition:: Key Idea
    :class: tip

    The database server is the backbone of information systems, providing reliable, efficient, and secure data services to many users and applications at the same time.


Database Management System (DBMS)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A **Database Management System (DBMS)** is the software running on the database server that provides an interface between users/applications and the stored data. It controls how data is defined, stored, accessed, and maintained.

The DBMS provides a **declarative query language** (such as SQL) that allows users to specify what data they need, while the DBMS decides how to retrieve it efficiently.


Database Server Responsibilities
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The database server, through the DBMS, has several responsibilities:

.. grid:: 1
    :gutter: 3

    .. grid-item-card:: Data definition and organization

        Creating tables, views, indexes, and other structures to organize data.

    .. grid-item-card:: Data storage and retrieval

        Storing data on disk and returning it efficiently when requested.

    .. grid-item-card:: Security and access control

        Managing user accounts, roles, and permissions to protect data.

    .. grid-item-card:: Reliability and recovery

        Ensuring data is not lost and can be recovered after failures.

    .. grid-item-card:: Performance optimization

        Using indexes, caching, and query optimization to improve efficiency.

.. tip::

    When analyzing an existing database system, focus on how well the server fulfills these responsibilities in terms of reliability, scalability, efficiency, and security.


Centralized Data Storage
^^^^^^^^^^^^^^^^^^^^^^^^

A database server typically provides centralized data storage, meaning that all critical organizational data is stored in one logicla location rather than scattered across individual devices.

Advantages of centralized storage include:

.. grid:: 1
    :gutter: 3

    .. grid-item-card:: Consistency

        Everyone accesses the same up-to-date data, reducing duplication and conflicts.

    .. grid-item-card:: Security

        Data protection measures (authentication, authorization, encryption) can be applied uniformly.

    .. grid-item-card:: Backup and recovery

        It is easier to implement systematic backup strategies and disaster recovery plans.

    .. grid-item-card:: Scalability

        Storage and processing capacity can be increased on the server as data volume grows.

.. admonition:: Example
    :class: hint

    In a university system, student records, course registrations, and grades are stored centrally on a database server so that different departments can access consistent information.


Query Processing
^^^^^^^^^^^^^^^^

**Query processing** is the way the DBMS interprets and executes requests for data, typically written in SQL. The database server receives a query, validates it, determines the most efficient way to execute it, and returns the result.

A simplified SQL query might look like:

.. code-block:: sql

    SELECT student_id, name, gpa
    FROM students
    WHERE gpa >= 3.5;

The database server parses and checks the query for correctness, generates an execution plan (e.g. uses indexes, joins tables efficiently), and retrieves the requested rows and sends them back to the client.

Efficient query processing is essential for system performance, especially when many users are accessing the database simultaneously.


Transaction Management
^^^^^^^^^^^^^^^^^^^^^^

**Transaction management** ensures that groups of operations on the database are executed safely and consistently. A **transaction** is a logical unit of work that must either be completed fully or not at all.

Transactions are commonly described by the ACID properties:

.. grid:: 1
    :gutter: 3

    .. grid-item-card:: Atomicity

        All operations in a transaction succeed or none do.

    .. grid-item-card:: Consistency

        Transactions move the database from one valid state to another.

    .. grid-item-card:: Isolation

        Concurrent transactions do not interfere with each other.

    .. grid-item-card:: Durability

        Once a transaction is committed, its results are permanent even after failures.

.. admonition:: Example
    :class: hint

    In an online banking system, transferring money from Account A to Account B involves decreasing the balance of A and increasing the balance of B. The database server treats these updates as a single transaction. If any part fails, both changes are rolled back to prevent inconsistent data.