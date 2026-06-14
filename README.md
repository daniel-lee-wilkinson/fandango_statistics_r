# Did Fandango Inflate Movie Ratings?

A statistical investigation into whether Fandango's movie rating system was biased, and whether it changed following a 2015 exposé by investigative journalist Walt Hickey.

## Background

In 2015, Walt Hickey found that Fandango systematically rounded ratings up, inflating scores displayed on its website relative to the underlying review data. This analysis examines whether Fandango's rating behaviour changed between 2015 and 2016 in response to that scrutiny.

## Datasets

Two datasets are used, representing Fandango ratings before and after Hickey's investigation.

**`fandango_score_comparison.csv`** — ratings collected around 2015

| Column | Description |
|---|---|
| `FILM` | Movie title and release year |
| `Fandango_Stars` | Star rating displayed on Fandango (0–5) |
| `Fandango_Ratingvalue` | Underlying numeric rating before rounding |
| `Fandango_votes` | Number of votes on Fandango |
| `Fandango_Difference` | Difference between displayed and underlying rating |

**`movie_ratings_16_17.csv`** — ratings for movies released in 2016–17

| Column | Description |
|---|---|
| `movie` | Movie title |
| `year` | Release year |
| `fandango` | Fandango rating |

### Sampling Limitations

Neither dataset is a random sample of all Fandango-rated movies:

- `score_comp` requires ≥ 30 Fandango reviews and ticket sales in 2015
- `ratings` requires a 2016+ release date and an unspecified minimum number of reviews
- Both are subject to temporal effects and cannot be generalised to other years

## Dependencies

```r
library(tidyverse)
library(DescTools)
library(reticulate)
```

## Approach

- Fandango ratings were isolated for popular movies released in 2015 (n = 129) and 2014 (n = 17) from `score_comp`
- Distribution shapes were compared using kernel density plots
- Relative frequencies of star ratings were calculated per year
- Summary statistics (mean, median, mode) were compared across years

## Key Findings

- The 2015 rating distribution is left-skewed, with most movies receiving high scores — consistent with Hickey's finding of inflated ratings
- The 2014 distribution shows a similar pattern but with two peaks and slightly lower scores; however, with only 17 films, it is not representative
- Mean Fandango stars: 4.12 (2014) vs 4.09 (2015) — a negligible difference
- Median and mode are identical across both years (median = 4, mode = 4.5)
- The `score_comp` dataset contains no 2016 films, so a direct pre/post comparison requires the second dataset

## Limitations & Future Work

- The absence of 2016 data in `score_comp` limits the ability to directly compare pre- and post-investigation ratings within a single dataset
- IMDB ratings for the sampled titles have shifted since the data was collected, indicating ratings are not static
- A more rigorous comparison would require a matched sample of films rated on Fandango in both 2015 and 2016