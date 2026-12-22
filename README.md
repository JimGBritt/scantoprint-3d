<p align="center"><img src="icon.png" width="128" alt="ScanToPrint 3D icon"></p>

# ScanToPrint 3D

Turn a real object into a 3D-printable project: scan it with your iPhone, and open it in Bambu Studio.

> **Status:** in development. Not yet available on TestFlight or the App Store.

## See it

<p align="center"><img src="images/preview-3d.gif" width="300" alt="A scanned figure turning in the iPhone 3D preview"></p>

**On the iPhone:** your scans, the result screen, and sending to the Mac.

<p align="center">
<img src="images/iphone-home.png" width="240" alt="Home screen with New Scan, Filament library and saved scans">
<img src="images/iphone-prepare.png" width="240" alt="Result screen with sharing, multi-color and Prepare photos for Mac">
<img src="images/iphone-send.png" width="240" alt="Sending photos to the Mac over Wi-Fi">
</p>

**On the Mac:** waiting for the iPhone, then receiving.

<p align="center">
<img src="images/mac-ready.png" width="410" alt="Mac app ready for the iPhone">
<img src="images/mac-receiving.png" width="410" alt="Mac app receiving photos from the iPhone">
</p>

**In Bambu Studio:** the finished model, ready to slice.

<p align="center"><img src="images/bambu-studio.png" width="830" alt="The scanned figure on the build plate in Bambu Studio"></p>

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

## ⚠️ Before you scan: what can go wrong

The app builds models from photos. If a surface gives the camera nothing to lock onto, the model will be wrong, and no setting can fully repair it.

| Object | What you may see | What helps |
|---|---|---|
| **Glossy or shiny** (glazed ceramic, polished metal, gloss paint) | Holes, tunnels through walls, dents, lumps | A temporary matte coating such as scanning spray; soft, indirect light |
| **White or one plain color** | The same holes and missing patches | Add temporary texture: small bits of tape or removable dots |
| **Transparent** (glass, clear plastic) | Large parts missing or badly distorted | Coat it completely, or choose another object |
| **Very thin parts** (wires, antennae, blades, thin handles) | Parts missing, broken off or thickened | Check them in your slicer; they may not print |
| **The underside** | A rough or guessed shape. The app flattens the bottom, which can leave a ragged edge at the base | Flip the object for a second pass when the app offers it |
| **Deep hollows and tight gaps** | Filled in or lumpy | Add a higher pass that looks down into them |

Shiny or smooth objects often can't be flipped, because the scanner can't match the two sides.

**Always inspect the model in your slicer, from every side, before you print.** A model can slice without errors and still have holes or shapes the real object doesn't.

## Tips for a good scan

- Matte, textured objects work best.
- Use soft, even light and avoid glare and hard shadows.
- Put the object on a plain surface it stands out from, and don't move it during a pass.
- Walk slowly, and make more than one pass at different heights.

## Privacy

Models are built on your own devices. Photos sent to your Mac go directly over your local network, encrypted. The app has no account and no server of its own.

---

The figure shown is a collectible used as a test object. Halo and Master Chief are trademarks of Microsoft; this app is not affiliated with Microsoft or Bambu Lab.

© Jim Britt. All rights reserved. This page describes the app; the source code isn't published.
