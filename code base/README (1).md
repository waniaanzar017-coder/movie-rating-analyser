# Movie Rating Analyser

A Python project that reads movie data from a CSV file, cleans and
validates the records, calculates rating statistics, and displays
visualisations using Matplotlib.

## Features

-   Reads movie information from a CSV file using **Pandas**.
-   Checks that the required columns are present: `Movie`, `Genre`, and
    `Rating`.
-   Removes rows with missing required values.
-   Trims extra spaces from movie names and genres.
-   Converts ratings to numeric values and keeps only ratings from **0
    to 10**.
-   Displays:
    -   Number of valid movie records
    -   Average movie rating
    -   Highest-rated movie
    -   Lowest-rated movie
    -   Average rating for each genre
    -   Best-rated genre
-   Generates two charts:
    -   Bar chart showing average rating by genre
    -   Histogram showing the distribution of movie ratings

## Requirements

-   Python 3
-   Pandas
-   Matplotlib

Install the required libraries:

``` bash
pip install pandas matplotlib
```

## Project Structure

``` text
Movie-Rating-Analyser/
│
├── movieratinganalyser.py
├── movies.csv
└── README.md
```

`movies.csv` is an example input filename. You can use another CSV file
by providing its path when running the program.

## CSV File Format

The CSV file must contain these column names:

-   `Movie`
-   `Genre`
-   `Rating`

Example:

``` csv
Movie,Genre,Rating
Inception,Sci-Fi,8.8
The Dark Knight,Action,9.0
Interstellar,Sci-Fi,8.6
3 Idiots,Comedy,8.4
Dangal,Drama,8.3
```

Ratings should be between **0 and 10** to be included in the analysis.
Rows with missing movie, genre, or rating values, invalid ratings, or
ratings outside this range are excluded.

## How to Run

1.  Save your movie data in a CSV file, for example `movies.csv`.

2.  Open a terminal in the project folder.

3.  Run:

    ``` bash
    python movieratinganalyser.py
    ```

    If no filename is supplied, the program looks for `movies.csv` in
    the current working directory.

4.  To analyse a different CSV file, provide its path:

    ``` bash
    python movieratinganalyser.py path/to/your_movies.csv
    ```

## Example Output

The exact values depend on the data in your CSV file.

``` text
Valid rows: 5
Average rating: 8.62
Top-rated: The Dark Knight (9.0)
Lowest: Dangal (8.3)

Genre-wise Average Ratings:
Action: 9.00
Comedy: 8.40
Drama: 8.30
Sci-Fi: 8.70
Best genre: Action
```

After printing the statistics, the program opens a window containing the
two charts.

## Technologies Used

-   **Python** -- program logic and command-line input
-   **Pandas** -- CSV reading, data cleaning, filtering, and grouping
-   **Matplotlib** -- data visualisation
-   **sys** -- reading the optional CSV filename from command-line
    arguments

## Error Handling

The program reports an error if a required column is missing, if no
valid movie rows remain after cleaning, or if an exception occurs while
processing the file.

## Author

Add your name and project details here.
