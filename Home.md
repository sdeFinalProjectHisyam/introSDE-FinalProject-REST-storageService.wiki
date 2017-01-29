# Introduction to Software Design and Engineering Final Project 
Welcome to the introSDE-FinalProject-REST-storageService wiki!

Student name: Muhamad Hisyam bin Saimin

Email: muhamad.binsaimin@studenti.unitn.it

Storage layer is responsible for handling all data related requests.<br/>

Mainly, this service include persistence and retrieval related tasks.<br/>

This layer sit on top of database and provide data to storage, business-logic, process-centric and lastly to the client layer. <br/>

This module an talks to Local Database Service (SQLite DB) and to external API adapter (Foresmatic API and Quoteondesign API). <br/>

The module use RESTful service. 

**Deployed heroku link :**
>> https://sdestoragehisyam.herokuapp.com

## Below are the service endpoint

###1. GET /introsde/storage/getPersonDetails

This request return the detail of the user along with his health profile information and uses JSON.

>> https://sdestoragehisyam.herokuapp.com/introsde/storage/getPersonDetails


**Example Response**	
```
{
  "idPerson": 1,
  "name": "Matteo",
  "lastname": "Uzomaspallinomarques",
  "birthdate": "1986/05/21",
  "lifeStatus": [
    {
      "measure": "weight",
      "value": "65"
    },
    {
      "measure": "height",
      "value": "1.74"
    },
    {
      "measure": "steps",
      "value": "3333"
    },
    {
      "measure": "water",
      "value": "1"
    },
    {
      "measure": "sleep",
      "value": "5"
    }
  ]
}
```


###2. GET /introsde/storage/getGoals

This request return the list of the goals and their value and uses JSON.

>> https://sdestoragehisyam.herokuapp.com/introsde/storage/getGoals

**Example Response**	
```
 {
    "type": "steps",
    "value": 3000,
    "idGoal": 1
  },
  {
    "type": "water",
    "value": 3,
    "idGoal": 2
  },
  {
    "type": "sleep",
    "value": 8,
    "idGoal": 3
  }
```

###3. PUT /introsde/storage/updateHP/1

This request updates the health profile value for the user with the personid=1 and uses JSON.

>> https://sdestoragehisyam.herokuapp.com/introsde/storage/updateHP/1

**Body Request Example**	
```
 { "measureName": "sleep", "value": "6" }
```

###4. PUT /introsde/storage/updateGoal

This request updates the value of the goal (sleep, step, water) and uses JSON.

>> https://sdestoragehisyam.herokuapp.com/introsde/storage/updateGoal

**Body Request Example**	
```
 { "type": "sleep", "value": 10, "idGoal": 3 }
```

###5. GET /introsde/storage/getQuoteMotivation

Fetch random quote from Quoteondesign API and uses JSON.

>> https://sdestoragehisyam.herokuapp.com/introsde/storage/getQuoteMotivation


**Example Response**	
```
{
  "quote": "Often design departments are viewed as little decoration groups... They'll make everything look pretty. Well, I can tell you, that doesn't work.  ",
  "author": "Peter Phillips",
  "id": 407,
  "permalink": "http://quotesondesign.com/?p=407"
}
```


###6. GET /introsde/storage/getQuoteMotivation2

Fetch random quote from Foresmatic API and uses JSON.

>> https://sdestoragehisyam.herokuapp.com/introsde/storage/getQuoteMotivation2

**Example Response**	
```
{
  "quoteLink": "http://forismatic.com/en/6d7cd4081d/",
  "quoteText": "Nothing ever goes away until it has taught us what we need to know.",
  "senderName": "",
  "quoteAuthor": "Pema Chodron",
  "senderLink": ""
}
```
