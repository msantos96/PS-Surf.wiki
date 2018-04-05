The data saved in our database follows this model.

```json
{

  "_id": "1",

  "identification": {

    "name": "Ericeira Surf Report",

    "api_id": "159",

    "lat": "1",

    "lon": "2"

  },

  "swell": {

    "unit": "m",

    "minBreak": {

      "min": 1,

      "max": 2

    },

    "maxBreak": {

      "min": 1,

      "max": 2

    },

    "primary": {

      "height": {

        "min": 1,

        "max": 2

      },

      "period": {

        "min": 1,

        "max": 2

      },

      "direction": {

        "low": 1.2,

        "high": 2.3

      },

      "compassDirection": ["NNW"]

    }

  },

  "wind": {

    "speed": {

      "min": 45,

      "max": 46

    },

    "direction":  {

      "min": 45,

      "max": 46

    }  ,

    "compassDirection": ["N"],

    "chill": {

      "min": 45,

      "max": 46

    },

    "gusts": {

      "min": 45,

      "max": 46

    },

    "unit": "kph"

  },

  "condition": {

    "pressure": {

      "min": 452,

      "max": 461

    },

    "temperature": {

      "min": 45,

      "max": 46

    },

    "weather": "10",

    "unitPressure": "mb",

    "unitTemp": "c"

  }

}
```