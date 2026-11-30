<div align="center">

# IMDB SQL Analysis

Cleaning and analyzing IMDB movie data in PostgreSQL with regex, views, joins, and window functions

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Course](https://img.shields.io/badge/UC%20Berkeley-Data%20101-003262)

</div>

## Overview

A SQL project on a sample of the IMDB database, built as Project 1 for UC Berkeley's Data 101 (Data Engineering), Fall 2022. The notebook connects to PostgreSQL through `ipython-sql`. It explores table metadata, cleans messy free-text fields (MPAA ratings, gross earnings, and budgets stored as strings in many currencies) into numeric views, and then analyzes them with joins, aggregations, and window functions.

## Highlights

- Explored the schema with psql meta-commands (`\d`) and `information_schema`
- Sampled about 5 random rows from a 2.4M-row table with `TABLESAMPLE BERNOULLI`
- Parsed the MPAA rating code out of the full rating text with a `SUBSTRING` regex, in the `movie_ratings` view
- Turned gross-earnings and budget strings into USD floats with `regexp_replace` and `CAST` (`movie_gross`, `movie_budget`), then joined them into a `movie_profit` view
- Computed each genre's average gross with `AVG(...) OVER (PARTITION BY genre)`
- Summarized the gross distribution with `percentile_cont`, and counted movies per actor with a `LEFT JOIN`

## Results

`movie_info_sample` has **2,433,431 rows**. One representative query extracts the latest US gross for each movie from strings like `'$21,438 (USA) (…)'` and ranks the top earners:

```sql
SELECT MAX(CAST(regexp_replace(SUBSTRING(mis.info, '\$(.+) \(USA\)'), ',', '', 'g') AS Float)) AS gross,
       MAX(mis.movie_id) AS movie_id, MAX(ms.title) AS title
FROM movie_sample AS ms, movie_info_sample AS mis
WHERE mis.movie_id = ms.id AND mis.info_type_id = 107          -- 107 = gross
  AND mis.info LIKE '%(USA)%' AND mis.info LIKE '%$%'
GROUP BY movie_id
ORDER BY gross DESC
LIMIT 10;
```

| gross (USD) | movie_id | title |
| ---: | ---: | --- |
| 760,507,625 | 1704289 | Avatar |
| 658,672,302 | 2438179 | Titanic |
| 623,357,910 | 2346436 | The Avengers |
| 534,858,444 | 2360583 | The Dark Knight |
| 460,935,665 | 2310522 | Star Wars |
| 448,139,099 | 2360588 | The Dark Knight Rises |
| 436,471,036 | 2285018 | Shrek 2 |
| … | … | … |

*Excerpt from the notebook output (top 7 of 10 rows).*

Other findings from the notebook:

- The largest USD budget in the sample is $300M (*Pirates of the Caribbean: At World's End*).
- US gross earnings are extremely right-skewed: they range from $30 to $760.5M, with a median of about $2.3M and a mean of about $19.6M.
- Many "profits" come out negative (for example, *102 Dalmatians*) because only US-dollar gross *in the USA* is counted against the full budget.

## Project Structure

```
.
├── notebooks/
│   └── imdb_sql_analysis.ipynb   # all queries with saved outputs
├── archive/                      # stray macOS .DS_Store from the original upload
└── README.md
```

## Getting Started

The notebook expects a local PostgreSQL server and the course-provided database dump `data/imdbdb.zip` (containing `imdbdb.sql`), which is **not included** in this repo. To run it:

1. Install PostgreSQL and start a server on `localhost:5432`.
2. Place the course data at `notebooks/data/imdbdb.zip`.
3. Install the Python dependencies and open the notebook from the `notebooks/` folder. The setup cells unzip the dump and create the `imdb` database.

```bash
pip install jupyter ipython-sql psycopg2-binary pandas numpy
cd notebooks && jupyter notebook imdb_sql_analysis.ipynb
```

The connection string in the notebook (`postgresql://jovyan@127.0.0.1:5432/...`) matches the course JupyterHub. Change the user name to match your local setup. The autograder cells (`otter`, `grader.check(...)`) need the course's test files and can be skipped.

## Tech Stack

PostgreSQL, SQL, Jupyter, `ipython-sql`, pandas

## Acknowledgments

Built for **UC Berkeley Data 101: Data Engineering** (Fall 2022) as an individual project. The project skeleton, questions, IMDB database sample, and autograder tests were provided by the course staff. I wrote the SQL queries and the written answers.
