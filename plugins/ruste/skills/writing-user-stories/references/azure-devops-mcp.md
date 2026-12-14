# Publish with Azure DevOps MCP

Use `wit_work_item_write`. In the examples, replace the sample values with the story content. `<criteria>` stands for the entire Markdown string from the first AC heading through the last closing fence, with real line breaks.

## Create

Use `action: "create"` with the project, `workItemType: "User Story"` and these `fields`. Set `format` on the acceptance criteria entry itself.

```json
[
  {"name": "System.Title", "value": "<title>"},
  {"name": "System.Description", "value": "<narrative>"},
  {"name": "Microsoft.VSTS.Common.AcceptanceCriteria", "value": "<criteria>", "format": "Markdown"}
]
```

## Update

Read the story with `wit_work_item` and `action: "get"`. Use `action: "update"` with the item ID and these `updates`. Replace `12` with the numeric `rev` from the read. The [single-item update](https://github.com/microsoft/azure-devops-mcp/blob/main/docs/EXAMPLES.md#use-markdown-for-work-item-fields) takes JSON Patch operations, so set the format in the same patch as the content.

```json
[
  {"op": "test", "path": "/rev", "value": 12},
  {"op": "add", "path": "/fields/Microsoft.VSTS.Common.AcceptanceCriteria", "value": "<criteria>"},
  {"op": "add", "path": "/multilineFieldsFormat/Microsoft.VSTS.Common.AcceptanceCriteria", "value": "Markdown"}
]
```

Use `wit_work_item` with `action: "get"` and the saved ID to verify the result.
