Welcome to the SQL refresher!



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

### Getting the number of rows in a table

`SELECT COUNT (*)
FROM movies`

### Getting the number of non-missing entries from a column

`SELECT COUNT (release_year)
FROM movies`


### Getting the number of distinct non-missing entries from a column

`SELECT COUNT (DISTINCT release_year)
FROM movies`
