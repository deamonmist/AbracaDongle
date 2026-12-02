# AbracaDongle

**Let's find out what the heck that dongle is!**

Found a mystery USB dongle in a drawer? Plug it in, and the crystal ball takes a guess at what it is: keyboard receiver, mouse receiver, headset dongle, Bluetooth adapter, SDR stick, and more.

![AbracaDongle screenshot](assets/screenshot.png)

---

## Install

You need **Windows 10 or 11** and **Python 3.10 or newer**.
If you don't have Python, get it from [python.org](https://www.python.org/downloads/). During setup, tick **"Add Python to PATH"**.

1. On this GitHub page, click the green **Code** button, then **Download ZIP**.
2. Right-click the downloaded zip, choose **Extract All**, and open the extracted folder.
3. Pick one of these:

### Option A: Build the .exe (recommended)

Double-click **`build.bat`**.
It installs what it needs, then creates **`dist\AbracaDongle.exe`**. Double-click that to run it. You can copy the .exe anywhere.

### Option B: Run it with Python

Open a terminal in the folder and run:

```
pip install pygame-ce==2.5.8 hidapi==0.15.0 pyusb==1.3.1 libusb-package==1.0.30.1
python abracadongle.py
```

---

## How to use it

1. Start AbracaDongle.
2. **Plug in your mystery dongle.** The orb notices it.
   (Already plugged in? Click **DEVICES** and pick it from the list.)
3. Click **DIVINE**.
4. If you have the device that goes with the dongle, switch it on and press its buttons while the orb is listening.
5. The orb shows its best guess: the **type**, the **name**, and **how confident** it is.
6. Click the orb (or **READOUT**) to see the full details.

| Button | Key | What it does |
|---|---|---|
| DIVINE | Space | Identify the selected dongle |
| READOUT | R | Show the full report |
| DEVICES | D | Pick from everything plugged in |
| NEW ITEM | N | Clear and start over |
| EXIT | | Close the program |

Esc closes any open panel.

---

## Good to know

- **It's read-only.** It only reads what the dongle says about itself. It never sends commands to the dongle or changes drivers.
- **The percentage is a confidence score, not a guarantee.** It shows how strongly the clues point one way.
- **Cheap dongles often hide their brand.** Many use generic chips, so the orb can tell you *what kind* of thing it is but not always *who made it*.
- **It can't tell a wireless dongle from a wired device.** A plain USB mouse looks like a mouse receiver.

### Command-line version

`dongle_id.py` does the same detection in a terminal:

```
python dongle_id.py              # wait for a dongle, then identify it
python dongle_id.py 1a2c:417c    # identify one that's already plugged in
python dongle_id.py --list       # list everything connected
```

---

## Troubleshooting

- **`build.bat` fails mentioning pygame:** run `pip uninstall pygame` and try again (it conflicts with `pygame-ce`).
- **Windows warns about the .exe:** that's common for new, unsigned programs. Click **More info → Run anyway**, or use Option B.
- **"Missing libraries" message:** run the `pip install` line from Option B.
- **No devices show up on Linux:** run it with `sudo`. Linux is not officially tested.

---

Made by **Deamonmist**.
