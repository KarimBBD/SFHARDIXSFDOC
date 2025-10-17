---
hide:
  - path
---

# SampleDataGenerator Class

## Class Diagram

```mermaid
graph TD
  SampleDataGenerator["SampleDataGenerator"]:::mainApexClass
  click SampleDataGenerator "/objects/SampleDataGenerator/"
  SampleBookingBatch["SampleBookingBatch"]:::apexClass
  click SampleBookingBatch "/apex/SampleBookingBatch/"
  SampleDataTest["SampleDataTest"]:::apexTestClass
  click SampleDataTest "/apex/SampleDataTest/"

  SampleDataGenerator --> SampleBookingBatch

  SampleDataTest --> SampleDataGenerator

  SampleDataTest --> SampleBookingBatch

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#4C9F70,stroke-width:4px;
linkStyle 1 stroke:#FF8C00,stroke-width:2px;
linkStyle 2 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
public with sharing class SampleDataGenerator {
    private static final List<Time> SESSION_TIMES = new List<Time>{
        Time.newInstance(9, 0, 0, 0),
        Time.newInstance(13, 30, 0, 0)
    };

    private static final Integer SESSION_BATCH_SIZE = 500;
    @TestVisible
    private static final Integer FUTURE_DAYS_COVERED = 20;
    @TestVisible
    private static final Integer PAST_DAYS_COVERED = 5;

    public static Id generateData() {
        // Remove current sessions and bookings
        delete [SELECT Id FROM Booking__c];
        delete [SELECT Id FROM Session__c];

        // Get existing contacts and experiences
        List<Contact> contacts = [SELECT Id FROM Contact];
        List<Experience__c> experiences = [
            SELECT Id, Capacity__c
            FROM Experience__c
        ];

        // Generate new sessions
        List<Session__c> sessions = generateSessions(experiences);
        insert sessions;

        // Generate bookings in batch to avoid hitting DML limits
        SampleBookingBatch sampleBooking = new SampleBookingBatch(
            experiences,
            sessions,
            contacts
        );
        Id batchProcessId = Database.executeBatch(
            sampleBooking,
            SESSION_BATCH_SIZE
        );
        return batchProcessId;
    }

    private static List<Session__c> generateSessions(
        List<Experience__c> experiences
    ) {
        List<Session__c> sessions = new List<Session__c>();
        for (Experience__c experience : experiences) {
            Date sessionDate = Date.today().addDays(0 - PAST_DAYS_COVERED);
            for (
                Integer i = 0; i < PAST_DAYS_COVERED + FUTURE_DAYS_COVERED; i++
            ) {
                sessionDate = sessionDate.addDays(1);
                for (Time sessionTime : SESSION_TIMES) {
                    Session__c session = new Session__c();
                    session.Date__c = sessionDate;
                    session.Experience__c = experience.Id;
                    session.Start_Time__c = sessionTime;
                    sessions.add(session);
                }
            }
        }
        return sessions;
    }
}
```

## Fields
### `SESSION_TIMES`

#### Signature
```apex
private static final SESSION_TIMES
```

#### Type
List&lt;Time&gt;

---

### `SESSION_BATCH_SIZE`

#### Signature
```apex
private static final SESSION_BATCH_SIZE
```

#### Type
Integer

---

### `FUTURE_DAYS_COVERED`

`TESTVISIBLE`

#### Signature
```apex
private static final FUTURE_DAYS_COVERED
```

#### Type
Integer

---

### `PAST_DAYS_COVERED`

`TESTVISIBLE`

#### Signature
```apex
private static final PAST_DAYS_COVERED
```

#### Type
Integer

## Methods
### `generateData()`

#### Signature
```apex
public static Id generateData()
```

#### Return Type
**Id**

---

### `generateSessions(experiences)`

#### Signature
```apex
private static List<Session__c> generateSessions(List<Experience__c> experiences)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| experiences | List&lt;Experience__c&gt; |  |

#### Return Type
**List&lt;Session__c&gt;**