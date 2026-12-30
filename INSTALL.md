# SolidCopy setup guide for RCForb stations

SolidCopy by KD4IUZ cleans SSB voice in real time on your Windows PC, with no
internet service. There are two ways to set it up with RemoteHams/RCForb:

- **[Setup A: listen only](#setup-a-listen-only-rcforb-client)**: you use the
  RCForb Client to hear another station's radio. SolidCopy cleans only what
  you hear.
- **[Setup B: station owner](#setup-b-station-owner-rcforb-server)**: the radio
  is connected to your PC running RCForb Server. SolidCopy cleans the radio's
  audio before RCForb sends it out, so every remote listener hears it clean,
  and you can hear the same cleaned audio at the radio.

> **0.1.17:** **Auto level** moves more smoothly, so strong stations are no longer pushed up and down with every word. Nothing to set up.
>
> **0.1.16:** the **Beep / carrier notch** (Cleaning tab) no longer mistakes held voice notes for beeps. Keep it ticked.
>
> **0.1.14:** a **Buzz filter** tick box on the main window (right of Closed captions) for power-line buzz: see [The Buzz filter](#the-buzz-filter).
>
> **Updated for SolidCopy 0.1.9.** New in 0.1.9: a new AI, **SolidCopy AI v8** (now the default, and selected for you when you update): it removes more static than v4 and quiets the returning static faster after a station drops out. **SolidCopy AI v4** stays in the list as "previous"; the old **SolidCopy AI v1** has been removed.
>
> **0.1.8:** **fuller voices** (SolidCopy no longer cuts off the lows of every voice below ~220 Hz, or the top above ~2.75 kHz); a new AI, **SolidCopy AI v4** (now the default); a **Weak signal** button at the top for weak, choppy stations; the Experimental tab starts with the AI choices. Updating copies KD4IUZ's recommended settings over yours once (your audio devices are kept), so there is nothing to set up.
>
> **0.1.7:** the spectrum fills the window (maximise for the biggest view), and **Volume**, **AI amount**, **Treble** and **Bass** sit in two short rows right under it.
>
> **0.1.6:** a simpler main window (In/Out meters beside a taller spectrum; **Audio setup** moved to the **Options** tab), Treble and Bass with twice the range, click anywhere on a slider to move it there, and the VOX and Tuning tabs are hidden.
>
> **0.1.5:** separate **Treble** and **Bass** sliders on the Cleaning tab (Treble replaces Brightness), and the Cleaning strength slider is gone (always full strength).
>
> **0.1.4:** the top of the window is one short row with **Volume** and an **AI amount** slider (no need to open the Experimental tab), Brightness goes up to +18 dB and is easier to hear, and the window fits smaller screens such as 1366 x 768 (the spectrum starts folded away there; tick Show to see it).
>
> **0.1.3:** a **Windows volume** slider at the top of the window, a **Brightness (highs)** slider on the Cleaning tab, a fix for update checks that failed with a certificate error, and no static blip when a soft-radio operator lets go.
>
> **0.1.2:** The station owner can hear the cleaned
> audio at the radio (**Also play on**); the installer checks for VB-CABLE;
> new installs start with the recommended settings; **SolidCopy AI strong
> (Beta)** for off-frequency chatter; **Stop static bursts** when the radio
> comes back; a green **Cleaning Enabled** / red **Cleaning Disabled** button;
> updates are installed from the Options tab, never by themselves.

## Where the audio goes

VB-CABLE is a free "virtual audio cable": whatever a program plays into
**CABLE Input** comes out of **CABLE Output** for another program to record.
SolidCopy sits on one side of it.

**Setup A: listener**

```mermaid
flowchart LR
  R["Remote radio<br/>(RCForb Client)"] -->|raw audio| C["VB-CABLE<br/>CABLE Input to CABLE Output"]
  C -->|raw audio| S["SolidCopy<br/>cleans"]
  S -->|cleaned audio| P["Your speakers"]
```

**Setup B: station owner**

```mermaid
flowchart LR
  R["Radio<br/>USB Audio CODEC"] -->|raw audio| S["SolidCopy<br/>cleans"]
  S -->|cleaned audio| C["VB-CABLE<br/>CABLE Input to CABLE Output"]
  C -->|cleaned audio| F["RCForb Server<br/>RX audio = CABLE Output"]
  F -->|cleaned audio| L["Remote listeners"]
  S -->|cleaned audio, 'Also play on'| O["Owner's speakers"]
  F -. "TX audio, unchanged" .-> R
```

## Before you start (both setups)

- Windows 10 or 11, 64-bit.
- RCForb already working: the listener can hear remotes in the RCForb Client;
  the owner's RCForb Server already works with the radio.
- About 15 minutes. A station on the air helps, so you can see the meters move.

### 1. Install VB-CABLE (free)

1. Go to [vb-audio.com/Cable](https://vb-audio.com/Cable/) and download the
   Windows pack (a .zip).
2. Unzip it. Right-click `VBCABLE_Setup_x64.exe` and choose **Run as
   administrator**, then **Install Driver**.
3. Restart Windows when it asks.
4. After the restart, open **Settings > System > Sound**. VB-CABLE often makes
   itself the default device: set **Output** back to your speakers and
   **Input** back to your microphone. Never leave CABLE as the Windows default.

VB-CABLE is donationware by VB-Audio and is not included in the SolidCopy
installer. It needs administrator rights once.

### 2. Install SolidCopy

1. Download the newest `SolidCopy-Setup-x.y.z.exe` from
   [Releases](https://github.com/robbhamr1-prog/solidcopy-releases/releases/latest).
2. Run it. Windows may show "Windows protected your PC" because the installer
   is not code-signed: click **More info**, then **Run anyway**.
3. No administrator password is needed: it installs for your Windows user
   only. Leave **Start SolidCopy now** ticked and click **Finish**.

If VB-CABLE isn't installed yet, the installer's last page says so and offers
to open its download page (step 1).

<img src="docs/img/installer_vbcable.png" alt="Installer's last page offering the VB-CABLE download page" width="480">

The first time it opens, the setup wizard starts. Follow Setup A or Setup B
below; you can run the wizard again any time from the **Options** tab (**Run
setup wizard again**). The devices it picks are shown and can be changed on
the Options tab under **Audio setup**.

---

## Setup A: listen only (RCForb Client)

The RCForb Client plays into VB-CABLE instead of your speakers; SolidCopy
picks the audio up, cleans it, and plays it on your speakers.

### A1. Point the RCForb Client at VB-CABLE

1. In the RCForb Client, open **Options > Audio Settings**.
2. Set **Speakers** to **CABLE Input (VB-Audio Virtual Cable)**. Leave
   **Microphone** as it is.
3. Close the dialog, then disconnect from the remote and connect again so the
   change takes effect.

From now on you hear the remote only through SolidCopy (or not at all while
SolidCopy is stopped). To go back to normal listening, set Speakers back to
your speakers.

### A2. Wizard: where is the radio?

Step 1 of the wizard checks that VB-CABLE is installed. In step 2 choose
**Somewhere else: I listen to it through software on this computer**.

<img src="docs/img/listener_wizard_2.png" alt="Wizard step 2 with 'Somewhere else' selected" width="560">

### A3. Wizard: the radio's audio

Pick **CABLE Output (VB-Audio Virtual Cable)**; it's marked "(suggested)".
While someone is talking on the remote, the Left and Right meters move. Leave
the channel on **Mono**.

<img src="docs/img/listener_wizard_3.png" alt="Wizard step 3 with CABLE Output selected" width="560">

### A4. Wizard: where the cleaned audio goes

Choose **Listen on this computer** and pick your speakers or headphones. Don't
pick a CABLE device here: the audio would loop back into SolidCopy.

<img src="docs/img/listener_wizard_4.png" alt="Wizard step 4 with speakers selected" width="560">

### A5. Wizard: finish

Leave **SSB voice** selected. Tick **Start cleaning as soon as SolidCopy
opens** if you want it running whenever you open it. Click **Finish**.

<img src="docs/img/listener_wizard_5.png" alt="Wizard step 5 with SSB voice selected" width="560">

### A6. Start and check

1. Click **Start**. The **In** meter moves with the remote's audio and you
   hear it on your speakers.
2. Click the green **Cleaning Enabled** button to hear the original audio: it
   turns red and reads **Cleaning Disabled**. Click it again to go back to
   cleaned. This is the quickest way to judge it.
3. The recommended settings (section C) are already on in a new install.

<img src="docs/img/listener_main.png" alt="SolidCopy main window: Stop, Cleaning Enabled, Weak signal, Mark; spectrum; Volume, Treble, AI amount, Bass" width="560">

The devices are on the **Options** tab, under **Audio setup**: input CABLE
Output, output your speakers.

<img src="docs/img/listener_audio_setup.png" alt="Options tab, Audio setup: input CABLE Output, output Speakers" width="560">

---

## Setup B: station owner (RCForb Server)

SolidCopy takes the radio's receive audio, cleans it and plays it into
VB-CABLE. RCForb Server takes its receive audio from VB-CABLE instead of the
radio, so everyone connected hears it cleaned. Transmit audio does not pass
through SolidCopy and stays exactly as it is now.

### B1. Check the radio's USB audio settings

Example for the Icom IC-7300 (**MENU > SET > Connectors**):

- **ACC/USB Output Select**: **AF**.
- **ACC/USB AF Output Level**: start at 40 to 50% (the factory setting is
  50%). This sets how loud the radio audio arrives at the PC.
- **ACC/USB AF SQL**: **OFF (OPEN)**, so the audio isn't muted by squelch.
- **MONI** (Monitor) off: press **MENU** and make sure **MONI** isn't lit.
  With it on, the radio sends the operator's own transmitted voice out of its
  USB audio, and remote operators can hear the end of their own voice after
  letting go of the transmit button.

The USB audio level doesn't follow the radio's AF volume knob, so you can turn
the radio's own speaker down without changing what RCForb or SolidCopy
receive. Other radios with built-in USB audio have a similar "USB audio output
level" menu; with an interface such as a SignaLink, use its RX level knob.

### B2. Install VB-CABLE and SolidCopy on the station PC

Steps 1 and 2 above, on the PC that runs RCForb Server.

### B3. Wizard: the radio is connected here

In step 2 choose **Connected to this computer**. In step 3 pick the radio's
sound device: for radios with built-in USB audio it is usually **Microphone
(USB Audio CODEC)**, marked "(suggested)". Tune to a signal and check that the
meters move.

<img src="docs/img/owner_wizard_3.png" alt="Wizard step 3 with Microphone (USB Audio CODEC) selected" width="560">

### B4. Wizard: send it to RCForb, and hear it yourself

1. Choose **Send it to other software through VB-CABLE**.
2. Tick **...and also play the cleaned audio here, so I hear it at the radio**
   and pick the speakers you listen to at the operating position.

SolidCopy plays the same cleaned audio on both. The radio's own USB device is
never offered here, because playing into it would feed the radio's transmit
audio.

<img src="docs/img/owner_wizard_4.png" alt="Wizard step 4: send through VB-CABLE and also play on Speakers" width="560">

### B5. Wizard: finish for an unattended station

Leave **SSB voice**. Tick both **Start cleaning as soon as SolidCopy opens**
and **Start SolidCopy when Windows starts**, so the station comes back cleaned
after a restart or power cut. Click **Finish**.

<img src="docs/img/owner_wizard_5.png" alt="Wizard step 5 with both start options ticked" width="560">

### B6. Point RCForb Server at VB-CABLE

1. Open the RCForb Server's configuration and go to the **Audio Settings** tab
   (the "Global Server Configuration" window).
2. Set **Microphone (RX Audio from Radio)** to **CABLE Output (VB-Audio
   Virtual Cable)**.
3. Leave **Speakers (TX Audio to Radio)** on the radio's device (for example
   **Speakers (USB Audio CODEC)**). Transmit is unchanged.
4. Leave **Device Mode** on DirectSound (Low Latency).
5. Click **Save and Restart**. The server must restart for audio changes to
   take effect.
6. Watch the server's audio bar: it should move with the radio. Adjust **Mic
   Level (RX Audio Input)** if remote users say it's too loud or quiet.

| RCForb Server, Audio Settings tab | Set to |
|---|---|
| Microphone (RX Audio from Radio) | **CABLE Output (VB-Audio Virtual Cable)** |
| Speakers (TX Audio to Radio) | the radio's device, unchanged |
| Device Mode | DirectSound (Low Latency) |
| Mic Level (RX Audio Input) | adjust to taste |

### B7. Listening at the radio

- Turn the radio's own volume (AF gain) down and listen on the PC speakers you
  picked in B4. You now hear exactly what remote users hear.
- SolidCopy delays the audio by about 0.15 seconds. It's not noticeable in a
  conversation, but don't try to listen to both the radio speaker and the PC
  at once.
- When you transmit, nothing changes: your microphone goes to the radio as
  before.

On the **Options** tab, **Audio setup** shows the station's devices; **Also
play on** can be changed there any time.

<img src="docs/img/owner_audio_setup.png" alt="Options tab, Audio setup: input USB Audio CODEC, output CABLE Input, also play on Speakers" width="560">

### B8. Test it like a remote user

1. From a **different** computer (or a phone hotspot), connect to your station
   with the RCForb Client. The RCForb manual warns that a client on the server
   PC can't share its sound devices.
2. On the station PC, click **Cleaning Enabled** / **Cleaning Disabled** in
   SolidCopy while you listen remotely: you should hear the difference within a
   second. Leave it green (Cleaning Enabled) when you're done.
3. Ask a regular user for a report before and after.

> **Digital modes:** SolidCopy is made for SSB voice and will damage FT8 and
> other data signals. If remote users run digital modes through your station,
> set SolidCopy's **Mode** to **CW (pass the audio through untouched)** while
> they do, or click the button so it shows the red **Cleaning Disabled**.

---

## C. Recommended settings (both setups)

A new install already starts with these settings, so normally there is
nothing to change. They are marked (Recommended) in SolidCopy:

- **Auto level** (Auto level tab): keeps every talker at a steady volume.
- **Pass soft-radio voice through untouched** (Experimental tab): operators
  talking from their computer through RemoteHams already sound clean;
  SolidCopy recognises them in about 4 seconds and stops processing them.
- **Smooth over drop-outs**: fades over the gaps when an operator's internet
  connection drops audio.
- **Stop static bursts when the radio comes back**: when the audio goes quiet
  (the station transmitting, or a remote operator's feed) and loud static
  returns, it holds the output down for the half second the AI needs to catch
  it, so there's no burst of white noise at each unkey. If it was a voice, it
  lets go at once.
- **Extra denoiser: SolidCopy AI v8** with **Amount** at **100%** and
  **Built-in static removal** off: the AI model trained on real 40 m static
  (a whole night and morning of it), the radio's full voice range, real ham
  voices heard on this station, and the moments when a station drops out and
  the static comes back. **SolidCopy AI v4 (previous)** is still in the list.
- **Weak signal** button (top of the window, next to Cleaning Enabled), **On**:
  see below. Treble +9 dB and Bass +13 dB.

### The Weak signal button

At 100% the AI sometimes can't tell a weak, buried voice from the static and
cuts parts of the words out: weak stations sound choppy, garbled or
"digital". With **Weak signal On** (green), SolidCopy listens with its own
weak-voice detector (trained on our static, it hears talkers below the static
level); whenever someone is talking and the AI is cutting into the voice, it
mixes some of the original radio audio back in, so the words stay whole. You
hear some static behind a weak voice while it talks; between words the static
is still removed. **Off** (grey) gives the most static removal: best for
strong, clear stations.

How much comes back is **Weak signal mix** on the Experimental tab, beside
SolidCopy AI v8 (default 40%): raise it if weak voices still break up, lower
it if there's too much static behind them.

### The Buzz filter

Power-line buzz is static that pulses 120 times a second (100 where the mains
is 50 Hz), giving the hiss a rough, buzzing sound. It comes from power lines
and from things like LED lights, dimmers and chargers. Tick **Buzz filter**
(main window, right of Closed captions) when you hear it. It locks onto the
rhythm of the power line, learns what the buzz sounds like while nobody is
talking, and takes out only the extra noise each pulse adds; voices are left
alone. It reduces the buzz to a smoother hiss rather than removing all of it.

The box tells you when it would help: **Buzz filter (buzz heard!)** means
there is buzz on the band now. Ticked, it shows **removing** while it works,
or **no buzz now** when there's nothing to take out (the audio then passes
through untouched). It starts off; SolidCopy remembers your choice.

If voices sound muffled, raise **Treble** (under the spectrum); **Bass** up for
a fuller voice, down for a crisper one. Keep **Amount** at 100% and use the
Weak signal button for weak stations rather than lowering the amount (that lets
the static back in all the time).

The **Volume** slider under the spectrum is the same volume as the speaker
icon in the taskbar; **AI amount** beside it is the same setting as
Experimental > Amount.

VOX is off, and its tab (and the Tuning tab) is hidden: SolidCopy AI already
keeps the gaps quiet. To bring a tab back, open **Options > Open settings
folder**, edit `settings.json` and set `"show_vox_tab": true` (or
`"show_tuning_tab": true`), then restart SolidCopy.

Any slider can be set by clicking on its bar: the slider jumps there.

<img src="docs/img/owner_experimental_top_tab.png" alt="Experimental tab: soft-radio voice, drop-out and static-burst options" width="480">
<img src="docs/img/owner_experimental_denoiser_tab.png" alt="Experimental tab: Extra denoiser choices" width="480">

### Record: send a recording when something sounds wrong

Since 0.1.13, when you hear static or a noise that SolidCopy isn't cleaning up,
press **Record** (top of the window). The button turns red and counts the time;
press **Noise now!** (next to it) each time you hear the noise, then press
**Stop**. Recordings stop by themselves at 5 minutes.

A window opens where you can listen back to the recording (the radio audio
before cleaning): Play/Pause, back or forward 10 seconds, drag the slider, or
jump to each Noise now! moment. You can press Noise now! while listening back
too. Tick what you heard (static crashes, hiss after someone stops talking,
buzz, choppy voice...), add a few words if you like, and press **Send**. It
goes straight to KD4IUZ; there's nothing to e-mail. If the internet is down,
SolidCopy keeps it and sends it by itself later.

The **Reports** tab (right of Options) has **My reports**: everything you've
sent and what happened to each one (being looked at, fixed and in which
version, or why it couldn't be fixed yet). SolidCopy tells you when there's
news about one of your reports, and the "what's new" notes after an update
thank the reports a fix came from.

**Mark (save last 90 s)** still saves the last 90 seconds of raw radio audio to
`Documents\SolidCopy\Marks`, for keeping a clip yourself.

### Updates

When a new version is ready, SolidCopy asks if you want to install it, when it
starts and once an hour after that. Choose **Yes** and it installs and restarts
by itself (a short gap in the audio); choose **No** and it won't ask again
until SolidCopy is next opened. You can also install it any time from
**Options > Updates > Install update**. SolidCopy checks the update is signed
by KD4IUZ, and shows what changed after it restarts.

<img src="docs/img/owner_options_updates.png" alt="Options tab: Updates section" width="480">

---

## If something isn't right

| What you notice | Check |
|---|---|
| Listener hears nothing | SolidCopy shows Running and the In meter moves. The status says "Running (cleaning off)" if the red Cleaning Disabled button is on. If In is still: the RCForb Client's Speakers must be CABLE Input, then reconnect to the remote. If In moves but no sound: SolidCopy's output must be your speakers. |
| Remote users hear nothing | SolidCopy is Running with output CABLE Input; RCForb Server's Microphone (RX Audio from Radio) is CABLE Output; the server was restarted after the change. |
| Echo or doubled audio | Only one SolidCopy is open. In Windows Sound Control Panel, Recording, CABLE Output, Properties, Listen: "Listen to this device" is unticked. The RCForb Client isn't also playing to your speakers. |
| Too quiet or too loud | Auto level tab on. Station: radio's USB AF output level (B1) and the server's Mic Level. Listener: Windows volume. |
| Weak stations sound choppy, garbled or "digital" | Click **Weak signal** (top of the window) so it turns green. Still breaking up: raise Weak signal mix on the Experimental tab. Press **Record**, then Noise now! when you hear it. |
| High-pitched chatter from a nearby station | Press **Record**, then Noise now! when you hear it (SolidCopy AI strong was removed in 0.1.8; a better fix is being trained). Turning VOX on doesn't help: the speech detector hears it as a voice. |
| A burst of static when a station unkeys | Experimental tab: Stop static bursts when the radio comes back is ticked. The counter under it shows how many it has stopped. |
| A remote operator hears the end of their own voice after letting go of the transmit button | Station PC: turn off the radio's monitor (IC-7300: **MENU**, **MONI** not lit; see B1) and tick **Low delay** at the bottom of the Experimental tab (0.1.15 or newer). |
| The first word of a sentence sounds cut | Untick Stop static bursts for a while to compare, and send a recording (**Record**) so KD4IUZ can look at the clip. |
| Update check failed: "SSL: CERTIFICATE_VERIFY_FAILED ... unable to get local issuer certificate" | Fixed in 0.1.3. A copy on 0.1.2 or older can't download the fix through itself: download `SolidCopy-Setup-0.1.3.exe` (or newer) from [Releases](https://github.com/robbhamr1-prog/solidcopy-releases/releases/latest) in a web browser and run it. Settings are kept. Later updates work from the Options tab. |
| A rough buzz under the static, or "Buzz filter (buzz heard!)" | Tick **Buzz filter** (main window, right of Closed captions). Also try the radio's NB button, and switch off LED lights, dimmers or chargers near the radio to see if one of them is the source. |
| Voices sound distorted or watery, or go in and out | Update to 0.1.17 or newer. Very strong tone settings make a voice pump up and down: set **Bass** to 0 and **Treble** to about +9 (under the spectrum), with AI amount at 100%. Still there: press **Record**, then Noise now! when you hear it. |
| Voices sound muffled | Treble (under the spectrum) up, with AI amount at 100%. |
| Voices sound thin or tinny | Bass (under the spectrum) up. On 0.1.7 or older, update: those versions cut the lows of every voice. Press **Record**, then Noise now! when you hear it. |
| Your PC sounds stop working after VB-CABLE | Windows made CABLE the default: Settings, System, Sound, set Output and Input back to your real devices. |
| Status says "second output failed" | The "Also play on" device was unplugged or is in use exclusively by another program. Options tab, Audio setup: pick another device or (none). |

## About this guide

RCForb screens are described from the RCForb Server and Client manuals rather
than shown. SolidCopy screenshots are from version 0.1.2 (0.1.3 adds the Windows volume slider at the top and Brightness on the Cleaning tab) with example device
names.

<details>
<summary>Sources</summary>

- [RemoteHams documentation](https://www.remotehams.com/help.html): RCForb Server Setup manual (audio devices, Save and Restart, client on the same PC) and RCForb Client manual (Options > Audio Settings)
- [VB-Audio VB-CABLE](https://vb-audio.com/Cable/)
- [Icom IC-7300 manual, Connectors menu](https://www.manualslib.com/manual/1106166/Icom-Ic-7300.html?page=122) (ACC/USB AF Output Level, Output Select)
- [IC-7300 setup notes for CW Skimmer](https://www.scribd.com/document/744349276/IC7300-and-CW-Skimmer) (USB audio not affected by the volume knob)

</details>

Questions: KD4IUZ, robmcole@hotmail.com
