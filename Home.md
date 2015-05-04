MongoDB and CakePHP
===================
Originally By Peter Le
Updated By Sarina Padilla
Converted to Markdown by Jonathan Kim

## Introduction

This tutorial will get you started with MongoDB, an alternative to mySQL. We'll be going over the following:
* What is MongoDB?
* How do I use MongoDB with CakePHP?

## Basics of MongoDB[edit]

MongoDB is an open source document-oriented database system in the NoSQL category of database systems. This means consistency is lower in order to have better horizontal scaling and availability. This makes NoSQL database systems great for key-value storage. MongoDB and other NoSQL systems are often used for "big data" systems where relationships aren't as important. Keep this in mind when designing a CakePHP application -- MongoDB might not be needed. It stores things in a JSON-like fashion, making it relatively readable.

Instead of something like this in mySQL...
| Name   | Age |   |   |   |
|--------|-----|---|---|---|
| Paul   | 25  |   |   |   |
| Harris | 21  |   |   |   |
|        |     |   |   |   |
|        |     |   |   |   |
|        |     |   |   |   |
|        |     |   |   |   |
|        |     |   |   |   |
|        |     |   |   |   |
|        |     |   |   |   |

We can have something like this:
```
{
    "_id": ObjectId("4efa8d2b7d284dad101e4bc9"),
    "Name": "Paul",
    "Age": "25"
},
{
    "Name": "Harris",
    "Age": "21"
}
```