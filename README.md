# **⚠️ IMPORTANT WARNINGS — READ BEFORE PROCEEDING**

**⚠️ THERE IS NO GUARANTEE THAT THIS FIRMWARE WILL WORK CORRECTLY ON YOUR RADIO, EVEN IF THE MODEL AND VERSION APPEAR TO MATCH.**

**⚠️ YOU PROCEED ENTIRELY AT YOUR OWN RISK. YOU ARE RESPONSIBLE FOR CHECKING THE RADIO VERSION, CHOOSING THE CORRECT FILE, MAKING BACKUPS AND FOLLOWING THE INSTALLATION PROCEDURE.**

**⚠️ I ACCEPT NO LIABILITY FOR DAMAGE, MALFUNCTION, DATA LOSS, A BRICKED RADIO OR OTHER CONSEQUENCES OF USING THIS FIRMWARE, THE FLASHER OR THESE INSTRUCTIONS.**

**⚠️ THIS IS AN UNOFFICIAL PROJECT. BAOFENG DOES NOT PROVIDE OR SUPPORT THIS RELEASE AND IS NOT RESPONSIBLE FOR ITS INSTALLATION OR USE.**

**⚠️ NO WARRANTY IS PROVIDED. INSTALLING THIS FIRMWARE IS VOLUNTARY. RECOVERY IS NOT GUARANTEED.**

**DO NOT PROCEED UNLESS YOU UNDERSTAND THESE RISKS AND CAN ACCEPT PERMANENTLY LOSING THE USE OF YOUR RADIO.**

---

# SV1TSD SuperMini Firmware for the Baofeng UV-5R Mini

## Features

Find a signal across a wide band, zoom in on nearby activity and watch it move down the Waterfall. Or skip the search and listen to a preset list straight away. **SuperMini puts seven apps on the first menu item of your UV-5R Mini.** You can switch between three display themes without flashing again.

[Download SuperMini](#download) · [Installation](#installation) · [Recover a failed flash](#if-a-flash-fails) · [Apps manual](SV1TSD-apps-manual.md)

### Three display themes

| Theme | What you see |
| --- | --- |
| **Original** | The familiar dark Baofeng display with colour icons. |
| **DayWalker** | A bright green LCD-style background with dark lettering. |
| **RedOctober** | Red text and icons on black, with darker red highlights for the selected menu or app row. |

Open **MENU → Radio Set → Theme**, choose a theme and press **MENU** to confirm. The radio remembers your choice when you switch it off.

Palantir, Spectrum and Waterfall keep the same graph colours in all three themes, so you can switch themes without having to relearn the signal colours.

**Going back to older firmware?** Select **Original** before flashing and check your **Long SK1** setting afterwards.

### App previews in Original and DayWalker

These previews use the Mini’s display code with example signals, reception history and message text. Click an app name for its controls.

| Original · dark | DayWalker · green LCD | What you can do |
| :---: | :---: | :--- |
| <img src="images/apps-dark.png" width="160" alt="Apps in Original"> | <img src="images/apps.png" width="160" alt="Apps in DayWalker"> | **[Apps](SV1TSD-apps-manual.md#open-an-app)**<br>Press **MENU → Apps → MENU**. Use **UP/DOWN** to choose an app. The screen stays on until you leave Apps. |
| <img src="images/palantir-dark.png" width="160" alt="Palantir in Original"> | <img src="images/palantir.png" width="160" alt="Palantir in DayWalker"> | **[Palantir](SV1TSD-apps-manual.md#1-palantir)**<br>Search **108–520 MHz** for activity. The bars remember peaks as the radio sweeps. Press **3** to listen to the strongest frequency found. |
| <img src="images/last-heard-dark.png" width="160" alt="Last Heard in Original"> | <img src="images/last-heard.png" width="160" alt="Last Heard in DayWalker"> | **[Last Heard](SV1TSD-apps-manual.md#2-last-heard)**<br>Watch A and B and review the **last seven receptions**. See which line was active, how long the signal lasted and how recently you heard it. |
| <img src="images/spectrum-dark.png" width="160" alt="Spectrum in Original"> | <img src="images/spectrum.png" width="160" alt="Spectrum in DayWalker"> | **[Spectrum](SV1TSD-apps-manual.md#3-spectrum)**<br>Compare signals around a frequency. Narrow the view to **400 kHz** for a closer look or widen it to **6.4 MHz**. Press **1** to listen at the centre. |
| <img src="images/waterfall-dark.png" width="160" alt="Waterfall in Original"> | <img src="images/waterfall.png" width="160" alt="Waterfall in DayWalker"> | **[Waterfall](SV1TSD-apps-manual.md#4-waterfall)**<br>Spot short calls and recurring signals. New activity appears at the top. Press **#** to freeze the picture for a closer look. |
| <img src="images/frequency-list-dark.png" width="160" alt="Frequency List in Original"> | <img src="images/frequency-list.png" width="160" alt="Frequency List in DayWalker"> | **[Frequency List](SV1TSD-apps-manual.md#5-frequency-list)**<br>Explore **965 entries in 24 groups**, starting with PMR446 and Marine Greece. Open a group and press **3** to scan without changing your memories. |
| <img src="images/cw-beacon-dark.png" width="160" alt="CW Beacon in Original"> | <img src="images/cw-beacon.png" width="160" alt="CW Beacon in DayWalker"> | **[CW Beacon](SV1TSD-apps-manual.md#6-cw-beacon)**<br>Type a Morse message and hear it locally with **4 PLAY**. Send once or repeat every **1–30 minutes**. **⚠️ 1 ARM starts a real transmission on release when a message is ready.** |
| <img src="images/ham-reference-dark.png" width="160" alt="Ham Reference in Original"> | <img src="images/ham-reference.png" width="160" alt="Ham Reference in DayWalker"> | **[Ham Reference](SV1TSD-apps-manual.md#7-ham-reference)**<br>Look up the phonetic alphabet, Q codes, signal reports and Morse right on the radio. |

### Faster scanning

SuperMini spends less time waiting on quiet channels, so it gets back to the start of your scan list sooner. The same change applies to saved channels and to scanning by frequency (VFO).

| Time spent waiting after tuning | Original Mini | SuperMini |
| --- | ---: | ---: |
| One quiet channel or frequency | About 100–200 ms | About 70 ms |
| 100 quiet channels, counting only the waits | About 10–20 seconds | About 7 seconds |

That saves roughly **3 to 13 seconds of waiting per 100 quiet channels**. These figures come from the firmware timers. Actual scan times also include tuning and pauses on signals. The original squelch and pause settings still apply. Very short calls can still be missed.

### Two shortcuts on one side key

The original **Press SK1** menu let you choose what a tap did. Holding SK1 always opened **Monitor**. SuperMini lets you **choose both actions independently**, including putting Monitor on a short tap.

Open **MENU → Radio Set**. Choose **Short SK1** for a tap or **Long SK1** for a hold. Select an action, confirm and exit the menu to save. Leave **Long SK1** on **Monitor** to keep the familiar hold-to-listen behaviour.

### Flashlight

Starting with the flashlight off, tap **−** to move through the following modes.

| Press | Light |
| --- | --- |
| 1 | Steady light |
| 2 | Repeating Morse SOS light |
| 3 | Strobe, about 10 flashes per second |
| 4 | Off |

The SOS light does not send a radio message. **Avoid the strobe around anyone sensitive to flashing lights. Never point it at someone’s eyes or traffic.**

### Power Save

Open **MENU → Radio Set → Power Save**. Start with **1:2** for the old ON setting. Choose **OFF** if hearing the beginning of a call matters more than battery life.

| Setting | Receiver awake | Receiver asleep |
| --- | ---: | ---: |
| **OFF** | Continuously | 0 ms |
| **1:1** | 200 ms | 200 ms |
| **1:2** | 200 ms | 400 ms |
| **1:3** | 200 ms | 600 ms |
| **1:4** | 200 ms | 800 ms |
| **1:5** | 200 ms | 1,000 ms |

These are approximate times while the radio is idle. Longer sleep periods can delay reception or miss short calls. Check this setting again after using programming software that only offers ON and OFF.

🟢 **Want to support the project?** [Support my work via Revolut](https://revolut.me/nikant) or [visit my YouTube channel](https://www.youtube.com/channel/UCbb4b17a6BT-16o8q-AkYsw?sub_confirmation=1). Thank you! 🙏

## Download

**Before downloading, open Radio Info and photograph the version information.** Keep it with your channel backup. If you cannot establish which row matches your radio, stop. The flasher cannot read the radio's version for you.

Download the [SuperMini Flasher for Windows](SuperMini-Flasher.exe) and **one SuperMini file** from the table.

| Your original radio | Install SuperMini |
| --- | --- |
| **NRF 0.26 · HW 1.0** | [SuperMini 0.26](SuperMini-NRF-0.26-HW1.0.ufw) |
| **NRF 0.27 · HW 1.7** | [SuperMini 0.27 · PTT fixed](SuperMini-NRF-0.27-HW1.7.ufw) |
| **NRFB 0.04 · HW 1.7** | [SuperMini 0.04](SuperMini-NRFB-0.04-HW1.7.ufw) |
| **NRFB 0.05 · HW 1.7** | [SuperMini 0.05](SuperMini-NRFB-0.05-HW1.7.ufw) |

**NRF and NRFB are different.** Hardware 1.7 alone is insufficient to choose a file. On GitHub, open the file and choose **Download raw file** if the download does not start automatically.

**NRF 0.27 owners:** Choose **PTT fixed** in the flasher for SuperMini. Choose **Original PTT** to restore the original factory assignment. The original factory file can reverse the two buttons again.

### Which PTT button transmits?

All four SuperMini files use the same button mapping. The intended arrangement is **upper PTT → A** and **lower PTT → B**. Physical wiring can vary. Check both buttons on your own radio before relying on them. A successful update alone does not confirm the assignments.

## Installation

> [!CAUTION]
> **BEFORE PROGRAMMING OR FLASHING FIRMWARE, PRESS BOTH CABLE PLUGS FIRMLY AND STRAIGHT INTO THE RADIO UNTIL FULLY SEATED. THE SOCKETS CAN BE VERY TIGHT. DO NOT FORCE THE PLUGS.**
> A LOOSE CONNECTION CAN CAUSE TIMEOUTS OR INTERRUPT A FIRMWARE WRITE, LEAVING THE SCREEN BLACK. IF THE CONNECTION ONLY WORKS WHILE YOU HOLD THE PLUG IN, DO NOT START A WRITE. KEEP THE CABLE STILL THROUGHOUT THE TRANSFER.

**Already dealing with a failed flash?** [Go straight to the recovery guide](#if-a-flash-fails).

### What the SuperMini Flasher does

The [Windows flasher](SuperMini-Flasher.exe) installs firmware, the software that runs your radio. It works offline. It does not back up your saved channels or tell you which radio version you own.

**Slow transfer** lets you select 9,600 baud for Upgrade or Recovery. Allow about 10 minutes. Normal transfers use 38,400 baud. Advanced Rescue and interrupted loader sessions automatically use 9,600 baud. A slower transfer cannot compensate for a loose plug.

| Button | When to use it | Where the firmware comes from |
| --- | --- | --- |
| **Check file** | Check a download without writing to the radio. | The file selected with **Browse**. |
| 🟢 **Upgrade** | Install SuperMini on a working radio. | The file selected with **Browse**. |
| 🔴 **Recovery** | Return to stock firmware. | The copy inside the EXE for the selected radio version. The Browse box is ignored. |
| 🟠 **Advanced Rescue** | Reconnect to a radio waiting after an interrupted write. | The **exact same file** as the interrupted write. You must select it with **Browse**. |
| **Export log** | Save a record of what happened after the session ends. | The activity log, including the file name, checksum, progress and any error. |

**Check file** compares the file with the version you selected. If you select the wrong version and a matching wrong file, that check can still pass. Always check the radio first.

### Before you start

- Photograph **Radio Info** while the radio still works. Save your channels and settings with your usual programming software, then close it.
- Fully charge the battery. Keep the PC plugged in and awake. Use a suitable dummy load or set the radio to low power as requested by the flasher.
- Save the flasher, this guide and your chosen UFW together. Keep the file after the upgrade in case you need it again.

### Install SuperMini on a working radio

1. **Pick the right file.** Find your exact family, version and hardware in the [download table](#download). For example, an **NRFB 0.05 HW 1.7** radio needs **SuperMini-NRFB-0.05-HW1.7.ufw**. For **NRF 0.27** SuperMini, select **PTT fixed**.
2. **Find the cable.** Open **SuperMini-Flasher.exe** and look at the **Programming cable** list. Plug the USB programming cable into your PC and click **Refresh ports**. Select the COM port that appeared. Your port number may differ from someone else’s. With the radio off, seat both plugs fully in the radio.
3. **Check the file.** Select **Radio version**, click **Browse**, choose your `.ufw` and click **Check file**. Look for **UFW checks passed**. If the check fails, stop and check the download and version. Do not select another model just to pass the check.
4. **Enter UPDATE mode.** With the radio off, hold **PTT-A** and **=** together and switch on. Release both keys when the computer symbol and **UPDATE...** appear. If the normal screen appears, release the buttons and switch off. Confirm the update key combination for your particular radio before proceeding.
5. **Click Upgrade.** Read the confirmations. Check the file, port, radio version and battery before agreeing. The flasher contacts the radio and hands the transfer to its built-in updater, also called the loader.
6. **Wait for the final message.** The two recorded upgrades took about **three minutes** each. The log can pause during the initial handshake. At **100%**, the PC has served the data and the radio still has to report its result. Wait for **Session complete** and check that the radio restarts.
7. **Check the radio.** Look for **SV1TSD SM2** in **Radio Info**. Check your channels, reception, scanning and both PTT assignments under controlled conditions before relying on it.

**DO NOT UNPLUG THE CABLE, TURN OFF THE RADIO OR LET THE PC GO TO SLEEP DURING A WRITE. A DARK DISPLAY ALONE DOES NOT MEAN THE WRITE HAS STOPPED.**

### Return a working radio to stock

1. Select the same **Radio version** and COM port. Leave the file box empty. For NRF 0.27, **Original PTT** restores the original factory button assignment. **PTT fixed** restores stock with the button correction.
2. Put the radio in **UPDATE** mode as described above. Click the red **Recovery** button and read the selected recovery file name before confirming.
3. Wait for the final acknowledgement and restart. Check **Radio Info** and your channel settings. Restoring firmware does not restore a saved channel backup.

## If a flash fails

**First check the last line of the activity log.** If the transfer is running, leave it alone. Once it has stopped, keep the cable connected and click **Export log**. Save the original log before starting another attempt.

| What you see | What to do |
| --- | --- |
| No COM port, or the port cannot open | Close other cable software. Before a write starts, check the USB cable and driver, then click **Refresh ports**. |
| **No radio answered** on a normal upgrade | Check that the radio actually shows **UPDATE...** and that the correct COM port is selected. |
| **App result 0x86** before loader handover | The radio declined the update before any firmware blocks were sent. Check the profile and file, restart in UPDATE mode and try **Upgrade** again. |
| **Incomplete transfer**, cable error during writing, or a black screen after a stopped write | Follow the interrupted-write steps below. |
| **100%** followed by **0x88** | The radio reported a verification failure. Save the log. Check the connection, profile and file checksum. If it is waiting with a dark screen, follow the steps below. |
| **Installation unverified** or no final acknowledgement | Check whether the radio restarts normally and shows the expected version before considering another write. |

### Black screen after an interrupted write

1. **Confirm the flasher has stopped.** Keep the programming cable connected. Switch the radio off and back on with **no buttons held**. The screen may stay black while the loader waits. If the radio boots normally, check its version first.
2. **Identify the interrupted file.** Look for **Verified for** and **SHA-256** in the saved log. SHA-256 is the file’s fingerprint. Choose the same radio profile and cable port as before.
3. **If you were using Upgrade**, click **Browse** and choose the same UFW. Click **Check file** and compare the full fingerprint with the first log. If it matches, click **Advanced Rescue**.
4. **If you were using red Recovery**, the original file was inside the EXE. If you have an external copy, select it and use **Check file**. Only use **Advanced Rescue** if its fingerprint matches the embedded image exactly. If you have no matching file, the **same EXE, same profile and red Recovery** can also detect a waiting loader and supply the same embedded image. Do not substitute a SuperMini file for stock or switch PTT profiles.
5. **Wait for the loader.** Advanced Rescue listens for up to 30 seconds. If the log says **An interrupted loader session answered**, leave the radio and cable alone until the transfer finishes. The flasher may send the entire image again.
6. **Check the result.** Wait for the acknowledgement and restart. If the loader does not answer, the error returns, or you cannot confirm which file was interrupted, stop. Keep the logs and seek help. Remove personal file paths before sharing the logs.

**Example from a real NRFB 0.05 HW 1.7 radio:** Red Recovery reached 100% and returned `0x88`. Advanced Rescue then used the external stock UFW with the same fingerprint. The loader acknowledged the second transfer with `0x00`. The first failure’s cause is unknown.

**Recovery is not guaranteed. Never interrupt a working radio to test it.** Advanced Rescue needs a responsive loader and cannot confirm the radio model or the identity of the interrupted file.

## Verification

Each UFW is **520,704 bytes**. Use **Check file** in the flasher to check your download against the selected profile.

| File | Size in bytes | SHA-256 |
| --- | ---: | --- |
| SuperMini-Flasher.exe | 1,938,944 | `ad20602e8851a35ed6d7144c6cbc5374f3bf7713ed369dd79484ded2731c5017` |
| SuperMini-NRF-0.26-HW1.0.ufw | 520,704 | `82fd898b8048568cd78abf1e55a1436aef2fcf151efe30eaa57adebdec84c2ec` |
| SuperMini-NRF-0.27-HW1.7.ufw | 520,704 | `af31b6225ee0fb123fe4a58625c38ac3476813033bb42856868841c186e97ece` |
| SuperMini-NRFB-0.04-HW1.7.ufw | 520,704 | `8cafc49c4cb497783076e44dbe5398fccf99e72a7d19f929a154d7caeedc07d2` |
| SuperMini-NRFB-0.05-HW1.7.ufw | 520,704 | `6be30446a6c389a58e44f09dea8b3101c43372be26d487c9a9c18082b8c20f36` |

The radios acknowledged complete SuperMini upgrades on **NRF 0.27** and **NRFB 0.05** with the RC1 flasher. Treat **NRF 0.26** and **NRFB 0.04** as experimental. A successful transfer does not verify every feature. Power Save timings and physical button assignments still need checks on individual radios.

## Copyright and Licensing

Copyright © 2026 Nikos Kantarakias.

Original SV1TSD contributions and documentation are reserved by their respective copyright holders except where a separate licence applies. Please obtain permission before redistributing or modifying reserved materials.

SuperMini adapts app concepts and frequency data from [UV-5R-Mini-Apps](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps) by MegaTheLEGEND and contributors. See the [full licence, including the Commons Clause and credit condition](licenses/APPS-LICENSE.md). Keep this credit, the repository link and the licence with shared builds.

See [Third-party notices](licenses/THIRD-PARTY-NOTICES.md) for the Windows flasher licences and the source download for its serial communication library.

Manufacturer firmware and third-party materials remain the property of their respective rights holders. This independent project is not affiliated with or endorsed by Baofeng.
