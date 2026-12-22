<p align="center"><img src="icon.png" width="128" alt="ScanToPrint 3D icon"></p>

# ScanToPrint 3D

Turn a real object into a 3D-printable project: scan it with your iPhone, and open it in Bambu Studio.

> **Status:** in development. Not yet available on TestFlight or the App Store.

## How it works

1. **Scan** the object with your iPhone. On-screen steps guide you around it.
2. **Check** the model on the phone: size, a flat base and whether it needs supports.
3. **Send** it to Bambu Studio as a `.3mf` project (or a plain `.stl`).
4. **Optional, for more detail:** send the photos to your Mac over Wi-Fi. The Mac builds a finer model and opens it in Bambu Studio.

## Features

- Guided scanning, with the model built on the device
- Real-world sizing: measure one side and the model scales to match
- Automatic fit to the printer's build volume
- Flattens the bumpy underside that scans usually have
- Finds overhangs and turns on tree supports
- 3MF projects set up for the Bambu Lab P2S
- Filament library: record your spools and what's loaded in the AMS
- Multi-color painting from the scan's colors (experimental)
- iPhone to Mac over your local network, with no cables or codes

## What you need

| | |
|---|---|
| iPhone | iOS 18 or later, on a model that supports Apple's Object Capture (Pro models with LiDAR) |
| Mac (optional) | macOS 15 or later, able to run Object Capture |
| Printer | Projects are set up for the Bambu Lab P2S with AMS. STL files work with other slicers and printers |

## Getting started

### On the iPhone
1. Tap **New Scan** and allow camera access.
2. Center the object, adjust the box to fit it, then tap **Start Capture**.
3. Walk slowly all the way around. Add a pass at a different height for better results.
4. Tap **Finish and build model** and keep the app open.
5. Set the real size if you like, then tap **Send Bambu project (.3mf)**.

### With the Mac
1. Open ScanToPrint on the Mac and keep it open. Both devices need to be on the same Wi-Fi.
2. On the iPhone, open a scan, tap **Prepare photos for Mac**, then **Send to Mac over Wi-Fi**.
3. The first time, click **Allow** on the Mac.
4. The Mac builds the model and opens it in Bambu Studio. Finished files are in `Downloads/ScanToPrint`.

## Tips for a good scan

- **Matte, textured objects work best.**
- **Shiny, white or plain objects are hard.** They can come out with dents or holes. A temporary matte coating (such as scanning spray) or small bits of tape for texture can help.
- Use soft, even light and a plain surface the object stands out from.
- Always look over the model in your slicer before printing.

## Privacy

Models are built on your own devices. Photos sent to your Mac go directly over your local network, encrypted. The app has no account and no server of its own.

---

© Jim Britt. All rights reserved. This page describes the app; the source code isn't published.
