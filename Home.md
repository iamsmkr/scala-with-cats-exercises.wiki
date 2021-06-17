## Data Denormalization
Before we could ETL data from relations to graphs, it would be preferrable to denormalize the data to suit the purpose of efficient consumption. This could be achieve by creating relational views in any RDBMS. This however would require a bit of probe into the data and their relations for the purpose of validation before morphing them into graphs.

### Data Probe
#### Availability of Person Details
First we need to verify people identified by `nconst` across all tables have pertaining details in table `name_basics`. People that don't fulfill this criteria must be eliminated for a person without any detail is irrelevant. We can verify the same with following queries:

```
SELECT count(*) FROM (
	SELECT regexp_split_to_table(directors, E',') AS nconst FROM title_crew UNION
	SELECT regexp_split_to_table(writers, E',') AS nconst FROM title_crew 
) as crew LEFT JOIN (
	SELECT nconst FROM name_basics
) AS people ON crew.nconst = people.nconst WHERE people.nconst ISNULL
```

[![dp1.jpg](https://i.postimg.cc/J4PzgHBD/dp1.jpg)](https://postimg.cc/yk3K3djs)

```
SELECT count(*) FROM (
	SELECT regexp_split_to_table(directors, E',') AS nconst FROM title_crew UNION
	SELECT regexp_split_to_table(writers, E',') AS nconst FROM title_crew 
) as crew LEFT JOIN (
	SELECT nconst FROM name_basics
) AS people ON crew.nconst = people.nconst WHERE crew.nconst ISNULL
```

Here, we can see that there are entries in `title_crew` that have no details in table `name_basics`.




#### Availability of Movie Details
First we need to verify if movies identified by `tconst` across all tables has necessary details present in table `title_basics`. Movies that don't fulfill this criteria must be eliminated for movies without any details are irrelevant.





#### Consolidated Crew Info
Notice that information that a role of a **director** and a **writer** a person plays in a movie in table `title_crew` is overlapping with the similar information from table `title_principals`. However, not all information present in `title_crew` is available in `title_principals`. We can verify the same with following queries:

```
SELECT count(*) FROM (
	SELECT tconst,regexp_split_to_table(directors, E',') AS directors FROM title_crew
) as crew LEFT JOIN (
	SELECT tconst,nconst AS directors FROM title_principals WHERE category='director'
) AS principals ON crew.tconst = principals.tconst WHERE principals.tconst ISNULL
```

```
SELECT count(*) FROM (
	SELECT tconst,regexp_split_to_table(directors, E',') AS directors FROM title_crew
) as crew LEFT JOIN (
	SELECT tconst,nconst AS directors FROM title_principals WHERE category='director'
) AS principals ON crew.tconst = principals.tconst WHERE crew.tconst ISNULL
```



### Criterias Data Must Fulfill
To be able to aptly represent our data as graphs we need to make sure it qualifies following criterias:

1. Details of movies a person is "known for" must always be present. There is no way to create a graph node against a movie without details and subsequently establish the pertaining relationship with the person.



2. A person identified by a given "id" must always have details.
3. Movies may or may not have ratings and votes against them.
4. 
