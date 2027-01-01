# Project Sentinel · Desktop and Android

[Project overview](https://github.com/scottrodger17/Project-Sentinel) · [Test evidence](https://github.com/scottrodger17/Project-Sentinel/blob/main/docs/TESTING.md)

## Identify a device once

Device links originally stayed in one browser. I added a shared register and verified that the desktop and Android app showed the same linked devices after an in-place update.

## Make the daily checks easier

I organised Android Build 204 and dashboard Build 205 R2 around three questions.

| View | Question |
|---|---|
| Home | What needs attention? |
| Devices | Which observations still need a name? |
| Alerts | Which records need review? |

Detailed diagnostics remain available under **More tools**. Separate refresh times help distinguish an updated report from an older hardware reading. If one request fails, its panel shows that the refresh is unconfirmed.

## How I tested it

The Android build passed 27 JVM tests. I tested the update in an emulator and checked device links on a physical phone. Synthetic browser tests covered partial refresh failures and logout. I also simulated dashboard deployment failures to verify rollback.

V8.2 remains in development.
