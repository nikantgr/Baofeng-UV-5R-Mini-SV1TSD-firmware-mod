# Apps manual for SV1TSD SuperMini firmware for the Baofeng UV-5R Mini

[Back to downloads and installation](README.md) · [Palantir](#1-palantir) · [Last Heard](#2-last-heard) · [Spectrum](#3-spectrum) · [Waterfall](#4-waterfall) · [Frequency List](#5-frequency-list) · [CW Beacon](#6-cw-beacon) · [Ham Reference](#7-ham-reference)

## Open an app

1. On the normal radio screen, choose the channel or frequency you want to start from.
2. Press **MENU**. Highlight **Apps**, the first item, and press **MENU**.
3. Use **UP/DOWN** to choose an app. Press **MENU** or **#** to open it.
4. Press **EXIT** to go back one screen. From the Apps list, press **EXIT** again to return to the normal radio screen.

Tap each key. While Apps is open, the screen stays on and the menu does not time out. Leave Apps when you finish to restore normal operation and save battery.

- **A and B** are the two lines on the main screen. **VFO** means tuning by frequency. **Memory** means choosing a saved channel.
- **RX** means receive. **TX** means transmit. **Squelch** keeps the speaker quiet between signals. **Monitor** opens the speaker, so turn the volume down before trying it.
- **Span** is the width of the frequency range shown across a graph. A smaller span spreads nearby signals farther apart. **800K** means 800 kHz across the whole screen, about 400 kHz on each side of the centre.

**⚠️ CW Beacon can transmit without holding PTT. Press 4 for local playback. Pressing 1 with a message ready arms a real transmission.**

## 1. Palantir

Use Palantir to look for activity across a wide range. Each bar remembers the strongest reading in that part of the graph.

1. Open **Palantir**. The first view shows **FULL** and **108–520**.
2. Give it time. Each pass samples different frequencies within the bars. Covering the full range once can take about three minutes or longer. A short transmission can be missed.
3. Read **MAX** at the bottom. This is the frequency of the strongest reading since the graph was reset. It may already have gone quiet.
4. Press **3** to listen to that frequency. Press **#** to resume sweeping.
5. For a closer look, note the frequency, open **Spectrum** and enter it with **\***.

| Key | Action |
| --- | --- |
| **0** | Cycle through 25.6, 51.2, 102.4 and 204.8 MHz, then FULL. |
| **UP / DOWN** | Move the centre lower or higher by one step. Moving from FULL leaves the overview. |
| **4 / 6** | Move lower or higher by eight steps. |
| **1** | Listen at the centre. In the initial FULL view the centre is 314 MHz. |
| **3** | Listen at MAX once a peak has appeared. |
| **MENU / #** | Freeze or resume the graph. During audio monitoring, stop listening and resume. |
| **EXIT** | Return to Apps. |

Changing the centre or span clears the peak history. A tall bar can be interference. Listen before deciding what you found.

## 2. Last Heard

Last Heard keeps the seven most recent reception entries from lines **A** and **B**. It records frequencies and times. It does not record audio.

1. Set A and B to two different frequencies on the main screen. Set squelch above zero.
2. Open **Last Heard**. **DW** means dual watch. The radio checks each line in turn and stays with an active signal.
3. Use **UP/DOWN** to select an entry. Press **MENU** or **#** to listen. **MON** appears.
4. Press the same key again to return to dual watch. Press **0** to clear the list.

| Example on screen | Meaning |
| --- | --- |
| **B** | The signal was heard on the lower line. |
| **439.275** | Receive frequency in MHz. The display shows three decimal places. Monitoring uses the full stored frequency. |
| **012/004** | Last heard about 12 seconds ago, with about 4 seconds of activity. |
| **NO SIGNALS YET** | Nothing has opened the squelch on a watched line yet. |

The newest entry is at the top. Closely spaced calls on the same line and frequency can share an entry. The history is temporary. On the normal screen, only signals the radio actually receives can be logged.

## 3. Spectrum

Spectrum shows which nearby frequencies are strongest right now. Start here if you already know roughly where to look.

1. Tune the main radio near the frequency you want and open **Spectrum**.
2. The display starts at **800K**. The highlighted middle bar marks the centre. **MAX** shows the strongest frequency found since the last reset.
3. Press **0** to change the span. Choose **400K** for a closer look or a wider span to search farther away.
4. Press **1** to listen at the centre or **3** to listen at MAX. Press **#** to resume.

### Enter a frequency in Spectrum or Waterfall

Press **\***, type three MHz digits followed by up to five decimal digits, then press **MENU** or **#**. The radio places the decimal point for you.

| To enter | Type |
| --- | --- |
| 145.500 MHz | **145500** |
| 439.275 MHz | **439275** |
| 446.00625 MHz | **44600625** |

Use **\*** to delete the last digit or **EXIT** to cancel. Enter a centre between **108 and 520 MHz**. If the editor stays open, check the digits and range. Changing the graph centre does not overwrite your saved channel.

| Key | Spectrum and Waterfall |
| --- | --- |
| **0** | Cycle through 400 kHz, 800 kHz, 1.6 MHz, 3.2 MHz and 6.4 MHz. |
| **UP / DOWN** | Shift the centre down or up by one frequency step. |
| **4 / 6** | Shift down or up by eight steps. |
| **1 / 3** | Listen at the centre or at MAX, respectively. |
| **MENU / #** | Switch between LIVE and HOLD, or resume after listening. |
| **\*** | Enter a new centre frequency. |
| **EXIT** | Return to Apps. |

## 4. Waterfall

Waterfall adds a time history to the frequency display. New readings appear at the top and move down. The red vertical line marks the centre.

1. Open **Waterfall**. Press **\***, enter a frequency such as **439275** and press **MENU**.
2. Watch for bright marks. A vertical streak means repeated activity at one frequency. A short mark can be a brief call. The fixed red line is a guide, not a received signal.
3. Use **4 / 6** for large moves and **UP/DOWN** for small ones. Changing the centre or span starts a fresh picture.
4. Press **#** to freeze the picture. Press **#** again for live updates. Use **1** to hear the centre or **3** to hear MAX.

**LIVE** means the sweep is running. **HOLD** means it is paused. **AUDIO** means you are listening. If **BUSY** appears, return to the normal screen, wait for the radio to become idle and reopen the app.

## 5. Frequency List

Browse **965 entries in 24 groups** without programming them into your memories. **PMR446** comes first, followed by **Marine Greece**.

### Try a scan

1. Set the normal radio squelch above zero. Open **Frequency List**.
2. Highlight **PMR446** and press **#** or **MENU**.
3. Choose a starting channel and press **3**. Watch the frequency at the bottom. The list deliberately stays still while scanning.
4. When a signal opens the squelch, **RX** appears and you hear the audio. Scanning continues after the signal ends and a short pause.
5. Press **#** or **MENU** to stop on the current entry. Press **2** to continue listening there with squelch.

| Key | Action |
| --- | --- |
| **UP / DOWN** | Select the previous or next group or channel. |
| **4 / 6** | Move back or forward one page. |
| **MENU / #** | Open a group. During a scan, stop and select the current channel. |
| **1** | Monitor the selected channel with the speaker open. Press again to stop. |
| **2** | Listen with squelch. Press again to stop. |
| **3** | Start or stop scanning the current group. |
| **5** | Return from the channel list to the groups. |
| **EXIT** | Go back one screen. |

If scanning appears stuck, check the bottom frequency and **RX** indicator. An open squelch or continuous signal can hold the radio on one channel. The list is for listening. An entry does not give permission to transmit.

## 6. CW Beacon

CW Beacon plays a typed message as Morse tones. You can listen through the speaker, send it once or repeat it automatically. Over the air, the Mini sends audio tones through its normal voice transmitter.

**⚠️ Start with 4 PLAY. With a message ready, 1 ARM starts transmitting when you release the key. There is no second confirmation and you do not need to hold PTT. Only transmit where authorized. Stay with the radio and be ready to stop it.**

### Type and listen without transmitting

1. Open **CW Beacon** and press **MENU**. Check for **TYPE ABC** or **TYPE 123**.
2. For a first test, use **TYPE ABC** and enter **TEST**. Tap **8** once for T, **3** twice for E, **7** four times for S, then **8** once for T.
3. Press **MENU** to finish editing. Check the message on screen.
4. Press **4**. **PLAYING** means local playback. Tap any key to stop playback.
5. Use **UP/DOWN** outside the editor to change speed from **5 to 30 WPM** (words per minute). The starting speed is **15 WPM**.

### Text editor

| Key | Action while editing |
| --- | --- |
| **2–9** | Tap repeatedly for letters, as on an older mobile phone. Wait about one second before entering another letter on the same key. |
| **1** | In ABC mode, cycle through **1** and **/**. |
| **0** | Space in ABC mode or zero in number mode. |
| **#** | Switch between letters and numbers. |
| **UP / DOWN** | Change the last character. |
| **\*** | Delete the last character. |
| **MENU** | Finish editing. |

Messages can contain up to **20 characters**, including spaces. Check the text before sending. Editing turns repeat off.

### Check the transmit frequency

- **TX** uses the current channel or VFO transmit frequency. A repeater memory can transmit on a different frequency from the one you hear.
- **TX\*** means you have entered a temporary transmit frequency. Outside the editor, press **\***, type the frequency and press **MENU**. The entry must stay in the current transmit band, either 136–174 MHz or 400–520 MHz. The radio’s transmit restrictions still apply.
- To return to the normal transmit frequency, press **\*** and confirm an empty entry with **MENU**. Leaving CW Beacon also clears the temporary frequency.

### Send once

1. Check the **TX** frequency, message and speed. Make sure the channel is clear and **REPEAT OFF** is displayed.
2. Press and release **1** only when ready to transmit. **ARMED** means the radio is preparing. **TX CW** indicates transmission.
3. Allow about **0.8 seconds** of silence before the first tone. This happens once per transmission.
4. After the message, the app stays open. The display uses dimmer colours from arming until you leave CW Beacon.

### Send on a timer

1. Finish your message first. Press **3**, then **UP/DOWN** to choose **1–30 minutes**. Press **MENU** to finish.
2. Press **2** until **REPEAT ON** appears. Changing the interval or editing text turns repeat off, so check this last.
3. Press and release **1**. The first message starts right away. **NEXT** shows the countdown after a transmission finishes.
4. Press **EXIT** to stop. Allow the radio to finish returning to receive and check that the transmit indicator is off.

If **TX FAILED** appears, note the number, leave the app and check the selected channel and transmit settings. A local playback or a lit transmit indicator does not confirm that anyone received the message.

## 7. Ham Reference

Use this pocket guide without transmitting. Open **Ham Reference**, choose a section and scroll with the arrow keys.

| Key | Section or action |
| --- | --- |
| **1** | Phonetic alphabet |
| **2** | Q codes |
| **3** | RST signal reports |
| **4** | Morse code |
| **UP / DOWN** | Scroll one line at a time. |
| **# / \*** | Next or previous section. |
| **EXIT** | Return to Apps. |

For a quick practice session, look up a letter under **4 Morse**, then enter it in CW Beacon and press **4 PLAY** to hear it locally.

---

[SuperMini README](README.md) · App concepts and frequency data adapted from [UV-5R-Mini-Apps](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps) by MegaTheLEGEND and contributors. [Licence and credit conditions](licenses/APPS-LICENSE.md)
