* [Enroll to the Apple developer program](https://developer.apple.com/programs/enroll/) `MACOS_DEVELOPER_USERNAME` is your e-Mail address
* [Create a new Certificate: Developer ID Application](https://developer.apple.com/account/resources/certificates/add) `MACOS_DEVELOPER_IDENTITY` is displayed on the top right.
* [Create a certificate signing request:](https://help.apple.com/developer-account/#/devbfa00fef7) `Certificate Assistant` is in the menu bar
* Export certificate as `.p12` and generate `base64 -i certificate.p12 > base64.txt` for `MACOS_DEVELOPER_CERTIFICATE_BASE64` to paste without trailing newline. Asks you to secure it with `MACOS_DEVELOPER_CERTIFICATE_PASSWORD`.
* [Create an app-specific password](https://support.apple.com/en-us/HT204397) `MACOS_DEVELOPER_PASSWORD`