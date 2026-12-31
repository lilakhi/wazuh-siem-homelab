# How I troubleshot Filebeat authentication

## The problem

During my Wazuh setup, I was getting HTTP 401 errors from Filebeat. That is an authentication error: the server is responding, but it is not accepting the credentials. Filebeat needs to connect to the Wazuh indexer to send alert data.

I suspected that special characters in the password were being handled incorrectly when the password was passed through the configuration or command line. I do not have the original 401 output or complete before-and-after configuration saved here, so that explanation is based on my troubleshooting, not independent proof of the exact cause.

## What I tried

I worked through the issue from the command line, checking the manager container, Filebeat logs and connection to the indexer. My [saved command history](../01-Infrastructure/docker-command-history-redacted.txt) records the attempts:

- **173–252:** Checked containers and logs, ran Filebeat tests and checked the indexer and keystore.
- **253–368:** Copied and edited `/etc/filebeat/filebeat.yml`, checked file ownership and permissions, and ran more output tests.
- **379–391:** Tested authentication with password overrides, inspected the configuration and added `ES_PASS` to the Filebeat keystore. The plaintext passwords at 382, 386 and 390 have been removed. At 391 I tried using the `${ES_PASS}` reference rather than writing the password into the command.
- **405–471:** Continued editing the configuration and Compose file, worked on keystore and file permissions, inspected alert logs, and recreated the manager during troubleshooting.

A keystore is a place for Filebeat to store sensitive values and look them up by name. I worked on passing the password through the ES_PASS reference in the configuration rather than typing the password directly. I still need to check and save the current configuration and how the keystore is mounted. Not every command in the history worked.

## How I checked the fix

From the Compose directory:

```bash
docker compose exec -T wazuh.manager filebeat test output
docker compose exec -T wazuh.manager filebeat keystore list
```

The [output test](filebeat-output-test.txt) shows that Filebeat resolved the indexer's name, connected, completed the TLS 1.2 handshake, verified the server certificate and got a response. The [keystore listing](filebeat-keystore-keys.txt) shows ES_PASS exists.

That tells me the connection worked at the time of the test. It does not by itself prove that every alert is reaching the indexer or that the password settings will survive another container recreation.

## What I still need to do

- Rotate the old password if it's still active and review whether it appeared in previous Git commits.
- Check where the current Filebeat configuration gets its password, and keep all secrets out of Git.
- Check the Compose mounts, back up the settings privately and test whether they survive recreation.
- Generate an authorized lab test event, check for the same alert in `alerts.json` and the dashboard, and save the cleaned-up evidence.

The old command history is documentation, not a script to rerun.
