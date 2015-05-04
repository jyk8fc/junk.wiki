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

| Tutorial title | Original author(s) | Location | Category | Reservation Status |
|----------------|--------------------|----------|----------|--------------------|
| [ActiveAdmin][3] |  Lenny Li |  [Mediawiki: Rails][2] |  Rails |Being converted by kjs2wp   |
| [Adding custom fields to a Rails model and interfacing with ActiveAdmin][4] |  Kiet Tran |  [Mediawiki: spring 2014][5] |  Rails | Being converted by kjs2wp  |
| [Collection and Member Actions with Active Admin][12] |  Lenny Li |  [Mediawiki: spring 2014][5] |  Rails |   |
| [Deploying a Rails application on Bluehost][14] |  Jonathon Blonchek |  [Mediawiki: spring 2014][5] |  Rails | being updated and converted by roe2pj  | being converted by pp5nv
| [Form Validation][18] |  David Tominaga |  [Mediawiki: Rails][2] |  Rails | being converted by xvp2he |
| [RESTful Rails APIs with Token-Based Authentication and AJAX][27] |  Sam Chrisinger |  [Mediawiki: Rails][2] |  Rails |   |
| [Sending emails asynchronously using delayed_jobs gem][28] |  Ji Min Jin |  [Mediawiki: Rails][2] |  Rails |   |
| [Shopping-cart style batch processing with Rails][30] |  James Ashe |  [Mediawiki: spring 2014][5] |  Rails | being converted by xvp2he  |
| [Updating multiple objects in single page][35] |  Ji Min Jin |  [Mediawiki: spring 2014][5] |  Rails |  |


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