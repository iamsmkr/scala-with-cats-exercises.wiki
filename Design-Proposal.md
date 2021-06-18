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


