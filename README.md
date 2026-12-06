#### **Netflix Shows & Movies**

### **Aim**:

To analyze Netflix dataset and compare movies vs TV shows, top producing countries, and release year trends.

### **Procedure / Algorithm**

  ## 1)Load dataset (netflix_titles.csv).
  ## 2)Count movies vs TV shows.
  ## 3)Group by country → top contributors.
  ## 4)Create pivot table (release year vs type).
  ## 5)Visualize with bar & line charts.
### Name: Poornima J
### Reg No: 212225040303
### **Program**:

```

# Import Libraries and Load Dataset


import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

url = "https://raw.githubusercontent.com/allenkong221/netflix-titles-dataset/main/netflix_titles.csv"
df = pd.read_csv(url)


Part A – Basic and Intermediate Data Analysis

Q1. Load and Explore Dataset


print(df.head())
print(df.tail())
print(df.shape)
print(df.columns)
print(df.dtypes)
df.info()
print(df.describe(include='all'))


Q2. Analyze Missing Values


print(df.isnull().sum())
print(df.isnull().mean() * 100)

df['director'] = df['director'].fillna('Unknown')
df['country'] = df['country'].fillna('Unknown')
df['cast'] = df['cast'].fillna('Unknown')
df['rating'] = df['rating'].fillna(df['rating'].mode()[0])

df_dropped = pd.read_csv(url).dropna(subset=['director', 'country'])
print(df_dropped.shape)


Q3. Data Indexing and Selection


print(df[['title', 'country', 'release_year']])
print(df.iloc[100:121])
print(df.loc[100:120, ['title', 'country']])
print(df.iloc[100:121, [2, 5, 7]])


### Q4. Create New Columns


df['Movie Age'] = pd.Timestamp.today().year - df['release_year']
df['Is Recent Content'] = df['release_year'] >= 2020

print(df[['title', 'Movie Age', 'Is Recent Content']])
print("Average Age:", df['Movie Age'].mean())
print("Oldest:", df.loc[df['release_year'].idxmin()])
print("Newest:", df.loc[df['release_year'].idxmax()])


Q5. Sorting and Ranking


print(df.sort_values('release_year'))
print(df.sort_values('release_year', ascending=False))
print(df.nlargest(10, 'release_year')[['title', 'release_year']])
print(df.nsmallest(10, 'release_year')[['title', 'release_year']])


Q6. Duplicate Records


print("Duplicates:", df.duplicated().sum())
df_unique = df.drop_duplicates()
print(df_unique.shape)


Q7. Combine DataFrames


movies = df[df['type'] == 'Movie']
tv_shows = df[df['type'] == 'TV Show']

combined = pd.concat([movies, tv_shows])

title_director = df[['title', 'director']]
title_country = df[['title', 'country']]

merged = pd.merge(title_director, title_country, on='title')

print(combined.shape)
print(merged.head())


Q8. Statistical Analysis


print(df['release_year'].agg(['min', 'max', 'mean', 'median', 'std']))
print(df['release_year'].value_counts().sort_index())


Part B – Advanced Data Analysis

Q9. Cast Analysis using GroupBy


cast_df = df[df['cast'] != 'Unknown'][['show_id', 'cast']].copy()
cast_df['cast'] = cast_df['cast'].str.split(',')
cast_df = cast_df.explode('cast')
cast_df['cast'] = cast_df['cast'].str.strip()

print(cast_df.groupby('cast')['show_id'].count()
      .sort_values(ascending=False).head(10))

Q10. Duration Analysis and Pivot Table


movies = df[df['type'] == 'Movie'].copy()
tv = df[df['type'] == 'TV Show'].copy()

movies['runtime'] = pd.to_numeric(movies['duration'].str.extract(r'(\d+)')[0])
tv['seasons'] = pd.to_numeric(tv['duration'].str.extract(r'(\d+)')[0])

print(movies['runtime'].describe())
print(tv.groupby('seasons')['show_id'].count())

Q1 = movies['runtime'].quantile(0.25)
Q3 = movies['runtime'].quantile(0.75)
IQR = Q3 - Q1

outliers = movies[
    (movies['runtime'] < Q1 - 1.5 * IQR) |
    (movies['runtime'] > Q3 + 1.5 * IQR)
]
print("IQR:", IQR)
print(outliers[['title', 'runtime']])

duration_df = pd.concat([
    movies.assign(duration_value=movies['runtime'], unit='Minutes'),
    tv.assign(duration_value=tv['seasons'], unit='Seasons')
])

print(pd.pivot_table(duration_df, index='type', columns='unit',
                     values='duration_value',
                     aggfunc=['mean', 'median', 'min', 'max']))


 Q11. Country and Genre Analysis


country_df = df[df['country'] != 'Unknown'][['show_id', 'country', 'type']].copy()
country_df['country'] = country_df['country'].str.split(',')
country_df = country_df.explode('country')
country_df['country'] = country_df['country'].str.strip()

print(country_df.groupby('country')['show_id'].count()
      .sort_values(ascending=False).head(10))

genre_df = df[['show_id', 'listed_in', 'type']].copy()
genre_df['listed_in'] = genre_df['listed_in'].str.split(',')
genre_df = genre_df.explode('listed_in')
genre_df['listed_in'] = genre_df['listed_in'].str.strip()

print(genre_df.groupby('listed_in')['show_id'].count()
      .sort_values(ascending=False).head(10))

print(pd.pivot_table(genre_df, index='listed_in', columns='type',
                     values='show_id', aggfunc='count', fill_value=0))

Q12. Relationship Analysis using MultiIndex and Pivot Table


country_type = country_df.set_index(['country', 'type'])
print(country_type.head())

rating_analysis = df.groupby(['rating', 'type'])['show_id'].count()
print(rating_analysis)

rating_pivot = pd.pivot_table(df, index='rating', columns='type',
                              values='show_id', aggfunc='count', fill_value=0)
print(rating_pivot)

country_rating = pd.pivot_table(
    country_df.merge(df[['show_id', 'rating']], on='show_id'),
    index='country', columns=['type', 'rating'],
    values='show_id', aggfunc='count', fill_value=0
)
print(country_rating)

year_pivot = pd.pivot_table(df, index='release_year', columns='type',
                            values='show_id', aggfunc='count', fill_value=0)
print(year_pivot)

print(rating_analysis.unstack(fill_value=0))
```




**Ouptut**
**Result**
Helps Netflix in content planning & investments.
