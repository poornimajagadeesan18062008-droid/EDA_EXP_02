# **Netflix Shows & Movies**

## **Aim**:

To analyze Netflix dataset and compare movies vs TV shows, top producing countries, and release year trends.

## **Procedure / Algorithm**

  ### 1)Load dataset (netflix_titles.csv).
  ### 2)Count movies vs TV shows.
  ### 3)Group by country → top contributors.
  ### 4)Create pivot table (release year vs type).
  ### 5)Visualize with bar & line charts.
## Name: Poornima J
## Reg No: 212225040303
## **Program**:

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


df.sort_values('release_year')
df.sort_values('release_year', ascending=False)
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

## **Ouptut**:
1. <img width="473" height="389" alt="image" src="https://github.com/user-attachments/assets/6f0b53e0-a4da-4826-9a53-f6bd04db29dc" />

2.<img width="133" height="198" alt="image" src="https://github.com/user-attachments/assets/98da0662-61e4-4ca8-a9c7-e3931dfb775e" />

3.<img width="476" height="439" alt="image" src="https://github.com/user-attachments/assets/286465e5-f8e2-45b9-808d-780d14e691e4" />

4.<img width="358" height="373" alt="image" src="https://github.com/user-attachments/assets/ee5e5318-f843-488a-85b1-85b33aa496a5" />

5.<img width="374" height="200" alt="image" src="https://github.com/user-attachments/assets/49b39987-0cee-4ea2-9e29-2985761d37b7" />

6. <img width="179" height="56" alt="image" src="https://github.com/user-attachments/assets/dc36bcf9-3994-4d2b-b3dd-5a9e55dbf53a" />

7.<img width="301" height="207" alt="image" src="https://github.com/user-attachments/assets/3fb5ff70-a8fb-4ef7-a7cf-6bda44a799c3" />

8.<img width="331" height="166" alt="image" src="https://github.com/user-attachments/assets/aa858249-6dee-42a5-98e7-9a5fe19ac337" />

9.<img width="266" height="149" alt="image" src="https://github.com/user-attachments/assets/a240ebf8-d751-45de-91ff-4ab7a62dbf2a" />

10. <img width="261" height="271" alt="image" src="https://github.com/user-attachments/assets/5a9344cf-264f-4018-b145-ec097cd0888c" />

11. <img width="143" height="409" alt="image" src="https://github.com/user-attachments/assets/bdfda3f3-2e02-4ef2-acc8-4b6ba5feee58" />

12. <img width="404" height="425" alt="image" src="https://github.com/user-attachments/assets/d35e12e1-05f5-46d1-83e1-0976c8fa91a9" />




## **Result**
 Thus, the analyzation of Netflix dataset and compare movies vs TV shows, top producing countries, and release year trends is executed successfully.




1. <img width="473" height="389" alt="image" src="https://github.com/user-attachments/assets/6f0b53e0-a4da-4826-9a53-f6bd04db29dc" />

2.<img width="133" height="198" alt="image" src="https://github.com/user-attachments/assets/98da0662-61e4-4ca8-a9c7-e3931dfb775e" />

3.<img width="476" height="439" alt="image" src="https://github.com/user-attachments/assets/286465e5-f8e2-45b9-808d-780d14e691e4" />

4.<img width="358" height="373" alt="image" src="https://github.com/user-attachments/assets/ee5e5318-f843-488a-85b1-85b33aa496a5" />

5.<img width="374" height="200" alt="image" src="https://github.com/user-attachments/assets/49b39987-0cee-4ea2-9e29-2985761d37b7" />

6. <img width="179" height="56" alt="image" src="https://github.com/user-attachments/assets/dc36bcf9-3994-4d2b-b3dd-5a9e55dbf53a" />

7.<img width="301" height="207" alt="image" src="https://github.com/user-attachments/assets/3fb5ff70-a8fb-4ef7-a7cf-6bda44a799c3" />

8.<img width="331" height="166" alt="image" src="https://github.com/user-attachments/assets/aa858249-6dee-42a5-98e7-9a5fe19ac337" />

9.<img width="266" height="149" alt="image" src="https://github.com/user-attachments/assets/a240ebf8-d751-45de-91ff-4ab7a62dbf2a" />

10. <img width="261" height="271" alt="image" src="https://github.com/user-attachments/assets/5a9344cf-264f-4018-b145-ec097cd0888c" />

11. <img width="143" height="409" alt="image" src="https://github.com/user-attachments/assets/bdfda3f3-2e02-4ef2-acc8-4b6ba5feee58" />

12. <img width="404" height="425" alt="image" src="https://github.com/user-attachments/assets/d35e12e1-05f5-46d1-83e1-0976c8fa91a9" />




## **Result**
 Thus, the analyzation of Netflix dataset and compare movies vs TV shows, top producing countries, and release year trends is executed successfully.
