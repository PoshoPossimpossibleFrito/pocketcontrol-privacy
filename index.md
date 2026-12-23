---
layout: default
---
# PocketControl Privacy Policy

**Effective date:** December 23, 2026
**Applies to:** PocketControl 0.5.0 and 0.5.1 for Android and Windows
**Publisher:** PoshO'Knights
**Contact:** [mrposhofrito@gmail.com](mailto:mrposhofrito@gmail.com)

This privacy policy explains what information the PocketControl apps handle, where that
information goes, and the choices you have. It covers the PocketControl Android app and the
PocketControl Windows app.

## Summary

- PocketControl lets you control your own Windows PC from your Android phone over your local
  network, such as your home Wi-Fi.
- PocketControl has **no accounts, no advertising, no developer-operated analytics and no
  developer cloud servers**. The publisher does not receive the information described in this
  policy.
- Your phone and your PC talk to each other directly, over an encrypted connection.
- Some third-party components built into the apps send their own data to their providers.
  - **Android:** Google ML Kit, used to scan pairing QR codes, sends diagnostic and usage data to
    Google.
  - **Windows:** Microsoft Edge WebView2, which displays the PC app's window, may send diagnostic
    data to Microsoft.
- These third-party transfers are described in "Third-party components" below.

## 1. What PocketControl does

PocketControl turns an Android phone into a remote control for a Windows PC.
- **What you can control:** the PC's volume, mouse pointer and clicks, keyboard input, media
  playback and a set of keyboard shortcuts.
- **How the two apps work:** the Windows app runs on your PC and accepts connections only from
  phones you have approved. The Android app connects to it over your local network.

## 2. Information exchanged between your phone and your PC

When you use PocketControl, the following information travels **directly between your phone and
your PC on your local network**. It is not sent to the publisher or to any server operated by the
publisher.

| Information | Sent from | Purpose |
|---|---|---|
| Phone name (the phone's brand and model, for example "samsung SM-A256E") | Phone -> PC | Shown in the PC's list of trusted phones so you can recognise each phone. |
| Pairing information: a one-time 6-digit code or QR challenge; then a device ID and a long, random device secret | Phone <-> PC | Lets you approve a phone once and lets it reconnect later without pairing again. |
| Session tokens | PC -> Phone | Authenticate the current connection. They are temporary. |
| Remote-control commands: pointer movements, clicks, scrolling, typed text, Enter/Backspace, volume changes, media actions and shortcuts | Phone -> PC | Carry out the actions you request. Typed text is delivered to the window that is active on your PC. |
| PC name (the Windows computer name) and a PC identifier | PC -> Phone | Show which PC you are connected to and recognise it later. |
| Volume level and mute state | PC -> Phone | Keep the phone's volume controls in sync. |
| Now-playing information: title, artist, the app playing the media, and playback status | PC -> Phone | Show what is playing on the PC, when a media app on the PC shares this with Windows. |
| Network addresses (IP address and port) | Phone <-> PC | Required for the two devices to connect on your network. |

PocketControl does not save the remote-control commands or the text you type. It does not save
the volume or now-playing information either. It does not write them to log files.

## 3. How the connection is protected

- **Encryption:** all communication between the phone and the PC uses an encrypted TLS
  connection.
- **Certificate pinning:** when you pair, the phone records the PC's certificate fingerprint. From
  then on it connects only to a PC that holds that same certificate. If the PC's identity changes,
  the phone warns you and asks you to pair again.
- **Approval:** a phone must be approved on the PC before it can control anything.
- **Local network only:**
  - The Windows app accepts connections only from devices on the PC's local network (its
    Ethernet or Wi-Fi subnets). It ignores connections from other networks, including VPNs.
  - It listens only while **Phone access** is turned on. Phone access is off when the app is
    first installed.
- **Your network:** PocketControl does not use the internet to connect your phone and your PC.
  Anyone who controls your local network can see that the two devices are communicating, but
  cannot read the encrypted content.

## 4. Information stored on your devices

All the information below is stored **only on your own devices**. It stays there until you remove
it (see section 7) or uninstall the app (see section 8).

**On your Android phone**, in Android's secure storage, which is protected by the Android
Keystore:
- **Each PC you have paired with:** its name, network address, port, identifier and certificate
  fingerprint; the device ID and device secret this phone uses to sign in to it; and the date of
  pairing.
- **Your app preferences:** for example trackpad settings, haptic feedback, quick commands and
  whether diagnostics are shown.

**On your Windows PC**, in the app's data folder (for the standard installer:
`%APPDATA%\dev.pocketcontrol.desktop`):
- **Each phone you have approved:** its name, device ID, a **one-way hash** of its device secret
  (the secret itself is never stored on the PC), the date it was paired and the date it was last
  seen.
- **The PC's own TLS identity:** a private key and certificate created on your PC and used to
  encrypt connections. They never leave the PC; phones receive only the public certificate's
  fingerprint.
- **Settings:** the port, the PC identifier and whether Phone access is on.
- **Window data:** Microsoft Edge WebView2 may keep its own local data for the PC app's window
  (for example, a cache).

**Activity log:** while it is running, the Windows app shows recent activity in its window, for
example connections, approvals and ignored connection attempts with their IP address. This log is
kept in memory only, is not written to disk and is cleared when the app closes. It never contains
typed text, device secrets or session tokens.

## 5. Camera

The Android app asks for camera permission only to scan the QR code shown by the PocketControl
Windows app during pairing. You can also pair by typing the PC's address and a 6-digit code
instead, without using the camera.
- **Where frames are processed:** camera frames are processed on your phone to find the QR code.
- **What the QR code contains:** only the information needed to pair: the PC's address, port,
  certificate fingerprint and a one-time pairing challenge.
- **What PocketControl does with frames:** it does not save, record or upload camera images or
  video.

QR scanning uses Google ML Kit's barcode scanning, which is built into the app; see section 6.

## 6. Third-party components

These components are part of the apps and handle data according to their providers' own privacy
practices, not this policy.

### Google ML Kit (Android)

The Android app uses Google ML Kit's on-device barcode scanning to read pairing QR codes.
According to Google's ML Kit data disclosure, ML Kit sends Google diagnostic and usage-analytics
data. It does this even though the scanning itself runs on the phone. This data includes:
- information about the device and the app (such as the package name and version);
- per-installation identifiers;
- performance metrics, API configuration, event types and error codes.

Google states that this data is encrypted in transit with HTTPS and is not transferred to third
parties. Google's disclosure does not list camera images or the content of scanned codes among
the data sent. PocketControl does not control this data, and the publisher does not receive it.
- [ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure)
- [Google Privacy Policy](https://policies.google.com/privacy)

### Google Play services (Android)

ML Kit relies on Google Play services on your phone, which Google provides under its own privacy
policy.

### Microsoft Edge WebView2 (Windows)

The Windows app displays its window with Microsoft Edge WebView2, a component of Windows. The
window's content is part of the app and is not loaded from the internet.
- **Diagnostic data:** Microsoft states that WebView2 may send diagnostic data to Microsoft. This
  includes required performance and reliability data and, depending on your Windows
  **Diagnostics & feedback** setting, optional diagnostic data. Crash reports may also be sent
  through Windows error reporting.
- **SmartScreen:** PocketControl turns off WebView2's Microsoft Defender SmartScreen checks for
  its window.

Microsoft handles this data under the Microsoft Privacy Statement.
- [WebView2 data and privacy](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy)
- [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)

### App stores and operating systems

Google Play, the Microsoft Store, Android and Windows may collect information about app
installation, updates and crashes under their own privacy policies. Through their developer
consoles, the publisher may see statistics they provide, such as install counts or crash reports.
The publisher does not use these to identify you.

## 7. Your controls

**On your phone:**
- **Forget a PC:** removes the PC's saved name, address, certificate fingerprint and device
  secret from the phone.
- **Camera permission:** you can withdraw it at any time in Android settings. Pairing by code
  still works.

**On your PC:**
- **Remove a trusted phone:** revokes that phone immediately. It disconnects and must be approved
  again to reconnect.
- **Reset PC identity:** replaces the PC's TLS identity with a new one, ends all connections
  and pending pairing requests, and requires every phone to scan the new QR code before it can
  reconnect. Trusted phones stay in the list until you remove them.
- **Phone access:** turn it off to stop the PC from accepting connections; the app then does not
  listen on your network at all.

Because the publisher holds none of the information described in sections 2 and 4, these
controls, together with uninstalling, give you full control over it. There is no account to
delete.

## 8. Deleting your data and uninstalling

**Android:** uninstalling the app deletes all its data from the phone, including the saved PCs,
device secrets and preferences.

**Windows, standard installer:**
- The uninstaller offers a **"Delete the application data"** option.
  - **If you select it:** the trusted phones, the PC's TLS identity and the settings are deleted.
  - **If you leave it unselected:** they are kept, so a later reinstall keeps your paired phones.
- You can also delete the data folder `%APPDATA%\dev.pocketcontrol.desktop` yourself after
  uninstalling.

**Windows, Microsoft Store version:**
- **What uninstalling removes:** Windows removes the app together with the data it stored in its
  own package location. There is no separate "Delete the application data" option.
- **Data from an earlier installation:** if you used the standard installer before installing
  the Store version, data created by that earlier installation can remain in
  `%APPDATA%\dev.pocketcontrol.desktop` after uninstalling. You can delete that folder yourself.

## 9. Android backups

PocketControl's saved PCs, device secrets and preferences are kept in Android secure storage. That
storage is **excluded from Android cloud backups and from device-to-device transfers**. As a
result:
- your pairing credentials are not copied to a backup or to a new phone;
- on a new phone, you pair with your PC again.

## 10. Children's privacy

PocketControl is a general-purpose utility that is not directed at children. It has no accounts
and does not ask for anyone's name, age, contact details or other personal information. The
publisher does not knowingly collect personal information from anyone, including children.
- Any information the apps handle stays on the user's own devices, except for the third-party
  data described in section 6.
- If you believe a child has provided personal information to the publisher, please contact us
  and we will help.

## 11. Changes to this policy

We may update this policy when PocketControl changes, for example when features are added or
the components it uses change. The updated policy will be published at this address with a new
effective date. If a change significantly affects how information is handled, we will also
mention it in the app's release notes.

## 12. Contact

For questions about this policy or PocketControl's handling of information, contact:

**PoshO'Knights**
Email: [mrposhofrito@gmail.com](mailto:mrposhofrito@gmail.com)

For data handled by Google or Microsoft (section 6), you can also contact them directly through
the privacy policies linked above.

