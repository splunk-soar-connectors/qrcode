# Breaking Changes
* The QR Code connector now requires Python 3.13 and Splunk SOAR 7.0.0 or later. Python 3.9-only installations must continue using the previous connector version.
* The updated QR decoder can change `decode qr code` results for the same image. In tests, one rotated QR image that previously returned a URL now returns an empty `output` on a successful action. Other images that previously returned an empty `output` now return a decoded payload. Review playbooks that rely on a nonempty result.

# Features

# Bug Fixes
