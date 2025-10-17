---
hide:
  - path
---

# CheckWeather Class

## Class Diagram

```mermaid
graph TD
  CheckWeather["CheckWeather"]:::mainApexClass
  click CheckWeather "/objects/CheckWeather/"
  WeatherService["WeatherService"]:::apexClass
  click WeatherService "/apex/WeatherService/"

  CheckWeather --> WeatherService



classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#4C9F70,stroke-width:4px;
```

<!-- Apex description -->

## Apex Code

```java
public with sharing class CheckWeather {
    @InvocableMethod(
        label='Check Weather'
        description='Check weather at Coral Cloud Resorts at a specific date'
    )
    public static List<WeatherResponse> getWeather(
        List<WeatherRequest> requests
    ) {
        // Retrieve the date for which we want to check the weather
        Datetime dateToCheck = (Datetime) requests[0].dateToCheck;

        WeatherService.Weather weather = WeatherService.getResortWeather(
            dateToCheck
        );
        // Create the response for Copilot
        WeatherResponse response = new WeatherResponse();
        response.minTemperature = weather.minTemperatureC;
        response.maxTemperature = weather.maxTemperatureC;
        response.temperatureDescription =
            'Temperatures will be between ' +
            weather.minTemperatureC +
            '°C (' +
            weather.minTemperatureF +
            '°F) and ' +
            weather.maxTemperatureC +
            '°C (' +
            weather.maxTemperatureF +
            '°F) at Coral Cloud.';
        return new List<WeatherResponse>{ response };
    }

    public class WeatherRequest {
        @InvocableVariable(
            required=true
            description='Date for which we want to check the temperature. The variable needs to be an Apex Date type with format yyyy-MM-dd.'
        )
        public Date dateToCheck;
    }

    public class WeatherResponse {
        @InvocableVariable(
            description='Minimum temperature in Celsius at Coral Cloud Resorts location for the provided date'
        )
        public Decimal minTemperature;
        @InvocableVariable(
            description='Maximum temperature in Celsius at Coral Cloud Resorts location for the provided date'
        )
        public Decimal maxTemperature;
        @InvocableVariable(
            description='Description of temperatures at Coral Cloud Resorts location for the provided date'
        )
        public String temperatureDescription;
    }
}
```

## Methods
### `getWeather(requests)`

`INVOCABLEMETHOD`

#### Signature
```apex
public static List<WeatherResponse> getWeather(List<WeatherRequest> requests)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| requests | List&lt;WeatherRequest&gt; |  |

#### Return Type
**List&lt;WeatherResponse&gt;**

## Classes
### WeatherRequest Class

#### Fields
##### `dateToCheck`

`INVOCABLEVARIABLE`

###### Signature
```apex
public dateToCheck
```

###### Type
Date

### WeatherResponse Class

#### Fields
##### `minTemperature`

`INVOCABLEVARIABLE`

###### Signature
```apex
public minTemperature
```

###### Type
Decimal

---

##### `maxTemperature`

`INVOCABLEVARIABLE`

###### Signature
```apex
public maxTemperature
```

###### Type
Decimal

---

##### `temperatureDescription`

`INVOCABLEVARIABLE`

###### Signature
```apex
public temperatureDescription
```

###### Type
String