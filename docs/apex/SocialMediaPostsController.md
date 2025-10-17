---
hide:
  - path
---

# SocialMediaPostsController Class

## Class Diagram

```mermaid
graph TD
  SocialMediaPostsController["SocialMediaPostsController"]:::mainApexClass
  click SocialMediaPostsController "/objects/SocialMediaPostsController/"




classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

```

<!-- Apex description -->

## Apex Code

```java
public with sharing class SocialMediaPostsController {
    @AuraEnabled
    public static String generateSocialMediaPosts(String experienceSessionId) {
        // Create inputs
        ConnectApi.WrappedValue experienceSessionValue = new ConnectApi.WrappedValue();
        experienceSessionValue.value = new Map<String, String>{
            'id' => experienceSessionId
        };
        Map<String, ConnectApi.WrappedValue> inputParams = new Map<String, ConnectApi.WrappedValue>{
            'Input:experienceSession' => experienceSessionValue
        };

        // Configure invocation parameters
        ConnectApi.EinsteinPromptTemplateGenerationsInput executeTemplateInput = new ConnectApi.EinsteinPromptTemplateGenerationsInput();
        executeTemplateInput.additionalConfig = new ConnectApi.EinsteinLlmAdditionalConfigInput();
        executeTemplateInput.additionalConfig.applicationName = 'PromptBuilderPreview';
        executeTemplateInput.isPreview = false;
        executeTemplateInput.inputParams = inputParams;

        // Call the service
        ConnectApi.EinsteinPromptTemplateGenerationsRepresentation generationsOutput = ConnectApi.EinsteinLLM.generateMessagesForPromptTemplate(
            'Generate_Social_Media_Posts',
            executeTemplateInput
        );
        ConnectApi.EinsteinLLMGenerationItemOutput response = generationsOutput.generations[0];
        return response.text;
    }
}
```

## Methods
### `generateSocialMediaPosts(experienceSessionId)`

`AURAENABLED`

#### Signature
```apex
public static String generateSocialMediaPosts(String experienceSessionId)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| experienceSessionId | String |  |

#### Return Type
**String**