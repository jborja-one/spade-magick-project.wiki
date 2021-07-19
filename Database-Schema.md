# Database Schema

## users

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
firstName     | varchar       | not null
lastName      | varchar       | not null
userName      | varchar       | not null, unique
email         | varchar       | not null, unique
password      | varchar       | not null

* UNIQUE index on [`user_name`, `email`]

## illusion

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
image         | varchar       | not null
title         | varchar       | not null
description   | text          | not null
steps         | text          | not null 
userId        | int           | not null
reviewId      | int           | not null
categoryId    | ind           | not null

* `userId` references `users` Table
* `reviewId` references `review` Table
* `categoryId` references `category` Table

## category 

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
closeUp       | varchar       | not null
stage         | int           | not null
mentalism     | int           | not null
street        | int           | not null
comedy        | int           | not null
pickPocket    | int           | not null
bizzare       | int           | not null
other         | int           | not null

## review

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | text          | not null
userId        | int           | not null
illusionId    | int           | not null 

* `userId` references `users` Table
* `illusionId` references `illusion` Table
