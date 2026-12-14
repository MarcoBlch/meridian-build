---
title: "I Drove an Old Android Phone From My Server. WhatsApp's Sign Up Screen Said No."
description: "My AI assistant needed its own phone number, so I plugged a 2019 Galaxy Note into my home server and drove it with adb: screenshots, UI dumps, taps, typing, deep links. It worked everywhere except one screen. What adb can do from a server, what I let the agent do, and why I didn't try to get around the one screen that refused."
pubDate: 2026-12-10
tags: [ai, security, architecture, indie-hacker]
---

My AI assistant runs on a laptop at home that serves as my server. It reads my messages to it, drafts things, runs scripts. Some of what it does needs accounts, and I made one rule early: it gets its own accounts, never mine. Its own email, its own phone number, recovery set to me so I can cut everything, no payment card anywhere.

The phone number is the awkward part. Most sites refuse virtual numbers. So the plan was a prepaid SIM in an old phone that stays plugged in at home. This week I plugged that phone into the server with a USB cable and let the assistant drive it.

Most of it worked. One screen didn't, and that screen is the interesting part.

## The phone

A Galaxy Note 10+ from 2019, on Android 12. Its last security patch is from August 2023. That is fine for a phone whose only job is to hold a SIM for an assistant, at home, with nothing of mine on it. It would not be fine for my bank.

Before anything else, the server sees the phone like this:

```
RF8M...  unauthorized usb:1-1 transport_id:1
```

`unauthorized` until someone accepts "Allow USB debugging?" on the phone's screen. I like that this step can't be done from the server. A human has to be holding the phone once.

## Reading the phone

After that, `adb shell` gives a lot without touching the screen:

```bash
adb shell getprop ro.product.model          # SM-N975F
adb shell getprop ro.build.version.release  # 12
adb shell dumpsys battery
adb shell df -h /data
```

The battery report on Samsung includes a saved health value: 80%, about 840 charge cycles. Storage: 206 GB free out of 229. Enough to know the phone can live on a cable for a long time.

## Seeing the screen

`adb exec-out screencap -p > shot.png` gives a screenshot, and a multimodal model can read it. But guessing tap coordinates from a picture is fragile. The better tool is the UI dump:

```bash
adb shell uiautomator dump /sdcard/ui.xml
adb shell cat /sdcard/ui.xml | grep -oE 'text="[^"]+"[^>]*bounds="[^"]+"'
```

Every visible element comes back with its text and its rectangle, `bounds="[42,1121][1038,1247]"`. Tap the middle of the rectangle and you hit the button, whatever the screen size. The screenshot is for a human to check; the dump is for the agent to act.

## Acting on it

The commands the assistant ended up using:

- `adb shell monkey -p <package> -c android.intent.category.LAUNCHER 1` to open an app without knowing its activity name.
- `adb shell am start -a android.intent.action.VIEW -d "tg://resolve?..."` to open a chat directly through a deep link, instead of tapping through search.
- `adb shell input tap X Y` and `adb shell input keyevent KEYCODE_BACK`.
- `adb shell input text 'Hello%sthere'`, where `%s` is a space.
- `adb push` a picture, then broadcast `MEDIA_SCANNER_SCAN_FILE` so the gallery sees it, to set a profile photo.
- `pm grant` for runtime permissions, `dumpsys deviceidle whitelist +<package>` so Android doesn't kill the app, and `settings put global stay_on_while_plugged_in 3` so the screen stays on while the cable is in.

One small trap: `input text` goes through the phone's shell, so an apostrophe in the message broke the quoting (`/system/bin/sh: no closing quote`). The assistant's fix was to drop the apostrophe. For anything longer than a line, I'd push the text to a file or use the clipboard instead.

With that, the assistant opened Telegram, which I had registered by hand with the SIM, found my chat through a deep link, typed a first message and sent it. It arrived. That part took a couple of minutes.

## The rules around it

A phone that an agent can drive is a phone that an agent can misuse, so the rules went into the plan file the same day:

- No reading conversations without a reason.
- Nothing sent without my go. The only message so far was that first one, to me, as a connection test.
- The agent never types a code or a password. Not a verification code, not the phone's unlock code. If a screen asks for one, it stops and tells me.

## The screen that said no

The SIM is a prepaid line from abroad, roaming in France. I wanted WhatsApp on it too.

**First try, December 7.** The injected taps worked on WhatsApp's sign up flow. The assistant accepted the terms, typed the number, pressed Next. WhatsApp answered "No se pudo establecer la conexión", could not connect. The phone itself reached WhatsApp's servers fine; the assistant checked with ping from the phone. It updated WhatsApp through the Play Store, also driven over adb, and tried again. Same answer. It stopped there, so as not to get the number blocked for too many attempts.

**Second try, December 10.** I tried by hand first, without success. Then the assistant tried again. This time the screen behaved differently. The number showed up in the field, but tapping Next did nothing, and neither did Enter. After a force stop and a fresh start, the typed number didn't even land in the field: the UI dump still showed the placeholder text. The assistant stopped and wrote back that WhatsApp ignores the clicks and typing sent from the server on that screen, and that it was not going to work around it.

I don't know for sure why. Events injected with `input` don't come from a real touchscreen or keyboard, and an app can look at where an event came from. WhatsApp may simply refuse those on its registration screen. It may also have been in some state after the attempts three days earlier. What I do know: the same commands worked in Telegram a few minutes earlier, on the same phone, over the same cable. Whatever it was, it was that screen.

And it didn't matter in the end. By hand, the verification SMS never came, and neither did the voice call. I dropped WhatsApp. The assistant is on Telegram only.

## Why I'm fine with that

The screens that refuse automation are the ones that create an identity or prove one: registration, verification codes, captchas. Consumer apps protect them because that is where spam accounts are born. From the app's point of view, my assistant registering itself from a server looks exactly like that, and I can't prove it isn't.

So I don't want an agent that gets past those screens. I want a plan where they are explicit human steps:

- USB debugging authorization: a human, once.
- Unlock codes and verification codes: a human, every time.
- Captchas at account creation: a human.
- Everything after that, reading the screen, tapping, typing an approved message: the agent.

The useful lesson is not about adb. It is about where the line sits. The agent did everything that was routine, stopped at the one step meant for a person, said so, and didn't go looking for a way around it. That last part is the one I care most about, because the next screen that refuses might be one I didn't think about.

I wrote something close to this about [a gate that only lived in the browser](/blog/my-invite-only-gate-lived-in-the-browser/): the check that matters has to sit where the client can't skip it. WhatsApp seems to have put theirs where my server couldn't skip it, and that's where it belongs.

Also worth reading: [Rotating Every Secret Without Printing One](/blog/rotating-every-secret-without-printing-one/) and [The Code Was Apache 2.0. The Weights Were Not.](/blog/the-code-was-apache-2-the-weights-were-not/).
