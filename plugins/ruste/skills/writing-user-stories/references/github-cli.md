# Publish a GitHub issue with the CLI

Set `REPO` to `OWNER/REPO` and `BODY_FILE` to the path of a UTF-8 Markdown file. Use `--body-file` to preserve line breaks and keep Gherkin backticks out of shell quoting.

## Create

Set `TITLE` to the activity title. Put the complete issue body in the file, following the repository's template. [Create the issue](https://cli.github.com/manual/gh_issue_create) and use the issue number from the returned URL for verification.

```sh
gh issue create --repo "$REPO" --title "$TITLE" --body-file "$BODY_FILE"
```

## Read and verify

Set `NUMBER` to the issue number. [Read the issue](https://cli.github.com/manual/gh_issue_view) before editing and after either a create or an update.

```sh
gh issue view "$NUMBER" --repo "$REPO" --json title,body,updatedAt
```

## Update

[Editing the body](https://cli.github.com/manual/gh_issue_edit) replaces it in full. Start from the current body, preserve unrelated sections and template comments, and write the merged Markdown to the file. Recheck `updatedAt` before saving and reconcile any intervening changes.

```sh
gh issue edit "$NUMBER" --repo "$REPO" --body-file "$BODY_FILE"
```

Include `--title "$TITLE"` only when changing the title. For a title-only edit, omit `--body-file`.
