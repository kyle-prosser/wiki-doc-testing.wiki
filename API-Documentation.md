### This page covers the documentation of our in-house platform statistics API which is used to grab information regarding signs ins across the platform along with specific data relating to communicated notices, active users and academy signs.

_Please read the documentation carefully to gain a thorough understanding of the API and its methods._

> ### [POST] [/api/Bridge/GetActiveUsersByBridge]

**Paramaters**:

[DateTime] startDate  - This value is used to mark the start of a time period.

[DateTime] endDate - This value is used to mark the end of a time period.

[String] range - This value is used as a daily metric. 30 will return the last 30 days of content. If left blank, fall back will use start and end date.

```
{
  "startDate": "2023-05-11T13:14:48.212Z",
  "endDate": "2023-05-11T13:14:48.212Z",
  "range": "30"
}
```
Response:
```
{
  "meta": {
    "next": null
  },
  "reports": [
    {
      "title": "Sign-In Report 2023-05-12",
      "report_type": "SignInReport",
      "data": [
        {
          "date": "2023-05-11T00:00:00+01:00",
          "count": 92,
          "percent": 0,
          "average_length": 98
        },
        {
          "date": "2023-05-12T00:00:00+01:00",
          "count": 0,
          "percent": 0,
          "average_length": 0
        }
      ],
      "data_types": {
        "date": "date",
        "count": "integer",
        "percent": "integer",
        "average_length": "integer"
      }
    }
  ]
}
```
