![Profile Image](profileImg.jpg)

I'm Côme Plantin-Carrenard, a 24 000-year-old human with a master in Electronics and Computer Science. These days I mostly write Linux desktop tools in C, on Arch with Hyprland.

## tapebox

[tapebox](https://github.com/comus3/tapebox) is what I'm working on right now. It records your meetings and calls on Linux, transcribes them on your own machine and tells you who said what. Then it packs the audio and the transcript into a single HTML file you can send to everyone who was there (or wasn't).

[![the page tapebox makes from a recording: it plays, the transcript line lights up, a click on a later line jumps to it](https://raw.githubusercontent.com/comus3/tapebox/main/docs/share.gif)](https://comus3.github.io/tapebox/demo/)

They open the file in any browser (phones too), click a line and hear that moment of the call. It plays offline, there's no app or account to set up, and an hour of meeting is about 17 MB, so it goes through mail or Slack.

I made it because I wanted to record my own meetings without sending the audio to some cloud. It works with Discord, Google Meet and anything else that uses a mic. The transcription is whisper.cpp, on the GPU if you have one.

```
tapebox start              # records your mic + the call
tapebox stop
tapebox transcribe REC     # local Whisper, tells the voices apart
tapebox share REC          # one HTML file to send around
```

There are packages for Arch, Ubuntu 24.04+ and Debian 13.

- [Try a page it made](https://comus3.github.io/tapebox/demo/) (opens in your browser, nothing to install)
- [Install it](https://comus3.github.io/tapebox/install/)
- [Website](https://comus3.github.io/tapebox/) and [source](https://github.com/comus3/tapebox)

If you try it and something breaks on your setup, open an issue. And if you like it, a star helps other people find it.

## Other things I use every day

- [cutroom](https://github.com/comus3/cutroom): a video toolbox for the terminal, for cutting film to music and breaking pictures the way real codecs break them.
- [presencelock](https://github.com/comus3/presencelock): locks your session when nobody is at the desk. The webcam only looks for a face once you stop typing.
- [keystick](https://github.com/comus3/keystick): turns the analog keys of a Keychron K10 HE into a virtual Xbox controller, so W A S D steer and brake as far down as you press them.
- [hyprtools](https://github.com/comus3/hyprtools) and [notifytools](https://github.com/comus3/notifytools): small Hyprland and notification helpers.

They're all written in C and they install from [my signed pacman repo](https://github.com/comus3/arch-repo).

## From the archive

- [A Real Hello World](https://github.com/comus3/A_real_hello_world): a unique perspective on the traditional "Hello World".
- [Time based DataBase](https://github.com/comus3/Time_based_DB): a time based database I coded from scratch, with data retention and interpolation.

## Github Stats

![](https://komarev.com/ghpvc/?username=comus3&color=blue)

<a href="https://github.com/DenverCoder1/github-readme-streak-stats">
  <img height=160 align="center" src="https://github-readme-streak-stats-eight.vercel.app/?user=comus3&theme=dark&hide_border=false" alt="GitHub Streak" />
</a>

# LONG LIVE OPEN SOURCE
