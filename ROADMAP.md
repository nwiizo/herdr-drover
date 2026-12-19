# Reopen the right workspace without disturbing the original

When moving between terminals, an operator needs to check which directories,
splits and conversations will reappear before creating a destination.

## v0.2.0

Lead users from `list herdr` to a single `to-rex --dry-run` in long help.
Make `herdr-drover to-rex --version` work without contacting either server.
Verify with the native clients absent.

## Next

Identify panes with missing working directories or ambiguous resume IDs
in the preview. Test a partial failure with disposable layouts and preserve
the original workspace. Suggest a retry for only the missing pane.
