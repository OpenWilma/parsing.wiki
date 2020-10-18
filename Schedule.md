*STILL INCOMPLETE*


# Table of contents
* Introduction
* Response
* Explaination
* Some tips

## Introduction
Schedule could be obtained in JSON format by requesting (GET) from: 
`https://<wilmabaseurl><role_id_if_necessary>/schedule/export/<your_user_type>/<your_user_id>/`

User type could be one of following ones (as far we have discovered:
* teachers [x] confirmed, working
* students [x] confirmed, working
* personnels [ ] not confirmed
* staffs [ ] not confirmed
* parents [ ] not confirmed


## Response
````
{
   "Schedule":[
      {
         "ReservationID":5702,
         "ScheduleID":514071737,
         "Day":1,
         "Start":"08:00",
         "End":"08:45",
         "Color":"#A6CAF0",
         "X1":0,
         "Y1":0,
         "X2":10000,
         "Y2":44,
         "Class":"9C",
         "AllowEdit":false,
         "AllowAddMoveRemove":false,
         "Groups":[
            {
               "ShortCaption":"MA",
               "Caption":"MA",
               "FullCaption":"Matematiikka",
               "Class":"9C",
               "Teachers":[
                  {
                     "Id":62,
                     "Caption":"JAA",
                     "LongCaption":"Jakokulma Jaakko",
                     "ScheduleVisible":true
                  }
               ],
               "Rooms":[
                  {
                     "Id":195,
                     "Caption":"001",
                     "LongCaption":"Cafeteria",
                     "ScheduleVisible":true
                  }
               ]
            }
         ]
      },
      {
         "ReservationID":5708,
         "ScheduleID":514071737,
         "Day":1,
         "Start":"10:00",
         "End":"10:45",
         "Color":"#A6CAF0",
         "X1":0,
         "Y1":119,
         "X2":10000,
         "Y2":164,
         "Class":"9C",
         "AllowEdit":false,
         "AllowAddMoveRemove":false,
         "Groups":[
            {
               "ShortCaption":"LT",
               "Caption":"LT",
               "FullCaption":"Liikunta",
               "Class":"9C"
            }
         ]
      },
      {
         "ReservationID":5701,
         "ScheduleID":514071737,
         "Day":2,
         "Start":"08:00",
         "End":"08:45",
         "Color":"#A6CAF0",
         "X1":10000,
         "Y1":0,
         "X2":20000,
         "Y2":44,
         "Class":"9C",
         "AllowEdit":false,
         "AllowAddMoveRemove":false,
         "Groups":[
            {
               "ShortCaption":"MA",
               "Caption":"MA",
               "FullCaption":"Matematiikka",
               "Class":"9C",
               "Teachers":[
                  {
                     "Id":62,
                     "Caption":"JAA",
                     "LongCaption":"Jakokulma Jaakko",
                     "ScheduleVisible":true
                  }
               ],
               "Rooms":[
                  {
                     "Id":195,
                     "Caption":"001",
                     "LongCaption":"Cafeteria",
                     "ScheduleVisible":true
                  }
               ]
            }
         ]
      },
      {
         "ReservationID":5427,
         "ScheduleID":514071737,
         "Day":3,
         "Start":"08:00",
         "End":"08:45",
         "Color":"#A6CAF0",
         "X1":20000,
         "Y1":0,
         "X2":30000,
         "Y2":44,
         "Class":"9C",
         "AllowEdit":false,
         "AllowAddMoveRemove":false,
         "Groups":[
            {
               "Id":20602,
               "CourseId":122,
               "ShortCaption":"BI",
               "Caption":"BI",
               "FullCaption":"Biologia",
               "Class":"9C",
               "Teachers":[
                  {
                     "Id":47,
                     "Caption":"ANT",
                     "LongCaption":"Ambrosius Anton",
                     "ScheduleVisible":true
                  }
               ]
            }
         ]
      },
      {
         "ReservationID":4853,
         "ScheduleID":514071737,
         "Day":3,
         "Start":"09:00",
         "End":"09:45",
         "Color":"#A6CAF0",
         "X1":20000,
         "Y1":59,
         "X2":30000,
         "Y2":104,
         "Class":"9C",
         "AllowEdit":false,
         "AllowAddMoveRemove":false,
         "Groups":[
            {
               "Id":20605,
               "CourseId":130,
               "ShortCaption":"GE",
               "Caption":"GE",
               "FullCaption":"Maantiede",
               "Class":"9C"
            }
         ]
      },
      {
         "ReservationID":5703,
         "ScheduleID":514071737,
         "Day":4,
         "Start":"08:00",
         "End":"08:45",
         "Color":"#A6CAF0",
         "X1":30000,
         "Y1":0,
         "X2":40000,
         "Y2":44,
         "Class":"9C",
         "AllowEdit":false,
         "AllowAddMoveRemove":false,
         "Groups":[
            {
               "ShortCaption":"MA",
               "Caption":"MA",
               "FullCaption":"Matematiikka",
               "Class":"9C",
               "Teachers":[
                  {
                     "Id":62,
                     "Caption":"JAA",
                     "LongCaption":"Jakokulma Jaakko",
                     "ScheduleVisible":true
                  }
               ],
               "Rooms":[
                  {
                     "Id":195,
                     "Caption":"001",
                     "LongCaption":"Cafeteria",
                     "ScheduleVisible":true
                  }
               ]
            }
         ]
      },
      {
         "ReservationID":4999,
         "ScheduleID":514071737,
         "Day":4,
         "Start":"09:00",
         "End":"09:45",
         "Color":"#A6CAF0",
         "X1":30000,
         "Y1":59,
         "X2":40000,
         "Y2":104,
         "Class":"9C",
         "AllowEdit":false,
         "AllowAddMoveRemove":false,
         "Groups":[
            {
               "ShortCaption":"MA",
               "Caption":"MA",
               "FullCaption":"Matematiikka",
               "Class":"9C",
               "Teachers":[
                  {
                     "Id":62,
                     "Caption":"JAA",
                     "LongCaption":"Jakokulma Jaakko",
                     "ScheduleVisible":true
                  }
               ],
               "Rooms":[
                  {
                     "Id":195,
                     "Caption":"001",
                     "LongCaption":"Cafeteria",
                     "ScheduleVisible":true
                  }
               ]
            }
         ]
      },
      {
         "ReservationID":5704,
         "ScheduleID":514071737,
         "Day":5,
         "Start":"08:00",
         "End":"08:45",
         "Color":"#A6CAF0",
         "X1":40000,
         "Y1":0,
         "X2":50000,
         "Y2":44,
         "Class":"9C",
         "AllowEdit":false,
         "AllowAddMoveRemove":false,
         "Groups":[
            {
               "ShortCaption":"OP",
               "Caption":"OP",
               "FullCaption":"Opinto-ohjaus",
               "Class":"9C"
            }
         ]
      },
      {
         "ReservationID":5705,
         "ScheduleID":514071737,
         "Day":5,
         "Start":"09:00",
         "End":"09:45",
         "Color":"#A6CAF0",
         "X1":40000,
         "Y1":59,
         "X2":50000,
         "Y2":104,
         "Class":"9C",
         "AllowEdit":false,
         "AllowAddMoveRemove":false,
         "Groups":[
            {
               "ShortCaption":"OP",
               "Caption":"OP",
               "FullCaption":"Opinto-ohjaus",
               "Class":"9C"
            }
         ]
      }
   ],
   "Terms":[
      {
         "Name":"Syksy",
         "StartDate":"2020-06-15",
         "EndDate":"2020-12-19"
      },
      {
         "Name":"Kevät",
         "StartDate":"2021-01-04",
         "EndDate":"2021-06-04"
      }
   ]
}

````

## Explaination on how this works
Let's begin.
SPOILER: This is a complete mess, really. Thanks visma!

### Schedule Day
Here's an example schedule "reservation", but we call it as a day:
````
{
         "ReservationID":5702,
         "ScheduleID":514071737,
         "Day":1,
         "Start":"08:00",
         "End":"08:45",
         "Color":"#A6CAF0",
         "X1":0,
         "Y1":0,
         "X2":10000,
         "Y2":44,
         "Class":"9C",
         "AllowEdit":false,
         "AllowAddMoveRemove":false,
         "Groups":[
            {
               "ShortCaption":"MA",
               "Caption":"MA",
               "FullCaption":"Matematiikka",
               "Class":"9C",
               "Teachers":[
                  {
                     "Id":62,
                     "Caption":"JAA",
                     "LongCaption":"Jakokulma Jaakko",
                     "ScheduleVisible":true
                  }
               ],
               "Rooms":[
                  {
                     "Id":195,
                     "Caption":"001",
                     "LongCaption":"Cafeteria",
                     "ScheduleVisible":true
                  }
               ]
            }
         ]
      }
````
* `ReservationID` is an ID from Wilma's backend, that's the "reservation", TL;DR: When teacher adds new lesson to the schedule 

