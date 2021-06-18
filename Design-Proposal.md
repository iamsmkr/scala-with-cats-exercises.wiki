## Design Proposal
### Premise
As our data grows, so does the complexity of their relationship with each other. Using relational measures soon start to seem unfit for two reasons:
1. It starts to become difficult to express such relationships as relational data, and
2. Making sense of data and their relationships. Even simple questions may require complex relational queries to answer.

There are another breed of database systems that allow us to represent such data as property data models or graphs. Aptly called as Graph Database Systems.

### Proposal
The setup that the given problem statement provides mimics a typical legacy deployment where we have a RDMS that is failing to keep up with data and their ever growing relationships and soon an alternative must be brought in place to address the issue at hand.

To solve this problem, we can use a graph database instead, such as, **NEO4J**. It has an excellent support provided for variety of languages and libraries. Most notable of all being **Apollo Server** which is an out of the box implementation of an API server providing **GraphQL** endpoints as API query language.

In order to ETL data from **Postgresql** we could employ **Reactive streams** implementations such as **Akka Streams**. Reactive streams are excellent solution to ETL data in a *non-blocking*, *back-pressured* and *resilient* way.

<br/>

[![design1.png](https://i.postimg.cc/gcgcJZLP/design1.png)](https://postimg.cc/7bTrtbNB)

<br/>

### Property Data Model
To help us decide on the property data model to represent the relational data we have from Postgresql as graphs we must first look out for questions that our data model should be able to answer as efficiently as possible.

#### Questions (Non-Exhaustive)
1. Retrieve list of all people?
2. Retrieve people by their name?
3. People born in same year?
4. People died in same year?
5. Six degree of separation?
6. Which other movies did a director directed, writer wrote, actress acted in?
7. What are the movies a person is known for?
8. Top rated movies from the same genre? 
9. Who are directors and writers, etc of a movie? 
10. All time top rated movies?
11. Movies released in year?

Please note that this is a non-exhaustive list of question. But could arguably be enough to help design a property data model.

 