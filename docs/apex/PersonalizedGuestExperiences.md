---
hide:
  - path
---

# PersonalizedGuestExperiences Class

## Class Diagram

```mermaid
graph TD
  PersonalizedGuestExperiences["PersonalizedGuestExperiences"]:::mainApexClass
  click PersonalizedGuestExperiences "/objects/PersonalizedGuestExperiences/"
  ExperienceSessionController["ExperienceSessionController"]:::apexClass
  click ExperienceSessionController "/apex/ExperienceSessionController/"

  PersonalizedGuestExperiences --> ExperienceSessionController



classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#4C9F70,stroke-width:4px;
```

<!-- Apex description -->

## Apex Code

```java
public with sharing class PersonalizedGuestExperiences {

    // Make this method available for grounding
    // the Generate_Personalized_Schedule prompt template
    @InvocableMethod
    public static List<Response> getSessions(List<Request> requests) {
        Request input = requests[0];
        Contact contact = input.myContact;

        List<Session__c> sessions =
            ExperienceSessionController.getSessions(contact);

        // Create expected response
        List<Response> responses = new List<Response>();
        Response res = new Response();
        res.prompt = JSON.serialize(sessions);
        responses.add(res);
        return responses;
    }

    // The variables in this class need to match the prompt template inputs,
    // that may be different on each prompt template
    public class Request {
        @InvocableVariable(required=true)
        public Contact myContact;
    }

    public class Response {
        @InvocableVariable
        public String Prompt;
    }
}
```

## Methods
### `getSessions(requests)`

`INVOCABLEMETHOD`

#### Signature
```apex
public static List<Response> getSessions(List<Request> requests)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| requests | List&lt;Request&gt; |  |

#### Return Type
**List&lt;Response&gt;**

## Classes
### Request Class

#### Fields
##### `myContact`

`INVOCABLEVARIABLE`

###### Signature
```apex
public myContact
```

###### Type
Contact

### Response Class

#### Fields
##### `Prompt`

`INVOCABLEVARIABLE`

###### Signature
```apex
public Prompt
```

###### Type
String