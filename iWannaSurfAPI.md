The Android application is backed by an API, that provides the relevant data for the application. The main use of this API is to receive a location and max radius in km, and with this information it returns a list of surf spots ordered by relevancy and best conditions for surfing, for the current moment.

### The API is a REST API, implemented in [NodeJS](https://nodejs.org/) on top of the [Express Framework](https://expressjs.com/).
This allows the following advantages:
* It is fast - It runs on [Google's V8 Engine](https://developers.google.com/v8/), which is an open-source JavaScript engine written in C++.
* Being an open source it has a big repository of good-to-go tools and modules, backed by NPM. NPM offers several modules that increases productivity and removes the necessity to reinvent the wheel.
* Real time applications (such as this API) beneficts from its event-driven architecture.

This decoupling allows the Android application to act independant of the implementation, and allows future changes to the algorithm or database related changes to have little to no impact on the Application, hence it will not need to update. Also provides the advantage to supported other applications if needed (i.e iOS, Windows, Web, etc.).

# Supported API operations
### Suggest best Spot for a given location and radius
```
GET /api/suggest?lat={latitue}&lon={longitude}&radius={radius_in_km}
```
Which has the following response type
```javascript
let apiResponse = new Schema({
    dbSpot: {
        // Data saved in our DataBase, follows model.
        identification: {
            name: String,
            api_id: Number,
            lat: String,
            lon: String
        }
    },
    apiSpot: {
        maxTemp: Number,                                    /* Maximum temperature in degrees celsius */
        mixTemp: Number,                                    /* Minimum temperature in degrees celsius */
        data: {
            swell: {
                height: Number,                             /* Height in metres */ 
                period: Number,                             /* Period in Seconds */
                direction: Number,                          /* Swell direction in degrees 0-360 */
                compassDirection: String                    /* Swell direction in 16-point compass i.e NNW */
            },
            wind: {
                speed: Number,                              /* Wind Speed in km/h */
                direction: Number,                          /* Wind Direction i degrees 0-360 */
                compassDirection: String                    /* Compass direction in 16-point compass */
            },
            weather: {
                desc: String,                               /* Weather description */
                precipitation: Number,                      /* Precipitation in mm */
                humidity: Number,                           /* Humidity */
                feelsLike: Number,                          /* Feels like temperature in degree celsius */
                windChill: Number,                          /* Wind chill in degrees celsius */ 
                windGusts: Number,                          /* Wind gust in km/h */
                waterTemp: Number                           /* Water temperature in degrees celsius */
            }
        }
    }
})
```

### Log in and out
```
POST /api/user/login?username={username}&password={password}
```
```
GET /api/user/logout
```
Login example:
```
POST /api/user/login?username=Alo&password=Alo12345
```

### Create, delete and update spots
```
POST /api/spot/create
```
```
POST /api/spot/update
```
Spot <=> Create and update request body parameters
```
{
    identification: {
        lat: body.lat,
        lon: body.lon,
        name: body.name
    },
    additionalInfo: {
        realLat: body.realLat,
        realLon: body.realLon,
        thumbsUp: body.thumbsUp,
        thumbsDown: body.thumbsDown,
        crowd: {
           weekDays: body.weekDays,
           weekEnds: body.weekEnds
        }
    },
    swell: {
        height: {
            min: body.minHeight,
            max: body.maxHeight
        },
        period: {
            min: body.minPeriod,
            max: body.maxPeriod
        },
        direction: {
            min: body.minSwellDirection,
            max: body.maxSwellDirection
        },
        compassDirection: body.swellCompassDirection,
    },
    wind: {
        speed: {
            min: body.minSpeed,
            max: body.maxSpeed
        },
        direction: {
            min: body.minWindDirection,
            max: body.maxWindDirection
        },
        compassDirection: body.windCompassDirection
    }
}
```
```
POST /api/spot/delete
```
Spot <=> Request body parameters:
```
_id : body.id
```