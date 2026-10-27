This guide will help you learn how to use [TVHplayer](https://github.com/mfat/tvhplayer).  

## Overview

### What is TVHplayer?
TVHplayer is a user-friendly application designed for streaming and recording live TV content. It is a desktop client app for [Tvheadend](https://tvheadend.org/), a popular open-source TV streaming server.

> ⚠️ **TVHplayer does provide a built-in server, but no channels. You must set up your own tuner/iptv playlist to use this app. See below for more information.**

#### What is Tvheadend?
_[Tvheadend](https://tvheadend.org/) is a TV streaming server that enables you to watch and record live TV. In modern terminology, it allows you to "stream" live TV from a tuner to the network and watch television on your devices. It works by receiving TV signals from a tuner (such as an HDHomeRun or a USB DVB device) or an M3U playlist (for IPTV) and then streaming the channels to devices like TVHPlayer._

_For more details, refer to the [official Tvheadend documentation](https://tvheadend.org/). There are multiple ways to set up a Tvheadend server, including an easy setup using Docker._

### Who is TVHplayer for?
TVHplayer is for users who already have a working Tvheadend server and would like to watch/record live TV on PC.

## Features
- Stream live TV channels
- View the Electronic Program Guide (EPG)
- Schedule recordings
- Record locally on your computer
- User-friendly interface
- Free and open-source
- Cross-platform: TVHplayer works on Linux, macOS, and Windows

## Getting Started

### Installation
To install TVHplayer, download the app from the [official website](https://github.com/mfat/tvhplayer) or [Flathub](https://flathub.org/).

### Connecting to Tvheadend
To connect TVHplayer to your Tvheadend server:

1. Make sure both digest and plane authentication are enabled in your server.
2. Open TVHplayer and click the small cog icon above the channel list to add your server.
3. Enter the address and port number of your Tvheadend server (including `http://` or `https://`).
4. Enter your Tvheadend username and password.
5. Save the settings and test the connection.

## Using TVHplayer

### Streaming Live TV
Press the **Play** button or double-click a channel in the channel list to start watching.

### Viewing the Program Guide (EPG)
TVHPlayer has basic support for Electronic Program Guides (EPG). To view the program guide:
1. Right-click on the channel name.
2. Select **Show EPG**.

> **Note:** The EPG data must be provided by your Tvheadend server.

### Scheduling Recordings
- **Recording a live program using Tvheadend's DVR function:**
  1. Click the **Record** button below the player.
  2. Set the duration for the recording.
  3. The recording will be stored on the server.

- **Scheduling a recording from the EPG:**
  1. Right-click on the channel name.
  2. Select **Show EPG**.
  3. In the EPG window, press the **Record** button next to your desired show.

- **Recording live TV locally on your computer:**
  - Press the **Local Record** button (the downward arrow).

## Troubleshooting
If you encounter any issues while using TVHplayer, try the following steps:

- Ensure your Tvheadend server is running and accessible.
- Check your network connection.
- Verify that you have entered the correct IP address, port number, username, and password in the app settings.
- Restart the TVHplayer app and your device.

## Additional Resources
For more information and support, refer to the [official Tvheadend documentation](https://tvheadend.org/).

---
Thank you for using TVHplayer!