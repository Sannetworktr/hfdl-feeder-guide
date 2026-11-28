
HFDL Feeder Guide
Share authorized High Frequency Data Link observations.

Set up your station
Use an HF-capable receiving system and a compatible decoder such as dumphfdl. Confirm that the decoder is producing valid frames. Convert authorized fields to the normalized snapshot format with frequencies in hertz and timestamps in Unix seconds.
Sign in to SAN Network and open the member API Center. Create a key scoped to hfdl.
Send an initial batch of real observations using the endpoint below. Note the returned station ID and claim it in the member panel.
Check SAN Network coverage and stations. Refresh the page and select the matching feed.
Send data
Endpoint POST https://www.sannetwork.net/api/contribute/hfdl

Content type application/json

Supply the key through the X-Ingest-Key request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

Payload structure
The example below documents the shape only. Replace zero timestamps with current Unix seconds and use only real, authorized observations. Do not submit example records.

{"now":0,"messages":[{"timestamp":0,"frequency":8927000,"protocol":"HFDL"}]}
The server accepts at most 100 recent messages in a JSON payload of up to 128 KiB. Do not submit messages your decoder flags as invalid.

Upload your own file after setting SAN_INGEST_KEY securely.

curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: application/json' \
  --data-binary '@hfdl.json' \
  'https://www.sannetwork.net/api/contribute/hfdl'
Verify and troubleshoot
Check clock synchronization and the selected receiver profile. The current ingest validator accepts HFDL frequencies between 2 and 30 MHz. This is an input validation range.

A successful response includes ok: true and stationId. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.





