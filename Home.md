## Data Denormalization
Before we could ETL data from relations to graphs, it would be preferrable to denormalize our data to prepare it for the purpose of efficient consumption. Denormalization could be achieved by creating relational views in an RDBMS. This however would require a bit of probe into the data and their relationship to each other before morphing them into graphs.

### Data Probe
#### Validation of Person Details
First we need to verify if people identified by `nconst` across all tables have pertaining details in table `name_basics`. People that don't fulfill this criteria must be eliminated; for a person without any details is irrelevant. We can verify the same with following queries:

```sql
SELECT count(*) FROM (
	SELECT regexp_split_to_table(directors, E',') AS nconst FROM title_crew UNION
	SELECT regexp_split_to_table(writers, E',') AS nconst FROM title_crew 
) as crew LEFT JOIN (
	SELECT nconst FROM name_basics
) AS people ON crew.nconst = people.nconst WHERE people.nconst ISNULL
```

[![dp1.png](https://i.postimg.cc/4xgjzW3p/dp1.png)](https://postimg.cc/dL5WFmr0)

```sql
SELECT count(*) FROM (
	SELECT regexp_split_to_table(directors, E',') AS nconst FROM title_crew UNION
	SELECT regexp_split_to_table(writers, E',') AS nconst FROM title_crew 
) as crew LEFT JOIN (
	SELECT nconst FROM name_basics
) AS people ON crew.nconst = people.nconst WHERE crew.nconst ISNULL
```

[![dp2.png](https://i.postimg.cc/Hk9R3bJR/dp2.png)](https://postimg.cc/pmysLhJJ)

Notice that there are entries in `title_crew` that have no details in table `name_basics` and not the other way around. We can get rid of such entries from `title_crew`. This is achieve by creating intermediary view:

```sql
CREATE VIEW crew AS
SELECT tconst,nconst,category FROM (
	SELECT tconst,regexp_split_to_table(directors, E',') AS nconst,'director' AS category FROM title_crew UNION
	SELECT tconst,regexp_split_to_table(writers, E',') AS nconst,'writer' AS category FROM title_crew 
) AS nested WHERE nconst IN (
	SELECT crew.nconst FROM (
		SELECT regexp_split_to_table(directors, E',') AS nconst FROM title_crew
	) AS crew INNER JOIN (
		SELECT nconst FROM name_basics
	) AS people ON crew.nconst = people.nconst 
        UNION
	SELECT crew.nconst FROM (
		SELECT regexp_split_to_table(writers, E',') AS nconst FROM title_crew
	) AS crew INNER JOIN (
		SELECT nconst FROM name_basics
	) AS people ON crew.nconst = people.nconst
)
```

This again could be verified as above with following queries:
```sql
SELECT crew.nconst FROM (
	SELECT nconst FROM crew
) as crew LEFT JOIN (
	SELECT nconst FROM name_basics
) AS people ON crew.nconst = people.nconst WHERE people.nconst ISNULL 

SELECT crew.nconst FROM (
	SELECT nconst FROM crew
) as crew LEFT JOIN (
	SELECT nconst FROM name_basics
) AS people ON crew.nconst = people.nconst WHERE crew.nconst ISNULL 
```

We don't need to perform this validation on table `title_principals` because column `nconst` in table `title_principals` has a foreign key constraint against `nconst` from `name_basics`.

```sql
CREATE TABLE IF NOT EXISTS title_principals (
    tconst          VARCHAR(10),
    ordering        INTEGER,
    nconst          VARCHAR(10),
    category        VARCHAR(100),
    job             VARCHAR(300),
    characters      VARCHAR(500),
    PRIMARY KEY (tconst, ordering, nconst),
    FOREIGN KEY (tconst) REFERENCES title_basics(tconst),
    FOREIGN KEY (nconst) REFERENCES name_basics(nconst)
);
```

#### Validation of Movie Details
Similarly, we need to verify if movies identified by `tconst` across all tables has necessary details present in table `title_basics`. Movies that don't fulfill this criteria must be eliminated for movies without any details are irrelevant. This validation however is only required for movies that a person is "known for" because column `tconst` from tables `title_crew`, `title_ratings` and `title_principals` have a foreign key constraints against column `tconst` from table `title_basics`, as explained above.

Following queries reveal that there indeed are mentions of movies a person is known for in `name_basics` table that have to pertaining details in `title_basics`. Such entries are of no relevance and must be eliminated. It can be noticed in second query that this is not true other way around.

```sql
SELECT count(*) FROM (
	SELECT regexp_split_to_table(knownfortitles, E',') AS tconst FROM name_basics 
) as knownfor LEFT JOIN (
	SELECT tconst FROM title_basics
) AS movies ON knownfor.tconst = movies.tconst WHERE movies.tconst ISNULL 
```

[![dp3.png](https://i.postimg.cc/4xTZBV5T/dp3.png)](https://postimg.cc/2VTP5qMH)

```sql
SELECT count(*) FROM (
	SELECT regexp_split_to_table(knownfortitles, E',') AS tconst FROM name_basics 
) as knownfor LEFT JOIN (
	SELECT tconst FROM title_basics
) AS movies ON knownfor.tconst = movies.tconst WHERE knownfor.tconst ISNULL 
```

[![dp4.png](https://i.postimg.cc/GmJRNt7T/dp4.png)](https://postimg.cc/Bj6RPSGJ)

We could create relational view to reflect elimination of movies that a person is known for but have no details:

```sql
CREATE VIEW knownfor AS
SELECT * FROM (
	SELECT regexp_split_to_table(knownfortitles, E',') AS tconst,nconst FROM name_basics
) AS nested WHERE tconst IN (
	SELECT knownfor.tconst FROM (
		SELECT regexp_split_to_table(knownfortitles, E',') AS tconst FROM name_basics 
	) as knownfor INNER JOIN (
		SELECT tconst FROM title_basics
	) AS movies ON knownfor.tconst = movies.tconst
)
```

## Denormalized Views
Having validated our data we are good to prepare denormalized view. 

#### People View
People view will allow us to access all the details pertaining to a given person. We will skip column `knownfortitles` here and see later how we can make that piece of information available for comsumption.

```sql
CREATE VIEW people AS
SELECT nconst AS personid,primaryname AS name,birthyear,deathyear,primaryprofession AS professions 
FROM name_basics
```
#### Movies View
Details pertaining to movies are split into tables `title_basics` and `title_ratings`. We already know that column `tconst` in table `title_ratings` has a foreign key constraint against column `tconst` in `title_basics`, so we can safely create a denormalized view by merging these two tables together.

```sql
CREATE VIEW movies AS
SELECT titles.tconst AS movieid,titles.primarytitle AS title,titles.isadult,titles.startyear AS releasedyear,
titles.runtimeminutes,titles.genres,ratings.averagerating,ratings.numvotes FROM (
	SELECT tconst,averagerating,numvotes FROM title_ratings
) as ratings FULL OUTER JOIN (
	SELECT tconst,primarytitle,isadult,startyear,runtimeminutes,genres FROM title_basics
) AS titles ON titles.tconst = ratings.tconst 
```

Note that we are skipping columns `titletype` and `originaltitle` in the final view. Also that not all movies have ratings and votes.

#### Consolidated Crew View
Relationships such as "director" and "writer" are present in both `title_principals` and `title_crew` and are overlapping. Similarly, relationships such as "actor", "composer", "cinematographer", etc are not communicated by professions of a person and neither are they part of `title_crew`. The crew information seems to be scattered across aforementioned tables. We can create a view that presents consolidated information.

```sql
CREATE VIEW consolidated_crew AS
SELECT tconst AS movieid,nconst AS personid,category AS role,job,characters  FROM (
	SELECT tconst,nconst,category,null AS job, null AS characters FROM crew
	UNION
	SELECT tconst,nconst,category,job,characters FROM title_principals 
) AS nested
```

Here we are using the `crew` view we created in previous sections.

#### Knownfor View
The "knownfortitle" relationship can be presented in a separate view. From the previous sections, we already have a view called `knownfor` which we can use to create another view that presents movie titles that are not present in table `title_principals`. The idea here is to derive the movies a person is known from as a consolidated results of these two tables. For example, if "Tom Cruise" is known for movie `tt0159148` that is not present in `title_principals` and has also acted in movie `tt2359145` then the movies that he is known for will be a list of both these movies.

```sql
CREATE VIEW alsoknownfor AS
SELECT knownfor.tconst AS movieid,knownfor.nconst AS personid,'alsoknownfor' AS knownfor FROM (
	SELECT tconst,nconst FROM knownfor
) as knownfor LEFT JOIN (
	SELECT tconst,nconst FROM title_principals
) AS movies ON knownfor.tconst = movies.tconst WHERE movies.tconst ISNULL
```

With this we will have all required denormalized view to consume data from to build our graphs efficiently.