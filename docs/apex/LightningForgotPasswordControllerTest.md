---
hide:
  - path
---

# LightningForgotPasswordControllerTest Class

`ISTEST`

## Class Diagram

```mermaid
graph TD
  LightningForgotPasswordControllerTest["LightningForgotPasswordControllerTest"]:::mainApexClass
  click LightningForgotPasswordControllerTest "/objects/LightningForgotPasswordControllerTest/"
  ForgotPasswordController["ForgotPasswordController"]:::apexClass
  click ForgotPasswordController "/apex/ForgotPasswordController/"
  ForgotPasswordControllerTest["ForgotPasswordControllerTest"]:::apexTestClass
  click ForgotPasswordControllerTest "/apex/ForgotPasswordControllerTest/"
  LightningForgotPasswordController["LightningForgotPasswordController"]:::apexClass
  click LightningForgotPasswordController "/apex/LightningForgotPasswordController/"

  LightningForgotPasswordControllerTest --> ForgotPasswordController
  LightningForgotPasswordControllerTest --> ForgotPasswordControllerTest
  LightningForgotPasswordControllerTest --> LightningForgotPasswordController


  ForgotPasswordControllerTest --> ForgotPasswordController
  LightningForgotPasswordController --> ForgotPasswordController

classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0,1,2 stroke:#4C9F70,stroke-width:4px;
linkStyle 3,4 stroke:#A6A6A6,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
@IsTest(SeeAllData = true)
public with sharing class LightningForgotPasswordControllerTest {

 /* Verifies that ForgotPasswordController handles invalid usernames appropriately */
 @IsTest
 static void testLightningForgotPasswordControllerInvalidUserName() {
  System.assertEquals(LightningForgotPasswordController.forgotPassword('fakeUser', 'http://a.com'), Label.Site.invalid_email);
  System.assertEquals(LightningForgotPasswordController.forgotPassword(null, 'http://a.com'), Label.Site.invalid_email);
  System.assertEquals(LightningForgotPasswordController.forgotPassword('a', '/home/home.jsp'), Label.Site.invalid_email);
 }

 /* Verifies that null checkEmailRef url throws proper exception. */
 @IsTest
 static void testLightningForgotPasswordControllerWithNullCheckEmailRef() {
  System.assertEquals(LightningForgotPasswordController.forgotPassword('a', null), 'Argument 1 cannot be null');
  System.assertEquals(LightningForgotPasswordController.forgotPassword('a@salesforce.com', null), 'Argument 1 cannot be null');
 }

 /* Verifies that LightningForgotPasswordController object is instantiated correctly. */
 @IsTest
 static void LightningForgotPasswordControllerInstantiation() {
  LightningForgotPasswordController controller = new LightningForgotPasswordController();
  System.assertNotEquals(controller, null);
 }
}
```

## Methods
### `testLightningForgotPasswordControllerInvalidUserName()`

`ISTEST`

#### Signature
```apex
private static void testLightningForgotPasswordControllerInvalidUserName()
```

#### Return Type
**void**

---

### `testLightningForgotPasswordControllerWithNullCheckEmailRef()`

`ISTEST`

#### Signature
```apex
private static void testLightningForgotPasswordControllerWithNullCheckEmailRef()
```

#### Return Type
**void**

---

### `LightningForgotPasswordControllerInstantiation()`

`ISTEST`

#### Signature
```apex
private static void LightningForgotPasswordControllerInstantiation()
```

#### Return Type
**void**