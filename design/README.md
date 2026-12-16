# Screen designs

High-fidelity mockups of the Wait a Minute flow, made as a Claude design canvas.

Live canvas: https://claude.ai/artifact/BLsP3G7qhYeyXAsue8nnFH

| File | Screen |
| --- | --- |
| `Main.dc.html` | Screen 1: "circuit-breaker" input (upload / paste tabs, exposure selector, CTA) |
| `Verdict-High.dc.html` | Screen 2: triage card, High risk verdict, evidence columns, action plan by exposure |
| `Verdict-States.dc.html` | The three calibrated verdict banners (High risk, Suspicious, Likely legitimate) |
| `Edge-Cropped.dc.html` | Edge case: blurry or cropped screenshot, sender not visible |
| `Edge-Injection.dc.html` | Edge case: prompt injection text hidden in the message |
| `canvas.json` | Canvas layout: artboard positions, sizes and titles |

These files are a snapshot of the canvas. They load a canvas runtime (`support.js`) that is not in this repo, so open the live canvas link to view or interact with them. Use them as the visual reference for the Streamlit build.
