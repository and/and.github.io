---
layout: post
title: "Battery Alert app for Android"
date: 2026-10-09 00:30:00 +0530
categories: [utilities]
permalink: /utilities/battery-alert/
excerpt: "A free Android app for people who forget to charge. It sounds an alarm when your battery runs low, and again when it has charged enough. How to install it and set it up."
---

Battery Alert is for people who forget to charge. It sounds an alarm when your phone's
battery drops to a level you choose, and the alarm keeps going until you plug in, so you
can't miss it the way you miss a notification. It can also ring when the phone has charged
enough, and it stays quiet while you sleep. This is a short manual for using it, updated
for version 1.8.0.

<style>
  .toc-and-phone { display: flex; gap: 2rem; align-items: center; }
  .toc-and-phone > div { flex: 1; min-width: 0; }
  .toc-and-phone .phone { text-align: center; }
  .toc-and-phone img { max-width: 80%; height: auto; }
  @media (max-width: 600px) { .toc-and-phone { flex-direction: column; align-items: stretch; } }
</style>

<div class="toc-and-phone" markdown="1">
<div markdown="1">
**Contents**

* Contents
{:toc}
</div>
<div class="phone" markdown="1">
![The Battery Alert home screen in the dark theme: 100% and "Fully charged" on the left with a Snooze all button above, switches for Full charge alarm, Low battery and Quiet hours below, and a tall yellow battery on the right with an orange handle at 20%]({{ "/assets/images/battery-alert-v1-8-0.png" | relative_url }})
</div>
</div>

## Install

1. On your phone, download `BatteryAlert-vX.Y.Z.apk` from the
   [latest release](https://github.com/and/battery/releases/latest).
2. Open it. If Android asks, allow your browser to install apps, then tap **Install**.
3. Open **Battery Alert**.

It isn't on the Play Store yet, which is why you install it this way. There's no account
to create. It needs Android 7 or newer.

## Set it up the first time

The first time you open the app, it walks you through a few short steps:

1. **When should it ring?** Drag the orange handle to your low battery level.
2. **Ring when charged too?** Turn on the charge alarm, or skip it.
3. **When do you sleep?** Drag the two handles to set your quiet hours.
4. **Allow notifications.** They tell you why the phone is ringing.
5. **Keep it running.** Turn off battery optimisation for the app. Without this, Android
   may stop the monitoring during calls or music.

You can change all of it later. On a Nothing phone there's one more step, and the app asks
for it: set **Battery use** to **Unrestricted**.

## The home screen

Everything is on one screen. The tall bar on the right is your battery, filled to the
current level. The big number on the left is the same level, with an estimate of how long
it should last underneath. The estimate is a guess, and changes with how you use your
phone.

The colour tells you what's going on: blue on battery, orange when it's low and yellow
while charging. The app follows your phone's light or dark theme.

## Set the low battery alarm

Drag the orange handle on the battery, anywhere from 5% to 50%. When the battery drops to
that level, the alarm sounds until you plug in. The **Low battery** switch turns the alarm
on and off, and **Play** lets you hear it.

When it rings, tap **Snooze 5 min** if you need a few minutes to find a charger, or pick a
longer snooze, up to an hour. You can do this from the lock screen and from the
notification too.

If you switch the low battery alarm off, it turns itself back on once the charge passes
50%, so you can't forget it off. You can change this in Settings.

## Get told when it's charged

Turn on **Full charge alarm**, then drag the yellow handle to the level where it should
ring, from 60% to 100%. When the battery reaches that level with the charger still
connected, the alarm sounds. Stop it by tapping **Dismiss**, by snoozing it, or by
unplugging the charger.

## Quiet hours

Nobody wants an alarm at 3 a.m. Between the **Quiet hours** (22:00 to 07:00 to begin
with), the app stays silent. Tap either time to change it, or use the switch to turn quiet
hours off.

- A low battery waits until quiet hours end, then rings if the battery is still low.
- The charge alarm shows a silent notification instead of ringing.

## Snooze everything

Tap **Snooze all** to silence every alarm for a while, from 15 minutes to 24 hours. The
screen shows when alarms come back. You can add more time, or tap **Resume now**.

## It follows your ringer

The alarm respects how your phone is set. On normal it rings at the alarm volume. On
vibrate it only vibrates. On silent it stays silent.

## Settings

Tap the gear at the top right for a few extra options:

- **Turn low battery alarm back on** once the charge passes 50%.
- A warning when about 2 hours of battery are left.
- **Show alarm on lock screen**, full screen when the phone is locked.
- **Unrestricted battery use**, in case Android stops the app in the background.

## It keeps running

While an alarm is switched on, a Battery Alert notification stays in the shade with a
small battery icon in the status bar, so you can see at a glance that it's running.
Monitoring keeps going when you close the app, and starts again by itself after you
restart the phone or update the app.

## Update

Each new version is on the [releases page](https://github.com/and/battery/releases).
Download the new APK and install it over the old one; your settings stay. The version
you're running is at the top right of the home screen, next to the gear.

If you're on 1.4.1 or older, uninstall first. Version 1.5.0 changed the app's signing key, so
Android refuses to install over older versions ("App not installed").

## Privacy

The app collects nothing. It has no account, no ads and no tracking, and it doesn't use the
internet.

## Get it

[Download Battery Alert](https://github.com/and/battery/releases/latest). It's free, and
[the source is on GitHub](https://github.com/and/battery). There's more on
[the app's website](https://and.github.io/battery/).
