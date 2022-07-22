# 2 MVP Features of Heng's CatBnB!

## What does the state look like

```json
{
  "session":{
    "user":{
      "id":1,
      "email":"meowone@cat.com",
      "username":"catuser1",
      "firstName":"Meowone",
      "lastName":"Cat",
      "createdAt":"2022-07-22T20:10:54.000Z",
      "updatedAt":"2022-07-22T20:10:54.000Z",
    }
  },
  "Spots": {
        "1":{
            "id": 1,
            "ownerId": 1,
            "address": "Rd Orange Cat 1",
            "city": "Cattown",
            "state": "CT",
            "country": "Nation of Cat",
            "lat": 11.1111111,
            "lng": 111.1111111,
            "name": "Cattown Vella",
            "description": "Best gathering place for cats in Cattown",
            "price": 111,
            "createdAt": "2022-07-22T20:10:54.000Z",
            "updatedAt": "2022-07-22T20:10:54.000Z",
            "previewImage": {
                "6":{
                    "id": 6,
                    "url": "https://backofthebrain.files.wordpress.com/2012/06/many-cats-in-the-room.jpg"
                },
                //...
            }
        },
        //...
    },
    "Bookings": {
        "1":{
            "id": 1,
            "startDate": "2021-01-02",
            "endDate": "2021-01-10",
            "spotId": 2,
            "userId": 1,
            "createdAt": "2022-07-22T20:10:54.000Z",
            "updatedAt": "2022-07-22T20:10:54.000Z",
            "Spot": {
                "id": 2,
            },
        //...
        }
    }
}
```

## Spot CRUD


## Booking CRUD