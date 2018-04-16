The data to be saved in our custom database relates only to Surf locations, and its optimum conditions for this practice, so there is only the need to save data that allow the identification and the conditions for each spot.

For storage we have chosen a non relational database, MongoDB, which offer the following advantages for our project:
* Schema-less storage, as our data schema is likely to change over time this type of storage is better suited.
* MongoDB has lower latency for each query, as it is doing less work, there are no joins or transactions, which in result means that a higher load in terms of queries can be handled. This is important due to the amount of users the application might have to support.
* Write speed is faster as there are no transactions or rollbacks.
* There are no complex queries or joins, so reading documents is fairly simple.
* It is not affected by SQL injection.
* Horizontally scalable (add more servers, i.e Sharding).
* MongoDB is faster than traditional database systems.

The Database follows the following model/schema:

```javascript
let Interval = {
    min: Number,
    max: Number
}

let model = new Schema({
    identification: {
        name: String,
        api_id: Number,
        lat: String,
        lon: String
    },
    swell: {
        height: Interval,           /* Swell wave height in metres */
        period: Interval,           /* Swell period in seconds */
        direction: Interval,        /* Swell Direction in degree */
        compassDirection: [String], /* Compass Direction for Swell, 16-point compass */
    },
    wind: {
        speed: Interval,            /* Wind speed in kmh*/
        direction: Interval,        /* Wind direction in degrees */
        compassDirection: [String]  /* Compass Direction for Wind, 16-point compass */
    }
})
```

The database initially will have all spots supported but only the structure of 
<code>
model.identification
</code>
shall be filled with information, the rest of the fields/structures are to be filled by users with information based on each spot's best conditions. This feature is supported by the mobile application itself, where any user can offer an input.




