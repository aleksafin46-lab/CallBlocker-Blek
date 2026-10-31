# BlackCall

A minimal Android call-screening app: allow calls from saved contacts and reject calls from numbers that are not in the phone book.

- No ads, analytics, tracking SDKs, or network permission.
- Dark interface.
- Contact matching is performed locally on the device.
- Android 10 (API 29) or newer.

## Build

1. Open this folder in Android Studio.
2. Let Gradle sync.
3. Connect an Android phone (or use an emulator with telephony support).
4. Run the `app` configuration.

## First launch

1. Grant the Contacts permission.
2. Tap **Enable call filtering**.
3. Select **BlackCall** in Android's call-screening role dialog.

Android controls the call-screening role. The app cannot silently grant itself this role.

## Behaviour

- A number found in the device Contacts database is allowed.
- A number not found in Contacts, including a hidden/unknown caller ID, is rejected.
- The app does not block outgoing calls.
- Emergency calls and Android/system-managed call behaviour remain under Android's control.

## Permissions

`READ_CONTACTS` is used only to check whether an incoming number exists in the phone book. The app does not request internet access.

## GitHub

Create a new repository on GitHub, then upload the contents of this folder. Do not upload `local.properties`, signing keys, or generated build folders.
