# API Specification


## Halls
Implemented in [server/routes/halls.js](https://github.com/kaikim97/CS492/blob/master/server/routes/halls.js)
<br>
<br>

### Retrieve a list of all hall objects
Use this request to retrieve a list of all existing hall objects in the database.

```GET /halls```
<br>
<br>

### Retrieve one hall object
Use this request to retrive one hall object corresponding to specific title, date, and time.

```GET /halls/hall?title={title}&date={date}&time={time}```
<br>
<br>

### Retrieve the number of available seats for specific halls
Use this request to retrieve the number of available seats for the movies playing for specific title and date.

```GET /halls/available?title={title}&date={date}```
<br>
<br>

### Preoccupy seats for a specific hall
Use this request to preoccupy specific seats for the hall corresponding to specific title, date, and time.

```POST /halls/preoccupy```

The request body should include the following fields:

| Field |       Type      |
|:-----:|:---------------:|
| title |      string     |
|  date |      string     |
|  time |      string     |
| seats | array of string |


The response example is:
```
[
    {
        "_id": "61a621689e4919177ea4b42c",
        "time": "0800",
        "available": 544
    },
    {
        "_id": "61a621689e4919177ea4b42d",
        "time": "1000",
        "available": 530
    }
]
```

<br>

### Create a new hall
Use this request to create a new hall object having specific title, date, time, and number of available seats.

```POST /halls```

The request body should include the following fields:

|   Field   |  Type  |
|:---------:|:------:|
|   title   | string |
|    date   | string |
|    time   | string |
| available | number |

<br>

### Delete specific hall object
Use this request to delete one hall object corresponding to specific title, date, and time.

```DELETE /halls/hall?title={title}&date={date}&time={time}```
<br>

### Clear *occupied* map of specific hall object
Use this request to clear the ```occupied``` map of the hall object corresponding to specific title, date, and time.

```PUT /halls/clear?title={title}&date={date}&time={time}```
<br>
<br>



## Reservations

Implemented in [server/routes/reservations.js](https://github.com/kaikim97/CS492/blob/master/server/routes/reservations.js)
<br>
<br>

### Retrieve a list of all reservation objects
Use this request to retrieve a list of all existing reservation objects in the database.

```GET /reservations```
<br>
<br>

### Retrieve one reservation object by user information
Use this request to retrive one reservation object of a user having specific birthdate, phone number, and password.

```GET /reservations/search?birth={birth}&phone={phone}&password={password}```
<br>
<br>

### Retrieve one reservation object by reservation ID
Use this request to retrive one reservation object of a user having specific reservation ID.

```GET /reservations/{reservationId}```
<br>
<br>

### Update the fields of a reservation object
Use this request to update the fields of a reservation object corresponding to a specific reservation ID.

```PUT /reservations/{reservationId}```

The request body should include the following fields:

|   Field  |  Type  |
|:--------:|:------:|
|   birth  | string |
|   phone  | string |
| password | string |
|   price  | number |

<br>

### Delete specific reservation object
Use this request to delete a reservation object having specific reservation ID and update corresponding information to the reserved hall object.

```DELETE /reservations/{reservationId}```
<br>
<br>


# References




# Contributors
## Frontend
### Seokhwan Kim
* graphQL
* 
## Backend
### Chani Jung
* Halls API implementation
* 



# Code Ownership
