---
hide:
  - path
---

# WeatherServiceTest Class

`ISTEST`

## Class Diagram

```mermaid
graph TD
  WeatherServiceTest["WeatherServiceTest"]:::mainApexClass
  click WeatherServiceTest "/objects/WeatherServiceTest/"
  WeatherService["WeatherService"]:::apexClass
  click WeatherService "/apex/WeatherService/"

  WeatherServiceTest --> WeatherService



classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#4C9F70,stroke-width:4px;
```

<!-- Apex description -->

## Apex Code

```java
@isTest
private class WeatherServiceTest {
    @isTest
    static void getResortWeather_works() {
        // Set up test data
        Datetime dateToCheck = Datetime.newInstance(2024, 7, 14);

        // Set up mock HTTP response
        String mockResponse = '{"weather": [{"temperature": 10.0},{"temperature": 30.0}]}';
        Test.setMock(
            HttpCalloutMock.class,
            new MockHttpResponse(200, mockResponse)
        );

        // Call the method to be tested
        Test.startTest();
        WeatherService.Weather weather = WeatherService.getResortWeather(
            dateToCheck
        );
        Test.stopTest();

        // Assert the results
        Assert.areEqual(10.0, weather.minTemperatureC);
        Assert.areEqual(50.0, weather.minTemperatureF);
        Assert.areEqual(30.0, weather.maxTemperatureC);
        Assert.areEqual(86.0, weather.maxTemperatureF);
        Assert.areEqual(
            'On July 14, temperature should be between 10.0°C (50.0°F) and 30.0°C (86.0°F) at Coral Cloud Resorts.',
            weather.description
        );
    }

    @isTest
    static void getResortWeather_failsWithError() {
        // Set up mock HTTP response
        Test.setMock(HttpCalloutMock.class, new MockHttpResponse(404, ''));

        // Call the method to be tested
        Test.startTest();
        try {
            WeatherService.getResortWeather(Datetime.newInstance(2024, 7, 14));
            Assert.fail('Expected CalloutException');
        } catch (CalloutException e) {
            System.assert(e.getMessage().startsWith('Bad response'));
        }
        Test.stopTest();
    }

    private class MockHttpResponse implements HttpCalloutMock {
        private Integer statusCode;
        private String body;

        public MockHttpResponse(Integer statusCode, String body) {
            this.statusCode = statusCode;
            this.body = body;
        }

        public HttpResponse respond(HttpRequest request) {
            HttpResponse res = new HttpResponse();
            res.setBody(body);
            res.setStatusCode(statusCode);
            return res;
        }
    }
}
```

## Methods
### `getResortWeather_works()`

`ISTEST`

#### Signature
```apex
private static void getResortWeather_works()
```

#### Return Type
**void**

---

### `getResortWeather_failsWithError()`

`ISTEST`

#### Signature
```apex
private static void getResortWeather_failsWithError()
```

#### Return Type
**void**

## Classes
### MockHttpResponse Class

**Implements**

HttpCalloutMock

#### Fields
##### `statusCode`

###### Signature
```apex
private statusCode
```

###### Type
Integer

---

##### `body`

###### Signature
```apex
private body
```

###### Type
String

#### Constructors
##### `MockHttpResponse(statusCode, body)`

###### Signature
```apex
public MockHttpResponse(Integer statusCode, String body)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| statusCode | Integer |  |
| body | String |  |

#### Methods
##### `respond(request)`

###### Signature
```apex
public HttpResponse respond(HttpRequest request)
```

###### Parameters
| Name | Type | Description |
|------|------|-------------|
| request | HttpRequest |  |

###### Return Type
**HttpResponse**