This page will run you through all the required programs and files you will need to record and split an FRC event livestream.

## General Setup
Make a folder somewhere for all these programs and the video files to go. This tutorial will call that folder `LivestreamRecordingKit`, so if you are asked to put a file in `LivestreamRecordingKit/splitter/`, put it in a folder called splitter, which is directly within the main folder. If you are asked to extract something to `LivestreamRecordingKit/livestreamer`, extract the contents of the zip file to a folder livestreamer.

## Java

### Ubuntu
`sudo apt install openjdk-9-jre`

### Windows
Get the latest version of java [here](https://java.com/en/download/)

## Livestreamer
One of the most important parts of this kit is Livestreamer, which is what allows you to record the livestream easily. As of writing this page has up to date information (updated 12-12-2017), but for the most up to date information see their [website](http://docs.livestreamer.io/install.html).

### On Ubuntu:
`sudo apt install livestreamer`

### Other Linux Distros:
See [here](http://docs.livestreamer.io/install.html#linux-and-bsd-packages)

### Windows:
Download the zip archive from [here](http://docs.livestreamer.io/install.html#windows-binaries)

Extract the files of the archive to `LivestreamRecordingKit/livestreamer`

## HandBrake

### On Ubuntu:
`sudo apt install handbrake`

### Windows:
Download the zip from [here](https://handbrake.fr/downloads2.php)

Make sure HandBrakeCLI.exe is in the same directory as splitter.jar

## VLC

### On Ubuntu:
`sudo apt install vlc`

### Windows:
Download VLC from [here](https://www.videolan.org/vlc/index.html)