# Amazon DynamoDB: retrieving data

This basic example project shows how to retrieve data from DynamoDB

## What is DynamoDB?
DynamoDB is a NoSQL database provided by Amazon. It is composed of json documents that represents tables. It doesn't have a fixed scheme. Each item of a table can have many different number of attributes. Like other Amazon services, you can manage DynamoDB in a easy way from the console. More info can be found [here](http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html).

## How this project work?
Two tables have been created from Amazon console. One of them called Discography contains some information about an album. And the other table named Songs_per_album has a list of the songs that are contained in an album.

This is the table's schema for Discography:
* Primary partition key: name (String)
* Primary sort key: -

And this for Songs_per_album:
* Primary partition key: album (String)
* Primary sort key: track (Number)

Each item in **Discography** table represents an **Album** object in the Android application. That object contains information about the album's company, the cover photo and the year of release, besides of the name, that is the primary key. On the other hand, each item in **Songs_per_album** table represents a **Song** object in the app. In this case, the attributes will be the song's name and the track number. But, what about the album field which is the primary key?, you will understand later on.

The objective of this application is to list all the albums that were loaded into Discography table, showing their information (photo, name, company and year). When the user wants to consult about a specific album, the application will show the list of songs of that album. And here is where the Songs_per_album's primary key acts. 

A song has an album, only one. An album has many songs. So, can be an album a primary key?. The answer is NO! :), a table never can have two or more items with same values, at least one attribute value should be different. So, what is the
solution?. It's necessary a composite key. That is why there is a **Primary sort key** in the Songs_per_album table.

So, for the Discography table, the application list all their items, and for the Songs_per_album table, the application list their items filtered by the album's name.