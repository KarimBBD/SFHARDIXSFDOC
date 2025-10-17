---
hide:
  - path
---

# LightningForgotPasswordController Class

## Class Diagram

```mermaid
graph TD
  LightningForgotPasswordController["LightningForgotPasswordController"]:::mainApexClass
  click LightningForgotPasswordController "/objects/LightningForgotPasswordController/"
  ForgotPasswordController["ForgotPasswordController"]:::apexClass
  click ForgotPasswordController "/apex/ForgotPasswordController/"
  LightningForgotPasswordControllerTest["LightningForgotPasswordControllerTest"]:::apexTestClass
  click LightningForgotPasswordControllerTest "/apex/LightningForgotPasswordControllerTest/"

  LightningForgotPasswordController --> ForgotPasswordController

  LightningForgotPasswordControllerTest --> LightningForgotPasswordController

  LightningForgotPasswordControllerTest --> ForgotPasswordController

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
global class LightningForgotPasswordController {

    public LightningForgotPasswordController() {

    }

    @AuraEnabled
    public static String forgotPassword(String username, String checkEmailUrl) {
        try {
            Site.forgotPassword(username);
            ApexPages.PageReference checkEmailRef = new PageReference(checkEmailUrl);
            if(!Site.isValidUsername(username)) {
                return Label.Site.invalid_email;
            }
            aura.redirect(checkEmailRef);
            return null;
        }
        catch (Exception ex) {
            return ex.getMessage();
        }
    }

    @AuraEnabled
    global static String setExperienceId(String expId) {    
        // Return null if there is no error, else it will return the error message 
        try {
            if (expId != null) {
                Site.setExperienceId(expId);               
            }
            return null; 
        } catch (Exception ex) {
            return ex.getMessage();            
        }        
    } 
}
```

## Constructors
### `LightningForgotPasswordController()`

#### Signature
```apex
public LightningForgotPasswordController()
```

## Methods
### `forgotPassword(username, checkEmailUrl)`

`AURAENABLED`

#### Signature
```apex
public static String forgotPassword(String username, String checkEmailUrl)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| username | String |  |
| checkEmailUrl | String |  |

#### Return Type
**String**

---

### `setExperienceId(expId)`

`AURAENABLED`

#### Signature
```apex
global static String setExperienceId(String expId)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| expId | String |  |

#### Return Type
**String**