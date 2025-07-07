# About

Let’s level-set with a few about slides …

|[![Setup Your Mac with SYM-Helper: About (04:33); Music: Bensound.com/royalty-free-music (License code: SL9XDAB28DEXQSON)](assets/about/screenshots/setup-your-mac-about-video.png)](https://player.vimeo.com/video/898117682#t=1m18s&end=5m51s "Setup Your Mac with SYM-Helper: About (04:33); Music: Bensound.com/royalty-free-music (License code: SL9XDAB28DEXQSON)")|
|---|
|**Setup Your Mac with SYM-Helper: About** (04:33); Music: Bensound.com/royalty-free-music (License code: SL9XDAB28DEXQSON)|

## swiftDialog


Bart Reardon has provided the Mac Admin community [swiftDialog](https://github.com/swiftDialog/swiftDialog/wiki), an open-source utility written in SwiftUI — which requires macOS Monterey 12, or later — that displays a popup dialog which can include content-rich messages for your end-users.

```
dialog --icon /Library/Application\ Support/Dialog/Dialog.app --title "About swiftDialog" --message "**An open source admin utility app for macOS 12+**  \n\nWritten in SwiftUI, swiftDialog displays the content to your users in a modern UI with support for markdown, images, videos and much more …  \n\n\![Sun](https://pngimg.com/uploads/sun/sun_PNG13449.png)\![Moon](https://cdn-icons-png.flaticon.com/256/4445/4445942.png)" --height 500 --infotext
```
![Screenshot 2025-05-25 at 6 08 14 AM](assets/about/screenshots/swiftdialog-example-screenshot.png)

While Bart is fond of saying that swfitDialog itself has “[no brains](https://youtu.be/OcMB_9w3Q5Q?si=mvvGRXv0p1DrxX0l&t=221),” swiftDialog can return various values from user input, on which your script can act and continue processing.

The project is available on [GitHub](https://github.com/swiftDialog/swiftDialog/wiki), and Bart has an extensive Wiki with detailed examples.

- [swiftDialog - An Introduction and What’s New in Version 2 - Bart Reardon (X World 2023)](https://www.youtube.com/watch?v=JeJ-5mKaTpU)
- [MDOYVR](https://bartreardon.github.io/2024/06/21/mdoyvr.html)

Additionally, there’s built-in help when you need a quick answer:

```
dialog --help title

   -t,  --title <text>

	Set the Dialog title

        Text beyond the length of the title area will get truncated
        Default Title is "An Important Message"
        Use keyword "none" to disable the title area entirely
```

## Setup Your Mac


Setup Your Mac is a [3,000 plus line Bash script](https://github.com/setup-your-mac/Setup-Your-Mac/blob/main/Setup-Your-Mac-via-Dialog.bash) which was originally inspired by [Adam’s code](https://github.com/acodega/dialog-scripts/blob/main/MDMAppsDeploy.sh) and then [James’ code](https://github.com/smithjw/swiftEnrolment), on which it still relies.

Some recent heavy-lifting has been provided by Bart himself, for which I’m personally grateful.

While we prompt users to initiate Setup Your Mac via Self Service, you can have Setup Your Mac execute automatically immediately after enrollment via a [PreStage Enrollment package](https://techitout.xyz/2023/05/09/automated-device-enrollment-and-setup-your-mac-version-1-10-0/) (and thanks to Andrew Clark for documenting his approach for using Setup Your Mac with Jamf Pro [`enrollmentComplete`](https://macadmin.drtaru.xyz/setup-your-mac-using-enrollmentcomplete/) trigger.)

Users are presented with an estimated duration of the entire process — based on their current Internet connection and users can see detailed information on the progress of application installations, including if there are any failures.

|[![Setup Your Mac (1.14.0) screencast (01:51; no audio; edited for time)](https://i.vimeocdn.com/video/1792983382-e1efcb5a41304466b14f8278e32319d08e92059c80093872c574e8f5172e1176-d?mw=1100&mh=620)](https://vimeo.com/909473114 "Setup Your Mac (1.14.0) screencast (01:51; no audio; edited for time)")|
|---|
|Setup Your Mac (1.14.0) screencast (01:51; no audio; edited for time)|


<summary>

### Test-drive

</summary>

If you'd like to immediately test-drive SYM, the following one-liner will download a time-stamped copy of the latest release of `Setup-Your-Mac.bash` and execute it with elevated privileges:

```
timestamp=$( date '+%Y-%m-%d-%H%M%S' ) ; curl -o ~/Downloads/Setup-Your-Mac-via-Dialog-$timestamp.bash https://raw.githubusercontent.com/setup-your-mac/Setup-Your-Mac/main/Setup-Your-Mac-via-Dialog.bash ; sudo bash ~/Downloads/Setup-Your-Mac-via-Dialog-$timestamp.bash
```



## SYM-Helper


![SYM-Helper](assets/sym-helper/SYM-Helper-1.2.0-Hero.png)

[Leslie Helou](https://github.com/BIG-RAT) has outdone himself yet again with SYM-Helper.

[SYM-Helper](https://github.com/setup-your-mac/SYM-Helper/releases) a standalone macOS app which makes the always tedious work of building your custom policyJSON an absolute delight!

SYM-Helper makes it a breeze to customize which fields initially display, so you can prompt your users for the exact information dictated by your business requirements.

But Leslie didn’t stop there: Many variables — but not all — can be modified or toggled in SYM-Helper.

</p>
