# Privacy Policy — Bark (Community) for TerraMaster TOS 7

Last updated: 2026-12-31
Publisher: LFY (community packaging, unofficial)
Contact: 2160763843a@gmail.com
Upstream project: https://github.com/Finb/Bark (MIT License)

This package is an unofficial community packaging of the open-source Bark
server. It runs entirely on your own TerraMaster NAS. The publisher (LFY)
does not operate any server for this app and does not collect, receive, or
have access to any of your data.

## What data the app stores, and where

- Device registration keys (the mapping between your Bark device key and
  your iOS device token) are stored in an embedded BoltDB database in the
  app's data directory on your NAS:
  `DockerAppData/lfy-bark/data`.
- Notification content is processed to forward the push. Note: the
  upstream server writes an access log line for each request containing the
  request URL and body (which can include device keys, device tokens, and
  notification text). In this package the container log driver is set to
  `none`, so those log lines are discarded and never written to disk.

## Retention period

Data is retained only on your NAS, for as long as you keep the app and its
data directory. There is no cloud copy held by the publisher. Deleting the
app together with its data directory permanently deletes all stored data.

## Third-party API usage (disclosure)

To deliver push notifications to the Bark iOS app, the server calls Apple
Push Notification service (APNs):

- Endpoints: `api.push.apple.com` (production) over HTTPS (HTTP/2, port 443).
- Data sent: the iOS/watchOS device token and the notification payload
  you submitted (title, subtitle, body, and optional parameters such as
  URL, group, badge, icon/image URL, copy text, and custom parameters).
  If you use Bark's end-to-end encryption, only the ciphertext is sent and
  Apple cannot decrypt the notification content.
- Destination/region: Apple Inc. servers (global infrastructure; Apple
  determines the region). Apple's privacy policy applies to that transfer:
  https://www.apple.com/legal/privacy/

No other third-party APIs are called. The app makes no analytics,
telemetry, or update-check requests. Apart from APNs delivery, the server
works fully offline on your local network.

## User rights: access, correction, deletion

Because all data lives on your own NAS under your control:

- Access: the stored data is in `DockerAppData/lfy-bark/data` on your NAS;
  device keys you created are visible in the Bark iOS app.
- Correction: re-registering a device in the Bark iOS app updates its key
  mapping; there is no separate profile to correct.
- Deletion: delete the app and its data directory
  (`DockerAppData/lfy-bark/data`) to erase all stored device keys. Note
  that resetting a device key in the Bark iOS app creates a new key but
  does not remove the old key mapping on the server; deleting the data
  directory is the complete deletion channel.
- Questions or requests: 2160763843a@gmail.com. Since the publisher holds
  no copy of your data, deletion on your NAS is complete and immediate.

## Security measures

- The container runs as a non-root user (1000:1000), without privileged
  mode or host networking.
- The server listens on your local network only (port 18088); do not expose
  it directly to the internet. If remote access is needed, put it behind a
  reverse proxy with HTTPS and authentication.
- Device keys act as bearer credentials: anyone who knows a device key can
  send notifications to that device. Treat keys like passwords, and reset a
  key in the iOS app if it may have leaked.
- Logs: the upstream server's access log includes request URLs and bodies
  (device keys, device tokens, notification text) and has no off switch.
  This package therefore sets the container log driver to `none`, so no
  request logs are written to disk at all.

## Changes

Material changes to this policy will be published in this repository
(https://github.com/2160763843a-cpu/lfy-bark-tos7) with an updated date.
