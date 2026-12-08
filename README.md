# Namma Ride Chennai

## Run

Open `index.html` in a modern desktop or mobile browser with an internet connection. Three.js, Tailwind, and fonts are loaded from their existing CDNs; no build step or install is required. On a phone, choose **South Side** for passenger jobs or **Free Ride** to explore without offers.

## Controls

- **W / Up** accelerate; **S / Down** brake and hold to reverse once stopped.
- **A / D** or **Left / Right** steer. Steering returns toward centre when released.
- **Space / HB** handbrake; **H** horn; **C** camera; **T** day / dusk / night; **R** rain.
- On touch screens, hold the on-screen steering and pedal buttons; tap the utility buttons for horn, camera, time, and weather.
- The mobile HUD keeps the map at the upper-left, mission details centered at the top, and compact money/vehicle-status indicators at the upper-right. Steering and pedal targets are 56 CSS pixels on standard phones (48 px on extra-narrow landscape screens), with safe-area spacing. The MORE button exposes secondary driving utilities on narrow landscape screens.
- The lobby Garage opens vehicle selection; colour swatches repaint the selected vehicle. Settings offers Low, Standard, and High graphics quality. Tap **Cost / Money** for the fare and service rates.
- New saves start with a free blue city scooty. The Chennai auto unlocks after three completed rides or for ₹3,500; the city car unlocks after the auto for ₹9,000. Later vehicles follow the garage's displayed prerequisites.
- Go online, accept a ride, stop inside the pickup beacon, confirm the PIN, then drive to the drop beacon. The first three rides are fixed passenger routes to introduce the Chennai road network.
- Refuel or repair the equipped vehicle at a marked petrol bunk when close to it.

## Performance and scope

The existing single-file Three.js scene adapts its render pixel ratio, shadow-map size, traffic population, and rain particle count for touch devices. Low quality disables shadows and caps render resolution; Standard and High progressively raise the resolution cap. Exposure is set to 0.89 (about 15% below the previous 1.05 setting). Rain changes the road material response and reduces braking and cornering grip. The scene uses procedural geometry and generated signage rather than third-party game assets.

This is a browser-playable vertical slice built on the existing Chennai road graph, with current landmarks and market traffic focused around Porur, Vadapalani, T. Nagar, and connected arterial roads. Frame rate depends on the device and browser; profile on target Android hardware before treating 60 FPS as guaranteed. For local offline use or larger-scale asset delivery, vendor the current CDN dependencies and add a production build pipeline.
