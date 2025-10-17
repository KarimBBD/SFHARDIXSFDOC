---
hide:
  - path
---

# WeatherService Class

## Class Diagram

```mermaid
graph TD
  WeatherService["WeatherService"]:::mainApexClass
  click WeatherService "/objects/WeatherService/"
  CheckWeather["CheckWeather"]:::apexClass
  click CheckWeather "/apex/CheckWeather/"
  WeatherServiceTest["WeatherServiceTest"]:::apexTestClass
  click WeatherServiceTest "/apex/WeatherServiceTest/"


  CheckWeather --> WeatherService
  WeatherServiceTest --> WeatherService


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
public class WeatherService {
    /**
     * Gets the weather at Coral Cloud Resorts for the provided date
     */
    public static Weather getResortWeather(Datetime dateToCheck) {
        // Copilot was trained in 2023 so it will use 2023 as the default year if
        // the user does not specify a year in their prompt. This means that we need
        // to adjust the input date to be on the current year.
        Integer currentYear = Date.today().year();
        Integer yearDelta = currentYear - dateToCheck.year();
        dateToCheck = dateToCheck.addYears(yearDelta);
        String isoDate = dateToCheck.format('yyyy-MM-dd');
        String dateString = dateToCheck.format('MMMM d');

        // Prepare API request
        HttpRequest req = new HttpRequest();
        req.setEndpoint(
            'callout:Weather_Endpoint/weather?lat=37.789782764570425&lon=-122.39723702244089&date=' +
            isoDate
        );
        req.setMethod('GET');
        // Make callout
        Http http = new Http();
        HttpResponse res = http.send(req);
        if (res.getStatusCode() != 200) {
            throw new CalloutException('Bad response: ' + res);
        }

        // The response contains a list of temperatures for different times of the day
        // We parse the response and find the min and max temperatures
        String body = res.getBody();
        WeatherApiResponse weatherResponse = (WeatherApiResponse) JSON.deserialize(
            body,
            WeatherAPIResponse.class
        );
        List<Decimal> temperatures = new List<Decimal>();
        for (TemperatureWrapper item : weatherResponse.weather) {
            if (item.temperature != null) {
                temperatures.add(item.temperature);
            }
        }
        temperatures.sort();

        // Prepare temperatures and description
        Decimal minTempC = temperatures[0];
        Decimal maxTempC = temperatures[temperatures.size() - 1];
        Decimal minTempF = toFahrenheit(minTempC);
        Decimal maxTempF = toFahrenheit(maxTempC);
        String description =
            'On ' +
            dateString +
            ', temperature should be between ' +
            minTempC +
            '°C (' +
            minTempF +
            '°F) and ' +
            maxTempC +
            '°C (' +
            maxTempF +
            '°F) at Coral Cloud Resorts.';

        // Return weather info
        Weather weather = new Weather();
        weather.minTemperatureC = minTempC;
        weather.minTemperatureF = minTempF;
        weather.maxTemperatureC = maxTempC;
        weather.maxTemperatureF = maxTempF;
        weather.description = description;
        return weather;
    }

    private static Decimal toFahrenheit(Decimal celsius) {
        return (celsius * 9 / 5 + 32).setScale(1);
    }

    private class WeatherApiResponse {
        public List<TemperatureWrapper> weather;
    }

    private class TemperatureWrapper {
        public Decimal temperature;
    }

    public class Weather {
        public Decimal minTemperatureC;
        public Decimal minTemperatureF;
        public Decimal maxTemperatureC;
        public Decimal maxTemperatureF;
        public String description;
    }
}
```

## Methods
### `getResortWeather(dateToCheck)`

Gets the weather at Coral Cloud Resorts for the provided date

#### Signature
```apex
public static Weather getResortWeather(Datetime dateToCheck)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| dateToCheck | Datetime |  |

#### Return Type
**Weather**

---

### `toFahrenheit(celsius)`

#### Signature
```apex
private static Decimal toFahrenheit(Decimal celsius)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| celsius | Decimal |  |

#### Return Type
**Decimal**

## Classes
### WeatherApiResponse Class

#### Fields
##### `weather`

###### Signature
```apex
public weather
```

###### Type
List&lt;TemperatureWrapper&gt;

### TemperatureWrapper Class

#### Fields
##### `temperature`

###### Signature
```apex
public temperature
```

###### Type
Decimal

### Weather Class

#### Fields
##### `minTemperatureC`

###### Signature
```apex
public minTemperatureC
```

###### Type
Decimal

---

##### `minTemperatureF`

###### Signature
```apex
public minTemperatureF
```

###### Type
Decimal

---

##### `maxTemperatureC`

###### Signature
```apex
public maxTemperatureC
```

###### Type
Decimal

---

##### `maxTemperatureF`

###### Signature
```apex
public maxTemperatureF
```

###### Type
Decimal

---

##### `description`

###### Signature
```apex
public description
```

###### Type
String