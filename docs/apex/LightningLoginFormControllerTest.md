---
hide:
  - path
---

# LightningLoginFormControllerTest Class

`ISTEST`

## Class Diagram

```mermaid
graph TD
  LightningLoginFormControllerTest["LightningLoginFormControllerTest"]:::mainApexClass
  click LightningLoginFormControllerTest "/objects/LightningLoginFormControllerTest/"
  LightningLoginFormController["LightningLoginFormController"]:::apexClass
  click LightningLoginFormController "/apex/LightningLoginFormController/"

  LightningLoginFormControllerTest --> LightningLoginFormController



classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#4C9F70,stroke-width:4px;
```

<!-- Apex description -->

## Apex Code

```java
@IsTest(SeeAllData = true)
public with sharing class LightningLoginFormControllerTest {

 @IsTest
 static void LightningLoginFormControllerInstantiation() {
  LightningLoginFormController controller = new LightningLoginFormController();
  System.assertNotEquals(controller, null);
 }

 @IsTest
 static void testIsUsernamePasswordEnabled() {
  System.assertEquals(true, LightningLoginFormController.getIsUsernamePasswordEnabled());
 }

 @IsTest
 static void testIsSelfRegistrationEnabled() {
  System.assertEquals(false, LightningLoginFormController.getIsSelfRegistrationEnabled());
 }

 @IsTest
 static void testGetSelfRegistrationURL() {
  System.assertEquals(null, LightningLoginFormController.getSelfRegistrationUrl());
 }

 @IsTest
 static void testAuthConfig() {
  Auth.AuthConfiguration authConfig = LightningLoginFormController.getAuthConfig();
  System.assertNotEquals(null, authConfig);
 }
}
```

## Methods
### `LightningLoginFormControllerInstantiation()`

`ISTEST`

#### Signature
```apex
private static void LightningLoginFormControllerInstantiation()
```

#### Return Type
**void**

---

### `testIsUsernamePasswordEnabled()`

`ISTEST`

#### Signature
```apex
private static void testIsUsernamePasswordEnabled()
```

#### Return Type
**void**

---

### `testIsSelfRegistrationEnabled()`

`ISTEST`

#### Signature
```apex
private static void testIsSelfRegistrationEnabled()
```

#### Return Type
**void**

---

### `testGetSelfRegistrationURL()`

`ISTEST`

#### Signature
```apex
private static void testGetSelfRegistrationURL()
```

#### Return Type
**void**

---

### `testAuthConfig()`

`ISTEST`

#### Signature
```apex
private static void testAuthConfig()
```

#### Return Type
**void**