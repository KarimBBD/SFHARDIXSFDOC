---
hide:
  - path
---

# ExperienceSessionController Class

ExperienceSessionController provides methods to fetch Experience Sessions related to a Contact&#x27;s interests. 
 
This class is designed to support fetching sessions that match any of the specified interests 
of a contact on the current date. The sessions are limited to 10 to ensure performance and relevance.

## Class Diagram

```mermaid
graph TD
  ExperienceSessionController["ExperienceSessionController"]:::mainApexClass
  click ExperienceSessionController "/objects/ExperienceSessionController/"
  PersonalizedGuestExperiences["PersonalizedGuestExperiences"]:::apexClass
  click PersonalizedGuestExperiences "/apex/PersonalizedGuestExperiences/"


  PersonalizedGuestExperiences --> ExperienceSessionController


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * ExperienceSessionController provides methods to fetch Experience Sessions related to a Contact's interests.
 *
 * This class is designed to support fetching sessions that match any of the specified interests
 * of a contact on the current date. The sessions are limited to 10 to ensure performance and relevance.
 */
public with sharing class ExperienceSessionController {
    /**
     * Retrieves a list of Session__c records that match a Contact's interests for today's date.
     * This method looks for sessions where the Experience Type matches any of the three interests
     * specified in the Contact record.
     *
     * @param contact The Contact record whose interests are used to filter sessions.
     * @return List<Session__c> A list of up to 10 Session__c records matching the Contact's interests.
     */
    public static List<Session__c> getSessions(Contact contact) {
        List<Session__c> experienceSessions = [
            SELECT
                Experience_Name__c,
                Date__c,
                Start_Time__c,
                Duration_Hours__c,
                Location__c
            FROM Session__c
            WHERE
                (Experience__r.Type__c = :contact.Interest1__c
                OR Experience__r.Type__c = :contact.Interest2__c
                OR Experience__r.Type__c = :contact.Interest3__c)
                AND Date__c = TODAY
                AND Is_Canceled__c = FALSE
            WITH SECURITY_ENFORCED
            ORDER BY Start_Time__c ASC
            LIMIT 10
        ];
        return experienceSessions;
    }
}
```

## Methods
### `getSessions(contact)`

Retrieves a list of Session__c records that match a Contact&#x27;s interests for today&#x27;s date. 
This method looks for sessions where the Experience Type matches any of the three interests 
specified in the Contact record.

#### Signature
```apex
public static List<Session__c> getSessions(Contact contact)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| contact | Contact | The Contact record whose interests are used to filter sessions. |

#### Return Type
**List&lt;Session__c&gt;**

List&lt;Session__c&gt; A list of up to 10 Session__c records matching the Contact&#x27;s interests.