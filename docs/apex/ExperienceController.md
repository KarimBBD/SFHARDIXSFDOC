---
hide:
  - path
---

# ExperienceController Class

## Class Diagram

```mermaid
graph TD
  ExperienceController["ExperienceController"]:::mainApexClass
  click ExperienceController "/objects/ExperienceController/"
  ExperienceControllerTest["ExperienceControllerTest"]:::apexTestClass
  click ExperienceControllerTest "/apex/ExperienceControllerTest/"


  ExperienceControllerTest --> ExperienceController


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
public with sharing class ExperienceController {
    static Integer PAGE_SIZE = 9;

    /**
     * Endpoint that retrieves the sessions associated with an experience and a date
     * @param experienceId Experience ID
     * @param timestamp Timestamp representing the date on which the sessions take place
     * @return List of Session__c records
     */
    @AuraEnabled(cacheable=true scope='global')
    public static List<Session__c> getExperienceSessionsForDate(
        Id experienceId,
        Long timestamp
    ) {
        Date dateFilter = Datetime.newInstance(timestamp).date();
        List<Session__c> sessions = [
            SELECT
                Id,
                Booked_Slots__c,
                Capacity__c,
                End_Time__c,
                Percentage_Booked__c,
                Start_Time__c,
                Status__c,
                Experience__r.Price__c
            FROM Session__c
            WHERE Experience__c = :experienceId AND Date__c = :dateFilter
            WITH SECURITY_ENFORCED
            ORDER BY Start_Time__c ASC
            LIMIT 10
        ];
        return sessions;
    }

    @AuraEnabled(Cacheable=true scope='global')
    public static PagedResult getExperiences(String type, Integer pageNumber) {
        String whereClause = '';
        if (type != null || type != '') {
            whereClause = 'WHERE Type__c = :type';
        }
        Integer pageSize = ExperienceController.PAGE_SIZE;
        Integer offset = (pageNumber - 1) * pageSize;
        PagedResult result = new PagedResult();
        result.pageSize = pageSize;
        result.pageNumber = pageNumber;
        result.totalItemCount = Database.countQuery(
            'SELECT count() FROM Experience__c ' + whereClause
        );
        result.records = Database.query(
            'SELECT Id, Name, Description__c, Rating__c, Picture_URL__c FROM Experience__c ' +
                whereClause +
                ' WITH SECURITY_ENFORCED' +
                ' ORDER BY Name LIMIT :pageSize OFFSET :offset'
        );
        return result;
    }

    public with sharing class PagedResult {
        @AuraEnabled
        public Integer pageSize { get; set; }
    
        @AuraEnabled
        public Integer pageNumber { get; set; }
    
        @AuraEnabled
        public Integer totalItemCount { get; set; }
    
        @AuraEnabled
        public Object[] records { get; set; }
    }
    
}
```

## Fields
### `PAGE_SIZE`

#### Signature
```apex
private static PAGE_SIZE
```

#### Type
Integer

## Methods
### `getExperienceSessionsForDate(experienceId, timestamp)`

`AURAENABLED`

Endpoint that retrieves the sessions associated with an experience and a date

#### Signature
```apex
public static List<Session__c> getExperienceSessionsForDate(Id experienceId, Long timestamp)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| experienceId | Id | Experience ID |
| timestamp | Long | Timestamp representing the date on which the sessions take place |

#### Return Type
**List&lt;Session__c&gt;**

List of Session__c records

---

### `getExperiences(type, pageNumber)`

`AURAENABLED`

#### Signature
```apex
public static PagedResult getExperiences(String type, Integer pageNumber)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| type | String |  |
| pageNumber | Integer |  |

#### Return Type
**PagedResult**

## Classes
### PagedResult Class

#### Properties
##### `pageSize`

`AURAENABLED`

###### Signature
```apex
public pageSize
```

###### Type
Integer

---

##### `pageNumber`

`AURAENABLED`

###### Signature
```apex
public pageNumber
```

###### Type
Integer

---

##### `totalItemCount`

`AURAENABLED`

###### Signature
```apex
public totalItemCount
```

###### Type
Integer

---

##### `records`

`AURAENABLED`

###### Signature
```apex
public records
```

###### Type
Object