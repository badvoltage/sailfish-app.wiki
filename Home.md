# Bad Voltage for SailfishOS

This is a [Bad Voltage](http://www.badvoltage.org) audio podcast client app for [SailfishOS](http://www.sailfishos.org).

This is the very first app I ever published, so there are some bugs for sure, if you found one, please [report](https://github.com/scharel/harbour-badvoltage/issues).

## Current Features
* Listing available Episodes from [RSS](http://www.badvoltage.org/feed/mp3/)
* View details of one particular episode
* Mark episodes as seen
* Stream episode from internet
* Download episode for offline listening
* Automatically switch to local file when download finished
* Continue episode playback from last position
* Cover actions to resume/pause playback and reload rss
* Shortcut to the [Bad Voltage Community Page](http://community.badvoltage.org/)

## Testing
If you want to test the app, you can either download the source code from [GitHub](https://github.com/scharel/harbour-badvoltage) and compile it using the [SailfishOS SDK](https://sailfishos.org/) or download an installable [rpm](https://www.dropbox.com/sh/72r4bpz0w4ej8n4/AACqje88PkvRXDHmfZAYASGGa/harbour-badvoltage-0.1-1.armv7hl.rpm) file.

If you don't own a [Jolla](http://www.jolla.com) phone, you can run the app in the emulator which is included in the SDK, just select MerSDK-SailfishOS-i486 as target.
To run it in the emulator, you have to install <code>qt5-qtdeclarative-import-xmllistmodel</code>: [howto](http://forum.jollausers.com/sailfish-developers/the-xmllistmodel-still-get-problem/msg953/#msg953).
(It seems the audio playback does not work in the emulator.)

## Screenshots
[Here](https://github.com/scharel/harbour-badvoltage/wiki/Screenshots) you can see how the app looks like