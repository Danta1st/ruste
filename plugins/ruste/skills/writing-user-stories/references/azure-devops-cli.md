# Publish with Azure CLI

Use [`az devops invoke`](https://learn.microsoft.com/en-us/cli/azure/devops#az-devops-invoke) with the Azure DevOps extension. The `az boards work-item` field options cannot set the Markdown format.

Set `ORG` to the organization URL and `PROJECT` to the project name or ID. For an update, set `ID` to the work item ID and read the story with `az boards work-item show --org "$ORG" --id "$ID" -o json`.

## Prepare the patch

Build a UTF-8 JSON Patch file with a JSON serializer. Replace `<criteria>` with the complete Markdown string, preserving newlines and backticks. Start with these two operations.

```json
[
  {"op": "add", "path": "/fields/Microsoft.VSTS.Common.AcceptanceCriteria", "value": "<criteria>"},
  {"op": "add", "path": "/multilineFieldsFormat/Microsoft.VSTS.Common.AcceptanceCriteria", "value": "Markdown"}
]
```

- For [creation](https://learn.microsoft.com/en-us/rest/api/azure/devops/wit/work-items/create?view=azure-devops-rest-7.1), prepend `add` operations for `/fields/System.Title` and `/fields/System.Description`.
- For an [update](https://learn.microsoft.com/en-us/rest/api/azure/devops/wit/work-items/update?view=azure-devops-rest-7.1), prepend `{"op":"test","path":"/rev","value":12}`, replacing `12` with the numeric `rev` from the read.

## Send the patch

Set `PATCH_FILE` to the file path. Run only the command for the requested operation.

Create a User Story. Supply both route keys so the extension can resolve either `${type}` or `{id}` to the literal `$User Story` path segment.

```sh
az devops invoke --org "$ORG" --area wit --resource workitems \
  --route-parameters project="$PROJECT" type='User Story' id='$User Story' \
  --http-method POST --api-version 7.1 --media-type application/json-patch+json \
  --in-file "$PATCH_FILE" -o json
```

Update an existing story.

```sh
az devops invoke --org "$ORG" --area wit --resource workitems \
  --route-parameters project="$PROJECT" id="$ID" \
  --http-method PATCH --api-version 7.1 --media-type application/json-patch+json \
  --in-file "$PATCH_FILE" -o json
```

Verify with `az boards work-item show --org "$ORG" --id "$ID" -o json`, using the returned ID after creation.
