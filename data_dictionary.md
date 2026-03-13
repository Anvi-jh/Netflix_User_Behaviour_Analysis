# Data Dictionary

## Users Table

| Column | Description |
|------|-------------|
user_id | Unique identifier for each user
email | User email
first_name | User first name
last_name | User last name
age | Age of user
gender | Gender category
country | Country of user
subscription_plan | Subscription plan type
subscription_start_date | Subscription start date
is_active | Whether user subscription is active
monthly_spend | Monthly subscription spending
primary_device | Primary viewing device
household_size | Number of people in household
created_at | Account creation timestamp


## Movies Table

| Column | Description |
|------|-------------|
movie_id | Unique identifier for movie
title | Movie title
content_type | Movie or TV show
genre_primary | Main genre
genre_secondary | Secondary genre
release_year | Year released
duration_minutes | Content duration
rating | Content rating
language | Language of movie
country_of_origin | Production country
imdb_rating | IMDB score
production_budget | Budget
box_office_revenue | Revenue
number_of_seasons | For TV shows
number_of_episodes | Number of episodes
is_netflix_original | Whether original content
added_to_platform | Date added to platform


## Watch History Table

| Column | Description |
|------|-------------|
session_id | Unique viewing session
user_id | User identifier
movie_id | Movie identifier
watch_date | Viewing date
device_type | Device used
watch_duration_minutes | Time watched
progress_percentage | Completion percentage
action | Watch action
quality | Streaming quality
location_country | Viewing country
is_download | Downloaded or streamed
user_rating | User rating
