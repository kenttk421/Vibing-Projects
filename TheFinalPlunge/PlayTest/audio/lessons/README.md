# Commander Vorak — Flight Academy Voice Audio Guide

Place your recorded `.mp3` files in this directory (`public/audio/lessons/`).
When a lesson step is reached, Commander Vorak's comms HUD pops up on the middle right and plays the matching audio file.

---


## Lesson 1: VAB Basics & Rocket Design

### File: `vab-step-pod.mp3` [INSTALLED ✓][INSTALLED ✓]
- **Step Name:** Step 1: Place Command Pod
- **Voice Script:** "Welcome to the team. Let's get you started by building a basic rocket. Grab the parts on the left and place them into the build area as marked."

### File: `vab-step-tank.mp3`
- **Step Name:** Step 2: Attach Upper Fuel Tank
- **Voice Script:** "Rockets need propellant. Align and snap your first Sanguine Fuel Tank directly to the bottom node of your command pod."

### File: `vab-step-tank-2.mp3`
- **Step Name:** Step 3: Stack Second Fuel Tank
- **Voice Script:** "Reaching a stable orbit requires sufficient propellant. Stack a second Sanguine Fuel Tank directly beneath the first."

### File: `vab-step-engine.mp3`
- **Step Name:** Step 4: Attach Propulsion Engine
- **Voice Script:** "Now for raw power! Snap the V1 liquid engine to the base of the lower fuel tank to provide launchpad liftoff thrust."

### File: `vab-step-parachute.mp3`
- **Step Name:** Step 5: Mount Atmospheric Parachute
- **Voice Script:** "Safety first, pilot! Mount a parachute canopy to the nose of the capsule so you can safely splash down or touch down."

### File: `vab-step-launch.mp3` [INSTALLED ✓]
- **Step Name:** Step 6: Rollout & Launch to Pad
- **Voice Script:** "Excellent rocket craftsmanship! The launchpad crew is waiting. Roll out to the pad and prepare for ignition."

### File: `lesson-1-passed.mp3` [INSTALLED ✓]
- **Trigger:** Played when passing Lesson 1 (VAB Assembly & Pad Rollout)
- **Voice Script:** "Let's see how you do in the driver's seat."


## Lesson 2: Launch & Orbit Insertion

### File: `ascent-step-preflight-briefing.mp3` [INSTALLED ✓]
- **Step Name:** Step 1: Flight Deck & Telemetry Overview
- **Voice Script:** "Welcome, Cadet! Check your flight meters: Velocity is clickable to toggle Surface/Orbital modes, while Delta-V and Fuel show your burn budget. Press Enter when ready to fly!"

### File: `ascent-step-throttle.mp3` [INSTALLED ✓]
- **Step Name:** Step 2: Set Throttle to 100%
- **Voice Script:** "Set throttle to 100% maximum power before engine start."

### File: `ascent-step-liftoff.mp3` [INSTALLED ✓]
- **Step Name:** Step 3: Main Engine Ignition
- **Voice Script:** "Tower is clear! Press SPACEBAR to fire the V1 engine and launch straight up."

### File: `ascent-step-vertical-ascent.mp3` [INSTALLED ✓]
- **Step Name:** Step 4: Vertical Climb (Ascend to 4,000m)
- **Voice Script:** "Hold steady! Climb straight up and punch through the thick lower air before turning at 4,000 meters."

### File: `ascent-step-gravity-turn.mp3` [INSTALLED ✓]
- **Step Name:** Step 5: Initiate Gravity Turn (Pitch Eastward)
- **Voice Script:** "4,000 meters reached! Gently tap D to pitch east. Orbiting is all about sideways speed!"

### File: `ascent-step-map-briefing.mp3` [INSTALLED ✓]
- **Step Name:** Step 6: Orbital Mechanics Briefing (Map View)
- **Voice Script:** "Gravity turn initiated! Press M or click MAP to enter Map View. The red Trajectory Line shows how your ship progresses without any force while your engines drive toward orbit!"

### File: `ascent-step-apoapsis.mp3` [INSTALLED ✓]
- **Step Name:** Step 7: Target Apoapsis > 120km
- **Voice Script:** "Keep burning! Watch your Apoapsis (Ap) rise through the upper atmosphere until it reaches 120 km in space."

### File: `ascent-step-meco.mp3` [INSTALLED ✓]
- **Step Name:** Step 8: Main Engine Cutoff (MECO)
- **Voice Script:** "Target Apoapsis reached! Press X to cut engines immediately and coast out of the atmosphere."

### File: `orbit-step-coast.mp3` [INSTALLED ✓]
- **Step Name:** Step 9: Coast to Apoapsis (Click Ap to Warp)
- **Voice Script:** "Coasting to Apoapsis! In Map View (M), click your Ap marker and select "Warp to Ap (-10s)" to fast-forward straight to the burn countdown!"

### File: `orbit-step-burn.mp3` [INSTALLED ✓]
- **Step Name:** Step 10: Circularize into Stable Orbit
- **Voice Script:** "We've reached apoapsis. Switch back to ship view, aim at the horizon, and burn to circularize into orbit. Be sure to keep the G-load below 6.0 so the crew can stay conscious. You will fail this lesson if they pass out, but on a real mission, the thrust will automatically be cut and the crew can take control again once they fully recover."


### File: `lesson-2-map-view.mp3` [INSTALLED ✓]
- **Trigger:** Played when opening Map View [M] in Lesson 2
- **Voice Script:** "I have paused the simulation for you to familiarize yourself with the map view. The red trajectory line projects how you will move without any friction from the atmosphere or thrust from your engines. You can explore the system by clicking and dragging to pan, and zoom with the wheel. Press enter when you're ready to resume your climb."

### File: `lesson-2-warp-lock.mp3` [INSTALLED ✓]
- **Trigger:** Played when time warp speed exceeds 2x in Lesson 2
- **Voice Script:** "Heads up. Flight controls are locked while above 2x warp speed. The ship is coasting until you reach T minus 10 seconds till apoapsis."

### File: `lesson-passed.mp3` / `lesson-2-passed.mp3` [INSTALLED ✓]
- **Trigger:** Played when passing Lesson 2 (Simulation Certified / Passed modal)
- **Voice Script:** "Good job Cadet. There is still much to learn, but not crashing on your first flight shows real promise. Let's move on to navigating to other planetary bodies."



## Lesson 3: Orbital Mechanics & Sphere of Influence (SOI)

This is an interactive observational simulation. Cadets create maneuver nodes, adjust Prograde/Retrograde and the Time slider to shape their orbit, and click **[Confirm Trajectory]** to commit the burn instantly without manual steering.

- **Step 1:** Open Map View & Place Maneuver Node (`soi-step-create-node`)
- **Step 2:** Pull Prograde (+180 m/s) & Confirm Trajectory (`soi-step-prograde`)
- **Step 3:** Target Orbit Intercept: In/Out & PRO/RET Sliders (`soi-step-timing`)
- **Step 4:** Escape Velocity & Ignis SOI Exit (`soi-step-escape-soi`)
- **Step 5:** Target Vulpis SOI & Patched Conics Intercept (`soi-step-vulpis-soi`)
- **Step 6:** Retrograde Capture into Stable Lunar Orbit (`soi-step-capture`)



## Lesson 4: Lunar Transfer & Vulpis SOI Intercept

### File: `trans-step-create-node-1.mp3` [INSTALLED ✓]
- **Step Name:** Step 1: Open Map & Plot Ignis Departure Node
- **Voice Script:** "Welcome to navigation. Open the map and click the highlighted point on your orbit to place a maneuver node."

### File: `trans-step-plan-node-1.mp3` [INSTALLED ✓]
- **Step Name:** Step 2: Pull Slider to Prograde to Reach Vulpis
- **Voice Script:** "Now zoom out until you can see your target and start to pull the slider right to add prograde velocity until the blue trajectory intercepts Vulpis. Keep an eye on the closest approach points to help determine what changes need to be made to the node."

### File: `trans-step-align-node-1.mp3` [INSTALLED ✓]
- **Step Name:** Step 3: Warp to Maneuver Node
- **Voice Script:** "Good plot. Now click warp to node to fast forward right to the ignition point."

### File: `trans-step-burn-1.mp3` [INSTALLED ✓]
- **Step Name:** Step 4: Burn 1 — Execute Transfer Burn to Vulpis
- **Voice Script:** "Ignition. Fire at full thrust. As you get closer to your target velocity, throttle down and cut engines. The maneuver arrow may move around towards the end to correct for any inaccuracies."

### File: `trans-step-coast-vulpis.mp3` [INSTALLED ✓]
- **Step Name:** Step 5: Coast to Vulpis Sphere of Influence
- **Voice Script:** "We are breaking away from Ignis. Time warp forward until you reach Vulpis's sphere of influence."

### File: `trans-step-burn-2.mp3` [INSTALLED ✓]
- **Step Name:** Step 6: Burn 2 — Retrograde Burn into Stable Vulpis Orbit
- **Voice Script:** "Once you reach periapsis, align with retrograde and fire engines until you have a stable orbit around Vulpis."
- **Status:** **INSTALLED ✓**

### File: `lesson-3-passed.mp3`
- **Trigger:** Played when passing Lesson 3 (Lunar Transfer & Vulpis Capture)
- **Voice Script:** "Cadet, you have successfully made it to Vulpis. Now let's see if you can touch down without breaking anything."
- **Status:** **INSTALLED ✓**


## Lesson 4: Powered Surface Landing on Vulpis

### File: `land-step-deorbit.mp3` [INSTALLED ✓]
- **Step Name:** Step 1: Kill Horizontal Orbital Speed
- **Voice Script:** "Time to bring her down. Steer retrograde and fire engines until your horizontal speed drops to zero. You'll know when your horizontal speed is zero when your trajectory line is a straight line to the surface."

### File: `land-step-surface-mode.mp3` [INSTALLED ✓]
- **Step Name:** Step 2: Switch Velocity Mode to Surface
- **Voice Script:** "Good. Click the velocity gauge in the top left to switch to surface mode. This will ensure you match the spin of the surface. Vulpis's spin is relatively low, but this is not always the case."

### File: `land-step-warp-descent.mp3` [INSTALLED ✓]
- **Step Name:** Step 3: Fast-Forward Descent (Time Warp)
- **Voice Script:** "We're in free fall. Start to time warp. Your systems will automatically stop 30 seconds before contact. This is not a failsafe, but this should give you enough time to slow yourself in this scenario."

### File: `land-step-gear.mp3` [INSTALLED ✓] (Combined Steps 4–6)
- **Step Name:** Step 4: Deploy Landing Gear / Step 5: Speed Control / Step 6: Touchdown
- **Voice Script:** "Prepare for landing. Extend the landing struts, and start to feather your throttle to slow your descent to a gentle speed. Touchdown under 12 m/s should keep the rocket undamaged."
- **Note:** Steps 4, 5, and 6 share this combined audio transmission so the messages don't overlap as the lander approaches the surface.

### File: `lesson-4-passed.mp3` [INSTALLED ✓]
- **Trigger:** Played when passing Lesson 4 (Powered Lunar Touchdown)
- **Voice Script:** "Congratulations. Welcome to your first alien planet. Let's move on to atmospheric aerobraking on Thalassa."


## Lesson 5: Atmospheric Aerobraking & Landing on Thalassa

### File: `aero-step-deorbit-burn.mp3` [INSTALLED ✓]
- **Step Name:** Step 1: De-orbit Burn — Dip Periapsis into Atmosphere Corridor
- **Voice Script:** "Welcome to Thalassa. Turn retrograde and fire gently to drop your periapsis between 6 and 10 kilometers into the atmosphere."

### File: `aero-step-aerobrake.mp3` [INSTALLED ✓]
- **Step Name:** Step 2: Atmospheric Entry & Aerobraking Deceleration
- **Voice Script:** "Fast forward as you plunge into the atmosphere. Hold steady through the plasma while air drag burns off your speed. You'll see your apoapsis start to decrease. You may have to take multiple passes to de-orbit, but this is a great way to conserve fuel."

### File: `aero-step-parachute.mp3`
- **Step Name:** Step 3: Deploy Parachute Canopy
- **Voice Script:** "Speed is now safe for parachute deployment! Tap "P" to unfurl the Calming Canopy. Watch your descent rate rapidly drop to terminal velocity (~15-25 m/s)!"

### File: `aero-step-touchdown.mp3`
- **Step Name:** Step 4: Extend Gear & Soft Touchdown (< 5.0 m/s)
- **Voice Script:** "Final touchdown phase! Press "G" to extend your hydraulic landing legs. As the ocean and island surface nears, give gentle pulses of throttle with "W" to touch down under 5.0 m/s for a textbook landing!"

### File: `lesson-5-passed.mp3`
- **Trigger:** Played when passing Lesson 5 (Atmospheric Aerobraking & Landing)
- **Voice Script:** "Textbook atmospheric entry! You rode the thermal corridor and brought the capsule safely home through the plasma sheet. You're turning into a real pilot, Cadet."


## Lesson 6: Orbital Rendezvous & Intercept

### File: `rdv-step-map-review.mp3` [INSTALLED ✓]
- **Step Name:** Step 1: Open Map & Plan Orbital Rendezvous
- **Voice Script:** "Welcome back, Commander! Station Relay Beta is in a 200 kilometer circular orbit below, while your vessel is in a higher orbit. Observe both orbital paths to plan your intercept."

### File: `rdv-step-plot-encounter.mp3` [INSTALLED ✓]
- **Step Name:** Step 2: Plot Maneuver Node for Station Intercept (< 30km)
- **Voice Script:** "Place a maneuver node on your orbit ahead. Adjust the node to match the lower orbit. Once your node reaches the new orbit, you can slide the node along your trajectory line to find the closest encounter."

### File: `rdv-step-close-range.mp3` [INSTALLED ✓]
- **Step Name:** Step 3: Transfer Burn & Close Range to Target
- **Voice Script:** "Time to execute your rendezvous transfer. Burn retrograde until your trajectory intersects Station Relay Beta, then time warp until you are T minus 30 seconds to the closest encounter, where you will burn retrograde again to match the orbit of Station Relay Beta."

### File: `rdv-step-target-mode.mp3` [INSTALLED ✓]
- **Step Name:** Step 4: Switch Velocity Mode to Target
- **Voice Script:** "Close proximity achieved! Switch back to ship view, then click the Speed Gauge in the top-left HUD to toggle into TARGET mode so we can track relative velocity."

### File: `rdv-step-null-velocity.mp3` [INSTALLED ✓]
- **Step Name:** Step 5: Final Approach & Docking Port Alignment
- **Voice Script:** "Now for the final approach! Line up your vessel with Station Relay Beta’s docking port. Press 'R' to engage RCS, and feather the Arrow Keys for fine translation maneuvers to guide her into the clamp!"



---

## Academy Certification Debrief Voice Lines (Pass Screens)

Each lesson has its own unique certification debrief voice line delivered by Commander Vorak on the Lesson Passed modal:

| Lesson | Filename | Status | Spoken Voice Script |
|---|---|---|---|
| **Lesson 1** (VAB Basics) | `lesson-1-passed.mp3` | **INSTALLED ✓** | *"Let's see how you do in the driver's seat."* |
| **Lesson 2** (Orbit Insertion) | `lesson-2-passed.mp3` | **INSTALLED ✓** | *"Good job Cadet. There is still much to learn, but not crashing on your first flight shows real promise. Let's move on to navigating to other planetary bodies."* |
| **Lesson 3** (Lunar Transfer) | `lesson-3-passed.mp3` | **INSTALLED ✓** | *"Cadet, you have successfully made it to Vulpis. Now let's see if you can touch down without breaking anything."* |
| **Lesson 4** (Vulpis Landing) | `lesson-4-passed.mp3` | Pending | *"Touchdown confirmed! Not a scratch on the struts, Cadet. Controlled powered descent on an airless moon is no easy feat. Wear that landing badge with pride."* |
| **Lesson 5** (Thalassa Aerobrake) | `lesson-5-passed.mp3` | Pending | *"Textbook atmospheric entry! You rode the thermal corridor and brought the capsule safely home through the plasma sheet. You're turning into a real pilot, Cadet."* |
| **Lesson 6** (Rendezvous) | `lesson-6-passed.mp3` | **INSTALLED ✓** | *"Station keeping secured, and docking alignment locked in. Outstanding piloting, Cadet. Orbital rendezvous takes real precision."* |
