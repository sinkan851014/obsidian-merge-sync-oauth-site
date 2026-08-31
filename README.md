# Obsidian Merge Sync technical reference

Public technical documentation for an Obsidian–Google Drive software integration. The site explains the client-side architecture, Google OAuth 2.0 `drive.file` boundary, three-way reconciliation model, operational diagnostics, privacy policy, and terms.

The integration reconciles local Markdown vaults through an app-managed Google Drive folder. It maintains a common baseline so local and remote changes can be classified before upload, download, or conflict handling.

This repository contains documentation only. It contains no Vault data, OAuth client secret, refresh token, access token, or connection code.
