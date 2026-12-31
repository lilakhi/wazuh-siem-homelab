# How I save and share lab evidence

I want the repo to show my work without giving away passwords or other private details. I keep the original files privately and only publish cleaned-up copies.

## Before adding evidence

1. Write down the date, time and timezone (if known), computer name, command, why I ran it and what happened.
2. Keep mistakes, errors and warnings. They are part of troubleshooting.
3. Remove passwords, tokens, keys, private certificates, unnecessary private IPs, machine identifiers and personal information. Never use real patient data.
4. Do not publish raw terminal or PowerShell history, full environment dumps, `.env` files, `client.keys`, keystore contents, unreviewed Compose configuration or sensitive database backups.
5. Check screenshots for private IPs, usernames, passwords or personal information before posting them.
6. Update the [evidence index](EVIDENCE-INDEX.md) and [project status](PROJECT-STATUS.md). Separate what I saw from what I remember or plan to do.
7. Review staged Git changes with `git diff --cached` and a secret scanner. If a password was committed, change it and deal with the older Git history too. Deleting it from the latest version is not enough.

## What was removed from these saved files

- Eleven DC01/SEC01 outputs and four WS01 outputs were cleaned up for this repo. Statuses, relevant ports, log times and warnings were kept.
- Private addresses are labeled `[DC01-IP]`, `[SEC01-IP]`, `[WS01-IP]` and `[INDEXER_CONTAINER_IP]`. Container IDs are labeled `[CONTAINER_ID]`. Loopback addresses and all-interface bindings are kept so the network behavior is understandable.
- Three appearances of a plaintext password in my filtered command history were replaced with `[REDACTED_CREDENTIAL]`. The order, command numbers and mistakes were kept.
- The archive does not contain actual agent enrollment keys, keystore files, private certificates, config backups or patient records.
- The lab computer names and agent IDs are kept so I can match the evidence across files.

Cleaning up the documentation does not prove the live lab is secure. I still need to check the actual settings and review the files before posting them publicly.
