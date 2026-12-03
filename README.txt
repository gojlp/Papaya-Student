Papaya Jotter 0.738 release folder
========================
Upload the WHOLE folder to one place on the school web server (it must be https), for example https://papaya.yourschool.example/
  index.html            Papaya Jotter itself
  version.json          the version number Papaya checks to offer updates
  manifest.webmanifest  makes it installable as an app, and registers .notebook files
  sw.js                 makes it work offline
  icons/                app icons

Updating: replace the files with a newer release folder. Open copies show "A new version of Papaya is ready" within half an hour.
Shortcut for a window without browser bars:
  chrome.exe --app=https://papaya.yourschool.example/
or open the address in Chrome or Edge and choose Install Papaya Jotter from the address bar / menu.
