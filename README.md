#  Fruit Research and Development Institute (FRDI) in Kananwila, Horana

Date: 30 Dec 2026


# Introduction to Tidyverse

[Slides](https://hellor.netlify.app/slides/l72021#1)

[Introduction to tidyverse](https://thiyangt.github.io/rbook/chap7.html)

## Example R code

Selecting Variables

**Example 1**

base R

```r
iris_selected <- iris[, c("Sepal.Length",
                          "Sepal.Width",
                          "Species")]
```

tidyverse

```r
iris_selected <- iris |>
  select(Sepal.Length, Sepal.Width, Species)
  
```

**Example 2**

Filter observations

```r
iris_setosa <- iris[iris$Species == "setosa", ]

```

```r
iris_setosa <- iris |>
  filter(Species == "setosa")
```

**Example 3**

Crating new variables

```r
iris$Sepal.Area <- iris$Sepal.Length *
                   iris$Sepal.Width
```

```r
iris_new <- iris |>
  mutate(Sepal.Area = Sepal.Length * Sepal.Width)
```

**Example 4**

Grouping and summarising

base R

```r
aggregate(Sepal.Length ~ Species,
          data = iris,
          FUN = mean)
```

tidyverse

```r
iris |>
  group_by(Species) |>
  summarise(
    Mean_Sepal_Length = mean(Sepal.Length),
    SD_Sepal_Length = sd(Sepal.Length),
    .groups = "drop"
  )
```

**Example 5**

Combining multiple operations

base R

```r
iris_filtered <- iris[iris$Petal.Length > 1, ]

iris_summary <- aggregate(
  Petal.Length ~ Species,
  data = iris_filtered,
  FUN = mean
)

iris_summary <- iris_summary[
  order(iris_summary$Petal.Length,
        decreasing = TRUE), ]

iris_summary
```

tidyverse

```r
iris |>
  filter(Petal.Length > 1) |>
  group_by(Species) |>
  summarise(
    Mean_Petal_Length = mean(Petal.Length),
    .groups = "drop"
  ) |>
  arrange(desc(Mean_Petal_Length))
```

We can see tidyverse format is

- More readable and expressive.

- The pipe operator |> communicates the sequence of operations.

- Each step is readable independently.

- The code follows the natural flow of data processing.

- Easier to debug, maintain and extend.


## Why use Tidyverse?

- Consistent syntax: Provides a unified approach to data manipulation and visualisation.

- Readable code: Uses intuitive, descriptive function names that make code easier to understand.

- Pipelining: Allows multiple operations to be connected using the pipe (|>).

- Efficient data manipulation: Simplifies filtering, selecting, transforming, grouping and summarising data.

- Grammar-based approach: Provides a consistent conceptual framework for working with data.

- Seamless integration: Packages such as dplyr, tidyr, ggplot2 and readr work together.

- Reproducible workflows: Encourages structured and transparent data analysis.

- Improved maintainability: Makes analytical code easier to read, modify and share.

- Community support: Has extensive documentation, learning resources and an active user community.

- Modern data science ecosystem: Integrates well with contemporary R data science workflows.

- Reduced cognitive load: Consistent conventions mean less need to remember different function interfaces.

- Scalability of workflows: Makes complex data transformation pipelines easier to organise.

Important: Tidyverse does not replace Base R. It extends the R programming experience by providing a consistent and expressive approach to data science.





## Introduction to Data Wrangling

[Data Wrangling](https://thiyangt.github.io/rbook/chap8.html)

[Slides](https://github.com/thiyangt/FruitResearchInstitute/blob/main/Data%20Wrangling%20with%20R.pdf)

[Extra reading: Slides](https://hellor.netlify.app/slides/l112021#2)

## Data Visualisation with ggplot2

[Grammar of Graphics](https://thiyangt.github.io/rbook/chap9.html)

[Slides](https://thiyangt.github.io/DataVIz2025/week2/#/title-slide)
