# Storage Service

## Heroku link: https://intense-mesa-6521.herokuapp.com/sdelab

### Available services:

Examples in the end of the document

**Service: GET person**

Description:  gives back a person 

Produces: JSON person object

Path: person/personId


**Service: PUT person**

Description:  updates a person

Produces: JSON person object

Patch: person/personId

**Service: GET list of persons**

Description:  gives back the list of persons

Produces: JSON person list array

Path: /person

**Service: GET measure types**

Description:  gives back the list of measure types

Produces: JSON array of measure types

Path: /measureTypes

**Service: GET history by measure type**

Description:  gives back the list of hisotry objects to that measure type

Produces: JSON array of histories

Path: person/{personID}/{measureType}

**Service: GET one history by measure type**

Description:  gives back the a hisotry objects to that measure type

Produces: JSON object of history

Path: person/{personID}/{measureType}/{mid}

**Service: POST add a new life status**

Description:  saves a new life status for a person in that measure type

Produces: JSON object of updated person

Path: person/{personID}/{measureType}

**Service: GET list of goals**

Description:  gives back list of available goals

Produces: JSON array of goals

Path: /goals

**Service: GET achived goals by a person**

Description:  gives back list of achived goals

Produces: JSON array of achived goals

Path: /goals/person/{personId}

**Service: POST new achived goasl**

Description:  saves a new achivement for a person

Produces: JSON object of the updated person

Path: /goals/person/{personId}


**Service: GET a pic url**

Description:  gives back a picture url

Produces: palin text

Path: /goals/pic

Person with life status and achived goals example JSON object

> 
{
  "idPerson": 1,
  "firstname": "Chuck",
  "lastname": "Norris",
  "birthdate": "1945-01-01 00:00:00",
  "email": "chuck.norris@gmail.com",
  "username": "chuck.norris",
  "healthProfile": {
    "lifeStatus": [
      {
        "measureType": {
          "idMeasureDef": 7,
          "name": "sleepingHours"
        },
        "timestamp": "2016-01-19 14:49:57",
        "value": "5"
      },
      {
        "measureType": {
          "idMeasureDef": 3,
          "name": "steps"
        },
        "timestamp": "2016-01-19 15:41:24",
        "value": "5000"
      }
    ]
  },
  "achivedGoals": [
    {
      "idAchivement": 103,
      "achivedGoal": {
        "goalValue": 8,
        "idGoal": 1,
        "measureDef": {
          "idMeasureDef": 7,
          "name": "sleepingHours"
        }
      },
      "achivementDate": "2016-01-17"
    },
    {
      "idAchivement": 153,
      "achivedGoal": {
        "goalValue": 5000,
        "idGoal": 2,
        "measureDef": {
          "idMeasureDef": 3,
          "name": "steps"
        }
      },
      "achivementDate": "2016-01-01"
    }
  
  ]
}


List of history by a measury type 
> 
[
  {
    "mid": 1155,
    "value": "3",
    "created": "2016-01-17"
  },
  {
    "mid": 1156,
    "value": "3",
    "created": "2016-01-17"
  },
  {
    "mid": 1204,
    "value": "500",
    "created": "2016-01-17"
  },
  {
    "mid": 1404,
    "value": "500",
    "created": "2016-01-19 14:15:14"
  },[
  {
    "mid": 1155,
    "value": "3",
    "created": "2016-01-17"
  },
  {
    "mid": 1156,
    "value": "3",
    "created": "2016-01-17"
  },
  {
    "mid": 1204,
    "value": "500",
    "created": "2016-01-17"
  },
  {
    "mid": 1404,
    "value": "500",
    "created": "2016-01-19 14:15:14"
  }
]
