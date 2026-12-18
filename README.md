# Knowledge Network (phone app)

The built home-screen version of the Knowledge Network prototype. The notes inside `index.html` are encrypted (AES-GCM, key derived from a passphrase with PBKDF2), so the page shows nothing until the passphrase is entered. It is asked once per device and then remembered.

Entries you add or edit are saved on the device. Use **Library → Export backup** to save them as a file, and **Import backup** to restore them or move them to another device.

The source lives in the prototype project; this repository only holds the built files:
`index.html`, `manifest.webmanifest`, `sw.js` (offline cache) and the icons.
