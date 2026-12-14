# Publish a GitHub issue with MCP

Use the [GitHub MCP issue tools](https://github.com/github/github-mcp-server#issues) with the repository's `owner` and `repo`. Pass the Markdown body as a single string with real line breaks.

## Create

Call `issue_write` with `method: "create"`, the activity `title` and the complete `body`. Use the returned issue number for verification.

## Update

Read the issue with `issue_read`, `method: "get"` and the numeric `issue_number`. Merge the requested changes into the current body, preserving other sections and template comments. Recheck the latest body before saving.

Call `issue_write` with `method: "update"` and the same `issue_number`. Include only the fields being changed. Sending `body` replaces the entire issue body, so supply the complete merged Markdown.

After either operation, verify the saved title and body with `issue_read` and `method: "get"`.
