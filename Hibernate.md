## Introduction

  Hibernate framework simplifies the development of java application to interact with the database. Hibernate is an open source, lightweight, ORM (Object Relational Mapping) tool. An ORM tool simplifies the data creation, data manipulation and data access. It is a programming technique that maps the object to the data stored in the database.

## Advantages

1. Opensource and Lightweight: Hibernate framework is opensource under the LGPL license and lightweight.
2. Fast performance: The performance of hibernate framework is fast because cache is internally used in hibernate framework. There are two types of cache in hibernate framework first level cache and second level cache. First level cache is enabled bydefault.
3. Database Independent query: HQL (Hibernate Query Language) is the object-oriented version of SQL. It generates the database independent queries. So you don't need to write database specific queries. Before Hibernate, If database is changed for the project, we need to change the SQL query as well that leads to the maintenance problem.
4. Automatic table creation: Hibernate framework provides the facility to create the tables of the database automatically. So there is no need to create tables in the database manually.
5.Simplifies complex join: To fetch data form multiple tables is easy in hibernate framework.
6. Provides query statistics and database status: Hibernate supports Query cache and provide statistics about query and database status.

## Elements of Hibernate Architecture

For creating hibernate application we must know the following elements of hibernate:

### SessionFactory

The SessionFactory is a factory of session and client of ConnectionProvider. It holds second level cache (optional) of data. The org.hibernate.SessionFactory interface provides factory method to get the object of Session.

### Session

The session object provides an interface between the application and data stored in the database. It is a short-lived object and wraps the JDBC connection. It is factory of Transaction, Query and Criteria. It holds a first-level cache (mandatory) of data. The org.hibernate.Session interface provides methods to insert, update and delete the object. It also provides factory methods for Transaction, Query and Criteria.

### Transaction

The transaction object specifies the atomic unit of work. It is optional. The org.hibernate.Transaction interface provides methods for transaction management. @Transactional annotation is used to make session transactional.

### ConnectionProvider

It is a factory of JDBC connections. It abstracts the application from DriverManager or DataSource. It is optional. We can create a java based or xml based configuration of Application-Context to store JDBC connection as well as beans of SessionFactory and TransactionManager.

### TransactionFactory

It is a factory of Transaction. It is optional.

Hibernate provides following mappings:
1. One-To-One(@One-To-One annotation)
2. One-To-Many(@One-To-Many annotation)
3. Many-To-One(@Many-To-One) annotaion

@Entity annotaion is used to create table in Database using Java class.
@Id annotaion is used to associate primery key of the table.