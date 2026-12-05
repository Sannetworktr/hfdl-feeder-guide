# HFDL Feeder Guide

## Connect, verify and claim

1. Sign in, then open the [HFDL setup guide](https://www.sannetwork.net/connect/hfdl?lang=en). Choose your decoder or local source and name the station.
2. Create a sending connection for that receiver and data type. Apply the generated setup locally and start the sender. Keep existing keys, UUIDs and feed destinations.
3. In **Member → Stations**, verify an accepted upload from that connection. If **Check data flow** is available, use it to find the matching station.
4. Open the claim form, save the location and equipment, then confirm the station and its last-received time under **Stations**.

Keep your existing destinations and decoder configuration. Do not replace a global Ultrafeeder UUID. The setup does not enable redistribution of a third party's data.

### Run the small uploader

Download [san-radio-feeder.py](https://www.sannetwork.net/san-radio-feeder.py); Python 3 only. It prompts for your sending key without echoing it. Your existing decoder must produce the normalized JSON contract below; the uploader does not decode IQ or automatically convert arbitrary decoder output.

```sh
python3 san-radio-feeder.py --service hfdl --input decoded-hfdl.json
```

The file must contain current real messages; frequency is in Hz and timestamps are Unix seconds. The uploader sends changed snapshots and retries without changing your other feeds.

Share authorized High Frequency Data Link observations.


## Send data

Endpoint `POST https://ingest.sannetwork.net/api/contribute/hfdl`

Content type `application/json`

Supply the key through the `X-Ingest-Key` request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

### Payload structure

The example below documents the shape only. Replace zero timestamps with current Unix seconds and use only real, authorized observations. Do not submit example records.

```json
{"now":0,"messages":[{"timestamp":0,"frequency":8927000,"protocol":"HFDL"}]}
```

The server accepts at most 100 recent messages in a JSON payload of up to 128 KiB. Do not submit messages your decoder flags as invalid.

Upload your own file after setting `SAN_INGEST_KEY` securely.

```bash
curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: application/json' \
  --data-binary '@hfdl.json' \
  'https://ingest.sannetwork.net/api/contribute/hfdl'
```

## Verify and troubleshoot

Check clock synchronization and the selected receiver profile. The current ingest validator accepts HFDL frequencies between 2 and 30 MHz. This is an input validation range.

A successful response includes `ok: true` and `stationId`. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.


Updated 5 December 2026. Setup UI changes preserve existing ingest endpoints, validation, consent, ownership and feed destinations. Examples are documentation only; never upload synthetic observations to the public network.
