## Property Data Model
To help us decide on the property data model to represent the relational data we have from Postgresql as graphs we must first look out for questions that our data model should be able to answer as efficiently as possible.

### Questions (Non-Exhaustive)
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

This is a non-exhaustive list of questions but could arguably be enough to help design a property data model.

 [![datamodel.png](https://i.postimg.cc/HnD4CZG4/datamodel.png)](https://postimg.cc/1nBNGK3f)

An example graph would look something similar to this in Neo4j browser:

[![graph.png](https://i.postimg.cc/RZsYzBg7/graph.png)](https://postimg.cc/xXm5KWD8)

Notice the `!` against node properties. These represent *unique* and *exists* constraints. Following are constraints DDLs in Neo4j's cypher query language:

```
CREATE CONSTRAINT unique_movieid_constraint IF NOT EXISTS ON (m:Movie) ASSERT m.movieId IS UNIQUE

CREATE CONSTRAINT movieid_exists_constraint ON (m:Movie) ASSERT exists(m.movieId)

CREATE CONSTRAINT unique_year_constraint IF NOT EXISTS ON (y:Year) ASSERT y.year IS UNIQUE

CREATE CONSTRAINT year_exists_constraint ON (y:Year) ASSERT exists(y.year)

CREATE CONSTRAINT unique_genre_constraint IF NOT EXISTS ON (g:Genre) ASSERT g.type IS UNIQUE

CREATE CONSTRAINT genre_exists_constraint ON (g:Genre) ASSERT exists(g.type)

CREATE CONSTRAINT unique_personid_constraint IF NOT EXISTS ON (p:Person) ASSERT p.personId IS UNIQUE

CREATE CONSTRAINT personid_exists_constraint ON (p:Person) ASSERT exists(p.personId)

CREATE CONSTRAINT unique_person_name_constraint IF NOT EXISTS ON (p:Person) ASSERT p.name IS UNIQUE

CREATE CONSTRAINT person_name_exists_constraint ON (p:Person) ASSERT exists(p.name)

CREATE CONSTRAINT person_professions_exists_constraint ON (p:Person) ASSERT exists(p.professions)

CREATE CONSTRAINT unique_movie_title_constraint IF NOT EXISTS ON (m:Movie) ASSERT m.title IS UNIQUE

CREATE CONSTRAINT movie_title_exists_constraint ON (m:Movie) ASSERT exists(m.title)

CREATE CONSTRAINT movie_runtime_exists_constraint ON (m:Movie) ASSERT exists(m.runtime)

CREATE CONSTRAINT movie_adult_exists_constraint ON (m:Movie) ASSERT exists(m.adult)

CREATE CONSTRAINT movie_average_rating_exists_constraint ON (m:Movie) ASSERT exists(m.avgRating)

CREATE CONSTRAINT movie_number_of_votes_exists_constraint ON (m:Movie) ASSERT exists(m.numVotes)
```

With this property data model and probably the apollo server in place we could answer aforementioned questions using Neo4j's cypher query language as follows:
