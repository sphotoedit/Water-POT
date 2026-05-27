# 🚰 Smart Water Pump Timer - Project Documentation

## 1. Project Overview
The Smart Water Pump Timer is a lightweight, mobile-first web utility built to eliminate water overflow, utility waste, and kitchen flooding caused by manual water pump operations. Tailored specifically for traditional clay storage pots, this application provides an interactive visual dashboard that lets users match their physical water levels, auto-calculate countdown offsets, and receive unmistakable audio alerts upon completion.

---

## 2. Why This Project Was Created (The Core Problem)
Traditional household water pumps are highly efficient but lack automated shut-off mechanisms. When refilling storage vessels like clay pots:
* **The Problem:** Users frequently get distracted by other chores while the pump is running, leading to severe water overflow, messy cleanups, and wasted electrical energy.
* **The Solution:** This app introduces a simple, smart, and localized solution. By mimicking the exact structural design of a household pot and combining it with a responsive countdown engine, it acts as a reliable supervisor that rings an alarm the exact second the vessel reaches its maximum capacity.

---

## 3. How to Use the Application

1. **Observe Your Pot:** Take a quick look at how much water is currently sitting inside your real-world clay pot.
2. **Synchronize the UI:** On your phone screen, slide your finger up or down across the digital pot. Move the waterline until the percentage badge matches the estimated volume of your physical pot (e.g., if it is roughly a quarter full, drag it to 25%).
3. **Configure the Speed (Max Time):** The "Max Time" field indicates how many minutes your specific pump takes to fill your pot from completely empty (0% to 100%). The default is set to 6 minutes, but you can tap the number to adjust it to match your household setup.
4. **Initiate Refilling:** Turn on your physical water pump and simultaneously tap the blue "START PUMP" button on your phone.
5. **Monitor Progress:** The application will transition into active mode, showing a live reverse countdown while the digital blue water gradually fills up into the transparent top neck of the pot.
6. **Shut Down:** Once the clock hits 00:00, a loud, piercing digital wrist-watch alarm will sound ("Beep-Beep... Beep-Beep..."). Turn off your physical pump and tap the red "STOP PUMP & SILENCE" button to reset the app.

---

## 4. Under the Hood (Technical Architecture)

### A. Reverse Time Scaling Logic
The application doesn't simply run a rigid timer. It reads the remaining empty space in your pot and rescales the clock instantly using this core equation:

   Remaining Time = Max Time × (1.0 - (Current Water Level / 100))

For example, if your Max Time is 6 minutes (360 seconds) and you adjust the initial slider to 30%, the engine calculates that the pot only requires 70% more fluid. It automatically adjusts the timer to run for exactly 252 seconds (4 minutes and 12 seconds).

### B. Responsive Vector Silhouette (SVG)
The pot UI is constructed using native Scalable Vector Graphics (SVG). Rather than a static picture, the pot is a mathematical vector path with a built-in `clipPath` stencil. A fluid blue rectangle moves upward programmatically behind this stencil. The top mouth and flared neck are deliberately rendered with high transparency, giving users clear visual cues as the fluid reaches full capacity.

### C. Pure JavaScript Sound Synthesizer
To maximize reliability on mobile devices and eliminate dependencies on network connectivity or external `.mp3` hosting, the alarm relies entirely on the browser's native Web Audio API:
* It spins up a temporary electronic audio node directly inside the device processor.
* It plays a 4000 Hz square audio wave—the exact frequency engineered into classic digital wristwatches.
* It uses a rapid volume envelope cycle to execute a crisp double-beep sequence every second, cutting through household ambient noise perfectly.
