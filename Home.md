Welcome to the AI Song Recommender wiki!

# Project Overview
In this project we aimed to build a model classified the mood of a song based on a variety of audio features. With this classification we can take an input mood from a user and build a tailored playlist that can be listened to directly through a user's Spotify account. 

Given the lack of a pre-existing dataset that classified music by mood, o go about building this model we utilized a Spotify API, [Spotipy](https://spotipy.readthedocs.io/en/2.18.0/), to build a dataset of our own. By the end of our data collection we had a set of 1,782 songs pulled from mood-based Spotify generated playlists. Each song had associated data including its danceability, tempo, valence, energy, and more, which our model utilized to train.

Mood classification with music is an interesting challenge since a song can elicit a different mood for different people. For our classification purposes we used psychologist Robert Thayer's traditional mood model which is broken down into happy, sad, excited, and calm. After attempting a few different models, we've developed a model that is able to classify songs into there 4 moods with 76% accuracy. To read more about out development process, check out our Medium article.

