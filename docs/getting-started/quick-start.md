## Quick Start: 4 Steps

### Step 1: Test Your Headset (2 minutes)

**⚠️ DO NOT SKIP THIS STEP**

Many people grab an old headset from a drawer that doesn't work with their phone. Test it FIRST before connecting RECAP.

**How to test:**

1. Plug headset directly into your phone (no RECAP)
2. Make a test call to a friend or voicemail
3. Check:
   - ✅ Can you hear them clearly?
   - ✅ Can they hear you clearly?

**Results:**

- ✅ **Both YES** → The direct-call audio check passed. Confirm the wired headset mic is active using the [mic-routing check](../using-recap/making-calls.md#setup-and-two-sided-test), then continue to Step 2.
- ❌ **Either NO** → Check headset connections, the phone adapter and app routing before adding RECAP; this result alone does not identify which part needs attention.

**Why this matters:** If your headset doesn't work with your phone directly, RECAP cannot fix it.

> **"They can hear me, but they say I sound muffled or distant."** That usually means there's no microphone on the headset cable, or the adapter isn't carrying the mic channel — see [Callers Say I Sound Muffled or Distant](../troubleshooting/far-end-audio.md). Sort this out before adding RECAP; RECAP can't improve what the phone is already sending.

---

### Step 2: Pass-Through Test (2 minutes)

**⚠️ You DON'T need your computer for this test**

This checks the headset playback path through RECAP before connecting the separate recording device (REC). The recording channels remain untested.

**Make the connections:**

```
Phone ──→ RECAP ──→ Headset
```

> **Which jack is which?** The case has no printed labels. The **phone plug** sticks out of one end. The **headset jack** is on the opposite end, in line with the plug. The **MIC jack** is on the side: the recording cable goes there. Plugging the headset into the MIC jack is an easy mistake: you'll barely hear the call and the caller won't hear you.
>
> ![RECAP S2 setup: phone plug into the phone adapter (D), headset into the end jack (A), recording cable from the side jack (C) to the computer's adapter (B)](../assets/images/product/recap-s2-setup.svg)
>
> | | Part | Where it goes |
> |---|---|---|
> | **A** | Wired earbuds or headset, with a mic on the cable | the end jack, in line with the plug |
> | **B** | Computer adapter (stereo mic input) | your computer |
> | **C** | Audio cable (the boxed TRS cable) | from the side (MIC) jack to B |
> | **D** | Phone adapter (Lightning or USB-C), if your phone has no headphone jack | between the phone plug and your phone |
>
> Start with the earbuds. Connect your phone **last**.

**Connection details:**

1. Plug your headset into RECAP's headset jack
2. Plug RECAP into your phone's headphone jack (or Lightning/USB-C adapter)
3. **Don't connect to computer yet**

> ⚠️ **Connection order matters.** Always connect the headset to RECAP **before** plugging RECAP into your phone. When a Lightning or USB-C adapter is plugged in, your phone immediately decides how to route audio. If the headset isn't already in the chain, the phone may not recognize it as a headset setup — causing audio to route to the speaker instead. See [Connection Order troubleshooting](../troubleshooting/low-volume-noise.md#problem-audio-routes-to-speaker-or-one-ear-with-lightningusb-c-adapter) for details.

**Pass-through test:**

1. Make a test call on your phone
2. **Can you hear the caller clearly in your headset, and can they hear you clearly?**

**Results:**

- ✅ **YES** → The headset path (hearing and being heard) passed this test. The recording channels remain untested; continue to Step 3.
- ❌ **NO** → Compare with the direct-headset baseline in Step 1, then check connections, adapter and app routing. This does not identify a cause; [contact support](../support.md) if it remains unresolved.

---

### Step 3: Check Computer Compatibility (1 minute)

**⚠️ BEFORE plugging RECAP into computer, check compatibility**

**Run the device scanner:**

👉 **<https://recapmycalls.com/audio/scanner/>**

This free browser tool scans your computer's audio inputs.

**What you'll see:**

- **STEREO** → The selected capture path reports two channels. Continue to Step 4 and verify independent two-sided capture; the scan alone does not prove the complete setup works.
- **MONO** → Check that the intended physical external input and stereo recording mode are selected. A mono capture cannot preserve S2's separate channels.

If the intended input is confirmed to lack stereo MIC capture, use another supported
input or a suitable [stereo microphone interface](https://recapmycalls.com/compatible-adapters-for-recap/).
Follow the [compatibility checklist](requirements.md#compatibility-checklist)
and [two-sided test](../using-recap/making-calls.md#setup-and-two-sided-test).

**Take a screenshot** of the scanner results - helpful if you need support later.

---

### Step 4: Connect to Computer & Record (2 minutes)

**NOW connect to your computer:**

```
Phone ──→ RECAP ──→ Headset
            │
            └──→ Computer MIC IN (or USB Adapter)
```

**Connection:**

- Use the included cable to connect RECAP's MIC jack to:
  - **If STEREO input:** Computer's MIC IN port (a mic input; pink often marks one, but confirm it records two channels)
  - **If MONO input:** USB adapter's MIC IN jack → USB adapter → Computer USB port

**⚠️ Must be MIC IN (not LINE IN)**

> ⚠️ **Unplug from the phone first, then rebuild with the phone LAST.** Don't add the recording cable to a chain that's already plugged into your phone — that's the connection order problem again. Disconnect from the phone, connect headset → RECAP → recording cable, then plug into the phone last. See [Connection Order troubleshooting](../troubleshooting/low-volume-noise.md#problem-audio-routes-to-speaker-or-one-ear-with-lightningusb-c-adapter).

**Open recording software:**

**Windows:**

- Press Windows key, type "sound recorder", press Enter
- Click "Start Recording" button

**Mac:**

- Open QuickTime Player
- File → New Audio Recording
- Click dropdown next to record button → Select "External Microphone"
- Click red record button

**Make a two-sided test recording:**

Follow the [setup and two-sided test](../using-recap/making-calls.md#setup-and-two-sided-test),
including app routing and a phrase from each participant. Verify both voices at
useful levels on separate recorded channels before relying on the setup.

**Problems?**

- One-sided or no audio → [Go to Troubleshooting](../troubleshooting/no-audio.md)
- Very quiet audio → [See "Low Volume" solution](../troubleshooting/low-volume-noise.md)

---

**🎉 That's it! You're ready to record calls.**

After first-time setup, connect in the same order each time (phone last) and repeat the test after changing any device.

---

