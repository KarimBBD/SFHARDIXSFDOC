---
hide:
  - path
---

# ContextService Class

## Class Diagram

```mermaid
graph TD
  ContextService["ContextService"]:::mainApexClass
  click ContextService "/objects/ContextService/"




classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

```

<!-- Apex description -->

## Apex Code

```java
public with sharing class ContextService {
    @AuraEnabled(cacheable=true)
    public static Boolean isCommunity() {
        Id siteId = Site.getSiteId();
        return siteId != null;
    }
}
```

## Methods
### `isCommunity()`

`AURAENABLED`

#### Signature
```apex
public static Boolean isCommunity()
```

#### Return Type
**Boolean**