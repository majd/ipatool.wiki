## Frequently asked questions

### Why am I being prompted for a 2FA code?

Two-factor authentication is an extra layer of security for your Apple Account designed to ensure that you’re the only one who can access your account — even if someone knows your password.

If you have enabled two-factor authentication for your Apple Account, you will need to provide a 2FA code when authenticating using ipatool. You can follow [the guide provided by Apple](https://support.apple.com/en-us/HT204974) for obtaining a 2FA code on your iOS or macOS device.

You can also obtain a 2FA code from an Apple device already logged in to your Apple Account. Open your Apple Account settings then navigate to Sign In & Security. Click on Two-Factor Authentication, and then click Get Verification Code.

<img src="https://private-user-images.githubusercontent.com/22610/417367078-aa59f819-2e65-4e65-af43-bba30db42368.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDkzOTEwMzgsIm5iZiI6MTc0OTM5MDczOCwicGF0aCI6Ii8yMjYxMC80MTczNjcwNzgtYWE1OWY4MTktMmU2NS00ZTY1LWFmNDMtYmJhMzBkYjQyMzY4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA2MDglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNjA4VDEzNTIxOFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPThhODIwMzg5NGQ3NWY0NWEzNTQ2MTZmM2U2Njc0ZWU1ZThhNTRmOTUyMjQ1Y2Q0Y2IzMmI3ZGE3ZjVjM2I1NjgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.QWJAwh2hxhx83d4RM6bgzeAcbp3yjAKMwmz2zvnH3sw" width="720">

### Are my Apple Account credentials stored safely?

The tool does not store your credentials on any remote server and only communicates with Apple servers directly. Feel free to go through the source code.

### Will my Apple Account get flagged for using this tool?

Maybe, but probably not. While this tool communicates with iTunes and the App Store directly, mimicking the behavior of iTunes running on macOS, I cannot guarantee its safety. I recommend using a throwaway Apple Account. Use this tool at your own risk.

### Can I use this tool to download paid apps without paying for them?

No. This is is not a piracy tool; you can only download apps that you own. Essentially, your account must have a license for the app you are trying to download.

### Can I use this tool to sideload unsupported iOS apps on Apple Silicon Macs?

While it was previously possible to download ipa files using this tool and install them on Macs running on Apple Silicon, this is no longer the case as of recently. Apple stopped serving macOS compatible sinf data for the app package. You could, however, use this tool to get a copy of the iOS app and use a jailbroken iOS device to strip any codesigning requirements then codesign the app again using an adhoc signature to run on Apple Silicon.