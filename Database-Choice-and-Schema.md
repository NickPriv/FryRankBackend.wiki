## Database Choice ##

NoSQL as a database makes sense for our use case. Here are a few reasons why:

1. No strict schema definition. In a typical document store (the NoSQL implementation I am proposing), we have easy flexibility in adjusting our schema as we build out new features. This is because a document store does not enforce a certain schema. Instead, we have the freedom to adjust the schema and datatypes at any time.
2. We can run it like a SQL database while having the freedom of NoSQL discussed in the previous point. In our document store, we can hold a series of objects of the same datatype, which will be analogous to the columns and rows present in an SQL database.
3. Scalability. NoSQL databases are constructed with sharding in mind and is easier to implement than on SQL databases.

## Ok cool. But what's a benefit of SQL we'll miss out on?
A benefit of SQL is ACID. That stands for Atomicity, Consistency, Isolation, and Durability. These traits ensure that we maintain data reliability and integrity. However, with a NoSQL implementation, we can provide safeguards to achieve an approximation of ACID. Examples:
1. To ensure Atomicity, we will not perform complex transactions that require multiple CRUD operations.
2. To ensure Consistency, we can verify data being added to the database using validation such as the `@NonNull` annotation.
3. To ensure Isolation, we can keep objects tied to a single user so each user can only mutate (update and delete) items they "own"
4. To ensure Durability, we can publish transaction logs that allow reconstruction of data in the case of system failure

## Alright, sounds good. So what will our schema look like? ##
Our initial schema can look like this:

#### Reviews Table ####
A collection of **Review** objects

Review:
- reviewId (String): A UUID to uniquely identify the review
- restaurantId (String): An ID to reference the restaurant associated with the review
- score (Double): A decimal number between 0 and 10 representing the score
- title (String): A string for the review title inputted by the user
- body (String): A string containing the review body text inputted by the user

In the future, we can add to this schema by for example storing a user identifier or an image upload link.

#### Restaurants Table ####
A collection of **Restaurant** objects

Restaurant:
- restaurantId (String): A UUID to uniquely identify the restaurant
- name (String): The name of the restaurant
- address (String): The address of the restaurant

In the future, we can add to this schema by for example storing the GPS coordinates of the restaurant so the application can sort them by proximity to the user's location. Additionally, we can eliminate this table in the future by relying on an integration with an external data store such as Google Maps' Places API.

## How will we host our DB? ##

We can use MongoDB with our Spring Boot application. [Here](https://github.com/alphamu/java-springboot-mongodb-bootstrap) is a sample repository. It is free to start using MongoDB, and we can run it locally. 

## Hey, I want some resources to read more about the topics discussed here ##
Alright, here ya go:
- SQL vs. NoSQL, and document stores: https://circleci.com/blog/sql-vs-nosql-databases/
- ACID: https://www.databricks.com/glossary/acid-transactions