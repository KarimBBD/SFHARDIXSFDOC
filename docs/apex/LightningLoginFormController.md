---
hide:
  - path
---

# LightningLoginFormController Class

## Class Diagram

```mermaid
graph TD
  LightningLoginFormController["LightningLoginFormController"]:::mainApexClass
  click LightningLoginFormController "/objects/LightningLoginFormController/"
  LightningLoginFormControllerTest["LightningLoginFormControllerTest"]:::apexTestClass
  click LightningLoginFormControllerTest "/apex/LightningLoginFormControllerTest/"


  LightningLoginFormControllerTest --> LightningLoginFormController


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
global class LightningLoginFormController {

    public LightningLoginFormController() {
        
    }

    @AuraEnabled
    public static String login(String username, String password, String startUrl) {
        try{
            ApexPages.PageReference lgn = Site.login(username, password, startUrl);
            aura.redirect(lgn);
            return null;
        }
        catch (Exception ex) {
            return ex.getMessage();            
        }
    }
    
    @AuraEnabled
    public static Boolean getIsUsernamePasswordEnabled() {
        Auth.AuthConfiguration authConfig = getAuthConfig();
        return authConfig.getUsernamePasswordEnabled();
    }

    @AuraEnabled
    public static Boolean getIsSelfRegistrationEnabled() {
        Auth.AuthConfiguration authConfig = getAuthConfig();
        return authConfig.getSelfRegistrationEnabled();
    }

    @AuraEnabled
    public static String getSelfRegistrationUrl() {
        Auth.AuthConfiguration authConfig = getAuthConfig();
        if (authConfig.getSelfRegistrationEnabled()) {
            return authConfig.getSelfRegistrationUrl();
        }
        return null;
    }

    @AuraEnabled
    public static String getForgotPasswordUrl() {
        Auth.AuthConfiguration authConfig = getAuthConfig();
        return authConfig.getForgotPasswordUrl();
    }
    
    @TestVisible
    private static Auth.AuthConfiguration getAuthConfig(){
        Id networkId = Network.getNetworkId();
        Auth.AuthConfiguration authConfig = new Auth.AuthConfiguration(networkId,'');
        return authConfig;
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
### `LightningLoginFormController()`

#### Signature
```apex
public LightningLoginFormController()
```

## Methods
### `login(username, password, startUrl)`

`AURAENABLED`

#### Signature
```apex
public static String login(String username, String password, String startUrl)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| username | String |  |
| password | String |  |
| startUrl | String |  |

#### Return Type
**String**

---

### `getIsUsernamePasswordEnabled()`

`AURAENABLED`

#### Signature
```apex
public static Boolean getIsUsernamePasswordEnabled()
```

#### Return Type
**Boolean**

---

### `getIsSelfRegistrationEnabled()`

`AURAENABLED`

#### Signature
```apex
public static Boolean getIsSelfRegistrationEnabled()
```

#### Return Type
**Boolean**

---

### `getSelfRegistrationUrl()`

`AURAENABLED`

#### Signature
```apex
public static String getSelfRegistrationUrl()
```

#### Return Type
**String**

---

### `getForgotPasswordUrl()`

`AURAENABLED`

#### Signature
```apex
public static String getForgotPasswordUrl()
```

#### Return Type
**String**

---

### `getAuthConfig()`

`TESTVISIBLE`

#### Signature
```apex
private static Auth.AuthConfiguration getAuthConfig()
```

#### Return Type
**Auth.AuthConfiguration**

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