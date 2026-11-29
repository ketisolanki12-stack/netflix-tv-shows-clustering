# Netflix TV Shows Clustering

## Project Overview

This project applies unsupervised machine learning techniques to group Netflix TV shows based on their numerical characteristics. The objective is to identify patterns among TV shows and compare the results of K-Means and Hierarchical Clustering.

The analysis uses Python, data preprocessing, feature scaling, clustering algorithms, and data visualization.

## Objectives

- Explore and prepare the Netflix TV shows dataset.
- Extract meaningful numerical features for clustering.
- Apply feature scaling using StandardScaler.
- Determine a suitable number of clusters using the Elbow Method.
- Perform K-Means clustering.
- Perform Hierarchical Clustering using Ward's linkage.
- Compare the clustering results and interpret the groups.
- Evaluate the impact of removing the `n_countries` feature.

## Dataset

The project uses the `netflix_titles.csv` dataset.

The original dataset contains Netflix movies and TV shows. For this analysis, only records with `type = TV Show` are selected.

- TV shows identified: 2,410
- TV shows retained after removing records with missing maturity ratings: 2,408

## Features Used

Five numerical features were created or selected for clustering:

| Feature | Description |
|---|---|
| `seasons` | Number of seasons in a TV show |
| `release_year` | Year the TV show was released |
| `maturity` | Numerical maturity-rating level |
| `n_genres` | Number of genres associated with the show |
| `n_countries` | Number of countries associated with the show |

The `Kids' TV` genre tag was used only to help interpret the clusters after clustering. Genre tags were not directly used as clustering features.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy

## Methodology

### 1. Data Preparation
- Filtered the dataset to include only TV shows.
- Extracted the number of seasons from the duration column.
- Converted maturity ratings into numerical levels.
- Created genre and country count features.
- Handled missing maturity ratings.

### 2. Feature Scaling
Applied `StandardScaler` to standardize the five numerical features before clustering.

### 3. K-Means Clustering
- Used the Elbow Method to examine different cluster counts.
- Evaluated values of k from 1 to 8.
- Selected k = 4 for the analysis.
- Applied K-Means with `n_init=10` and `random_state=42`.
- Examined cluster sizes and average feature values.

### 4. Hierarchical Clustering
- Selected a random sample of 40 TV shows for dendrogram visualization.
- Used Ward's linkage method.
- Applied Agglomerative Clustering to the full dataset with four clusters.
- Compared the results with K-Means using a cross-tabulation.

### 5. Feature Impact Analysis
Repeated K-Means clustering using four features, excluding `n_countries`, to examine how this feature affects the grouping results.

## Key Results

### K-Means Cluster Sizes

With all five features and k = 4:

| Group | Number of TV Shows |
|---|---:|
| Group 0 | 1,586 |
| Group 1 | 596 |
| Group 2 | 160 |
| Group 3 | 66 |

### Cluster Interpretation

- **Group 0:** Recent shows with relatively mature audience ratings.
- **Group 1:** Children's and family-oriented shows, with 58.9% carrying the Kids' TV tag.
- **Group 2:** Longer-running TV shows, with an average of 6.3 seasons.
- **Group 3:** Shows associated with a higher average number of countries, approximately 3.5.

### Hierarchical Clustering

The hierarchical clustering method produced the following group sizes:

`[1167, 1009, 167, 65]`

The cross-tabulation showed strong agreement for Group 3, where 65 out of 66 shows in K-Means Group 3 were also assigned to Hierarchical Group 3.

However, some other groups showed disagreement between the two methods.

### Impact of Removing `n_countries`

| Group | With `n_countries` | Without `n_countries` |
|---|---:|---:|
| Group 0 | 1,586 | 1,594 |
| Group 1 | 596 | 593 |
| Group 2 | 160 | 162 |
| Group 3 | 66 | 59 |

The cluster sizes changed after removing `n_countries`, indicating that this feature influences the clustering results.

## Conclusion

K-Means and Hierarchical Clustering helped identify different patterns among Netflix TV shows using numerical features.

K-Means provided four groups that could be interpreted using their average feature values and genre information. Hierarchical Clustering provided another grouping structure, allowing comparison between the two methods.

The clusters are useful for exploring patterns and organizing shows for further analysis. However, they should not be considered fixed or official categories. The analysis does not include viewer preferences, watch time, ratings from viewers, or popularity data.

## How to Run the Project

1. Download or clone this repository.
2. Open the `.ipynb` notebook using Google Colab or Jupyter Notebook.
3. Download the `netflix_titles.csv` dataset and make it available to the notebook.
4. Run all notebook cells from top to bottom.

## Project Structure
netflix-tv-shows-clustering/
│
├── Netflix_TV_Shows_Clustering.ipynb
├── README.md
└── netflix_titles.csv
