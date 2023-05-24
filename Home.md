This document explains how to allow an automatic binding of template files with their corresponding Laboperator Workflow Schema and enable your editor to provide code completion, documentation on hover, and validation of the entire template.

## JSON schemas and settings

Language servers provide language-specific smarts for editing, validating and understanding JSON documents. VS Code supports all JSON draft versions from Draft 4 to JSON Schema Draft 2020-12 out of the box. Servers like [JSON Schema Store](https://www.schemastore.org/) provide schemas for most of the common JSON-based configuration files. However, custom schemas can also be used.

### [VS Code](https://code.visualstudio.com/)

Custom schemas can be associated directly with a schema file, the workspace settings, as well as the user settings.
VS Code does not have built-in support for YAML, so you will have to install an extension in order to enable comprehensive language support. The examples in this document assume you are using the [YAML Language Support by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml).

#### Mapping in template files

The association of a file to a JSON schema can be done in the file itself using the [`$schema` keyword](https://json-schema.org/understanding-json-schema/reference/schema.html?highlight=schema#schema). It declares which dialect of JSON Schema the schema was written for and applies to the entire document.

##### JSON

```json
{
  "$schema": "https://raw.githubusercontent.com/labforward/laboperator-workflow-schema/develop/dist/workflow-template-schema.json",
  "schema_version": "1.0.1",
  "info": {
    "version": "1.0.0",
    "uuid": "8fc60467-f93a-4d2c-b6f3-84ec6e053496",
    "title": "My Workflow Template"
  }
}
```

##### YAML

```yml
# yaml-language-server: \\$schema=https://raw.githubusercontent.com/labforward/laboperator-workflow-schema/develop/dist/workflow-template-schema.json
schema_version: '1.0.1'
info:
  version: '1.0.0'
  uuid: 8fc60467-f93a-4d2c-b6f3-84ec6e053496,
  title: My Workflow Template
```

You may want to configure a [snippet](https://code.visualstudio.com/docs/editor/userdefinedsnippets) for these repeating code patterns, in order to make use of IntelliSense suggestions.

<details>
<summary>snippet example</summary>

```json
"Laboperator Workflow Template schema": {
  "prefix": "$schema-laboperator",
  "body": [
    "# yaml-language-server: $schema=https://raw.githubusercontent.com/labforward/laboperator-workflow-schema/develop/dist/workflow-template-schema.json"
  ],
  "description": "Laboperator Workflow Template schema"
}
```

</details>

#### Mapping in User and Workspace Settings

[User Settings](https://code.visualstudio.com/docs/getstarted/settings) apply globally to any instance of VS Code you open. [Workspace settings](https://code.visualstudio.com/docs/getstarted/settings#_workspace-settings) are specific to a project and can be shared across developers on a project. The following example shows how to map both JSON and YAML files to the Workflow (Step) Template schema.

```json
"json.schemas": [
  {
    "fileMatch": ["/*.template.json", "/template.json"],
    "url": "https://raw.githubusercontent.com/labforward/laboperator-workflow-schema/develop/dist/workflow-template-schema.json"
  },
  {
    "fileMatch": ["/*.step-template.json", "/step-template.json"],
    "url": "https://raw.githubusercontent.com/labforward/laboperator-workflow-schema/develop/dist/workflow-step-template-schema.json"
  }
],
"yaml.schemas": {
  "https://raw.githubusercontent.com/labforward/laboperator-workflow-schema/develop/dist/workflow-template-schema.json": [
    "/*.template.yml",
    "/template.yml"
  ],
  "https://raw.githubusercontent.com/labforward/laboperator-workflow-schema/develop/dist/workflow-step-template-schema.json": [
    "/*.step-template.yml",
    "/step-template.yml"
  ]
}
```

You will find such a schema mapping applied in the [workspace settings](https://github.com/labforward/laboperator-workflow-schema/blob/develop/.vscode/settings.json) for this repository. Likewise, you can configure this for specific projects of your choice with your own glob patterns for matching files.

### JetBrains family

Long story short. `.json` and `.yml` files can be associated with any schema via GUI schema selector or in preferences/settings. The route in preferences is `Languages & Frameworks > Schemas and DTDs > JSON Schema Mappings`. These settings are project scoped.

[longer story](https://www.jetbrains.com/help/idea/json.html#ws_json_schema_add_custom).

###### Workflow template schema
```
https://raw.githubusercontent.com/labforward/laboperator-workflow-schema/develop/dist/workflow-template-schema.json
```
###### Workflow step template schema
```
https://raw.githubusercontent.com/labforward/laboperator-workflow-schema/develop/dist/workflow-step-template-schema.json
```








