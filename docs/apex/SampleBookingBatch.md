---
hide:
  - path
---

# SampleBookingBatch Class

**Implements**

Database.Batchable&lt;Session__c&gt;

## Class Diagram

```mermaid
graph TD
  SampleBookingBatch["SampleBookingBatch"]:::mainApexClass
  click SampleBookingBatch "/objects/SampleBookingBatch/"
  SampleDataGenerator["SampleDataGenerator"]:::apexClass
  click SampleDataGenerator "/apex/SampleDataGenerator/"
  SampleDataTest["SampleDataTest"]:::apexTestClass
  click SampleDataTest "/apex/SampleDataTest/"


  SampleDataGenerator --> SampleBookingBatch
  SampleDataTest --> SampleBookingBatch

  SampleDataTest --> SampleDataGenerator

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1 stroke:#FF8C00,stroke-width:2px;
linkStyle 2 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
public with sharing class SampleBookingBatch implements Database.Batchable<Session__c> {
    private List<Session__c> sessions;
    private List<Contact> contacts;
    private Map<Id, Integer> xpCapacities;

    @TestVisible
    private static final Decimal MIN_SESSION_FILL_PERCENT = 0.70;
    @TestVisible
    private static final Decimal MAX_SESSION_FILL_PERCENT = 0.85;

    public SampleBookingBatch(
        List<Experience__c> experiences,
        List<Session__c> sessions,
        List<Contact> contacts
    ) {
        this.sessions = sessions;
        this.contacts = contacts;
        // Get experience guest capacities
        this.xpCapacities = new Map<Id, Integer>();
        for (Experience__c experience : experiences) {
            this.xpCapacities.put(
                experience.Id,
                Integer.valueOf(experience.Capacity__c)
            );
        }
    }

    public Iterable<Session__c> start(Database.BatchableContext bc) {
        return this.sessions;
    }

    public void execute(
        Database.BatchableContext bc,
        List<Session__c> sessions
    ) {
        List<Booking__c> bookings = new List<Booking__c>();
        // Fill sessions
        for (Session__c session : sessions) {
            // Get session capacity based on experience
            Integer capacity = this.xpCapacities.get(session.Experience__c);

            // Calculate the booking target as a random value between 70% and 85% of capacity.
            Double targetPercentage =
                MIN_SESSION_FILL_PERCENT +
                (Math.random() *
                (MAX_SESSION_FILL_PERCENT - MIN_SESSION_FILL_PERCENT));
            Integer slotsToFill = Integer.valueOf(
                Math.ceil(capacity * targetPercentage)
            );

            // Fill session with random contacts
            while (slotsToFill > 0) {
                // Get random contact
                Integer randomIndex = Math.floor(
                        Math.random() * this.contacts.size()
                    )
                    .intValue();
                Contact contact = this.contacts.get(randomIndex);
                // Dynamically adjust the number of guests per booking based on remaining slots to fill and randomization
                Integer maxGuestsThisBooking = Math.min(6, slotsToFill);
                Integer numberOfGuests =
                    Math.floor(Math.random() * maxGuestsThisBooking)
                        .intValue() + 1;
                slotsToFill -= numberOfGuests;
                // Prepare booking record
                Booking__c booking = new Booking__c(
                    Contact__c = contact.Id,
                    Session__c = session.Id,
                    Number_of_Guests__c = numberOfGuests
                );
                bookings.add(booking);
            }
        }
        insert bookings;
    }

    public void finish(Database.BatchableContext bc) {
    }
}
```

## Fields
### `sessions`

#### Signature
```apex
private sessions
```

#### Type
List&lt;Session__c&gt;

---

### `contacts`

#### Signature
```apex
private contacts
```

#### Type
List&lt;Contact&gt;

---

### `xpCapacities`

#### Signature
```apex
private xpCapacities
```

#### Type
Map&lt;Id,Integer&gt;

---

### `MIN_SESSION_FILL_PERCENT`

`TESTVISIBLE`

#### Signature
```apex
private static final MIN_SESSION_FILL_PERCENT
```

#### Type
Decimal

---

### `MAX_SESSION_FILL_PERCENT`

`TESTVISIBLE`

#### Signature
```apex
private static final MAX_SESSION_FILL_PERCENT
```

#### Type
Decimal

## Constructors
### `SampleBookingBatch(experiences, sessions, contacts)`

#### Signature
```apex
public SampleBookingBatch(List<Experience__c> experiences, List<Session__c> sessions, List<Contact> contacts)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| experiences | List&lt;Experience__c&gt; |  |
| sessions | List&lt;Session__c&gt; |  |
| contacts | List&lt;Contact&gt; |  |

## Methods
### `start(bc)`

#### Signature
```apex
public Iterable<Session__c> start(Database.BatchableContext bc)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| bc | Database.BatchableContext |  |

#### Return Type
**Iterable&lt;Session__c&gt;**

---

### `execute(bc, sessions)`

#### Signature
```apex
public void execute(Database.BatchableContext bc, List<Session__c> sessions)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| bc | Database.BatchableContext |  |
| sessions | List&lt;Session__c&gt; |  |

#### Return Type
**void**

---

### `finish(bc)`

#### Signature
```apex
public void finish(Database.BatchableContext bc)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| bc | Database.BatchableContext |  |

#### Return Type
**void**