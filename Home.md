# Welcome to the SQL refresher!



### Selecting all the entries from a single column

`SELECT release_year 
FROM movies`

### Selecting distinct entries from a single column

`SELECT DISTINCT release_year 
FROM movies`


### Selecting data from multiple columns

`SELECT release_year, name, genre
FROM movies`

### Selecting data from all columns

`SELECT *
FROM movies`

### Getting the total number of entries (includes entries with null values )

`SELECT COUNT (*)
FROM movies`

### Getting the number of non-null entries from a column (query works for only single columns)

`SELECT COUNT (release_year)
FROM movies`


### Getting the number of distinct non-null entries from a column

`SELECT COUNT (DISTINCT release_year)
FROM movies`
