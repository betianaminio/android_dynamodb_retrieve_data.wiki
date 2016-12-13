# Amazon DynamoDB: retrieving data

This basic example project shows how to retrieve data from DynamoDB

## What is DynamoDB?
DynamoDB is a NoSQL database provided by Amazon. It is composed of json documents that represents tables. It doesn't have a fixed scheme. Each item of a table can have many different number of attributes. Like other Amazon services, you can manage DynamoDB in a easy way from the console. More info can be found [here](http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html).

## How this project work?
Two tables have been created from Amazon console. One of them called Discography contains some information about an album. And the other table named Songs_per_album has a list of the songs that are contained in an album.