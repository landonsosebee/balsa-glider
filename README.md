# Hand-Launched Balsa Glider

**AE 1601: Introduction to Aerospace Engineering · Georgia Tech · Fall 2024**  
**Team:** Landon Sosebee, Jason Bukofsky

<img src="media/test_flight.gif" width="420" align="right" />

**Goal:** design, test, and build an unpowered hand-launched glider that fits inside a 16" × 16" square and flies at least 20 ft. We set harder team goals: **40 ft, straight for at least 20 ft, and stable in flight.**

**Result:** the final balsa and hardwood glider flew **~80 ft** consistently once we had the throwing technique down (measured against 10 ft markers, so ±5 ft). That's 4× the requirement and 2× our own target.

<br clear="right"/>

## My role

I led the **initial fuselage and wing design** and was the designated thrower for test flights and the final flight demonstration. Testing, iteration, and analysis were split evenly with Jason.

## Design

| Initial sketch | Wing CAD | Final glider |
|---|---|---|
| ![](media/initial_sketch.jpg) | ![](media/cad_elliptical_wing.jpg) | ![](media/final_glider.jpg) |

- **Elliptical wing planform.** For a given span, it gives the lowest induced drag. Span is 14", deliberately under the 16" limit for margin. Root chord is 2.25".
- **Long, thin wing (AR ≈ 7.9).** It increases lift-producing area without adding much weight.
- **Elliptical horizontal and vertical tails**, with the wing placed slightly forward of the fuselage midpoint.
- **Materials:** balsa wings and tail on a stiffer hardwood fuselage. We cut weight-saving holes in the fuselage and used clay and paperclips as trim ballast at the nose.

The planform was inspired by a world-record free-flight glider plan ([OZ8414](https://outerzone.co.uk/plan_details.asp?ID=8414)), adapted to fit the size limit.

## Testing and iteration

<p float="left">
  <img src="media/subscale_prototype.jpg" width="48%" />
  <img src="media/hallway_test.gif" width="22%" />
</p>

*Left: subscale cardboard prototype. Right: hallway test throw.*

1. **Subscale cardboard prototype (10" span, about ⅝ scale).** Lift looked good, but it was unstable and rolled because it had no working vertical tail. Best distance was 25 ft.
2. **CG sweep.** We moved ballast and logged flight distance against CG location. Distance peaked at ~44 ft with the CG 4.5 in from the nose (near the back of the wing) and dropped off on both sides (chart below).
3. **Added an elliptical vertical tail.** That stopped the roll. The glider still turned, so we trimmed it straight with ballast placement.
4. **Flat vs. angled wings.** Flat wings (no dihedral) flew better on this design.
5. **Final build in wood.** The final CG sits 4.5 in from the nose, 1.5 in behind the wing's quarter chord.

<img src="media/distance_vs_cg.png" width="420"/>

## Lift and drag estimate

We filmed a flight and tracked the glider's position frame by frame with video analysis software (Tracker), then estimated the aerodynamic coefficients:

| Step | Value |
|---|---|
| Weight | 31 g → 0.304 N |
| Wing area (ellipse, S = π·a·b) | 0.01596 m² |
| Aspect ratio (AR = b²/S) | 7.93 |
| Average speed (2.92 m in 0.367 s) | 7.96 m/s |
| Lift coefficient (C_L = 2W / ρV²S) | **0.49** |
| Induced drag (C_Di = C_L² / πeAR, e = 0.9) | **0.0107** |

<p float="left">
  <img src="media/tracker_data.png" width="30%" />
  <img src="media/hand_calcs.jpg" width="30%" />
</p>

**Limits of this estimate, looking back:**
- The speed comes from the first 0.37 s after release, and the tracked height is still *rising* in that window. That's the launch phase, not steady gliding. `C_L = 2W/ρV²S` assumes steady, level flight (lift = weight), so 0.49 is a rough estimate rather than a measured glide C_L.
- For total drag we assumed parasite drag equals induced drag (C_D = 2·C_Di = 0.0215), which would imply L/D ≈ 23. That's high for a hand-launched balsa glider. A better approach would be to measure the glide angle from a steady part of the flight and get L/D directly (L/D = 1/tan γ).

## Final result

<img src="media/flight_day.jpg" width="420"/>

| Requirement | Result |
|---|---|
| Hand thrown | ✅ |
| Fits in 16" × 16" | ✅ (14" span, 11⅝" length) |
| No propulsion | ✅ |
| Fly ≥ 20 ft | ✅ ~80 ft (measured against 10 ft markers) |
| Team goal: fly straight and stable | ✅ |

## What I'd change
- Build a second airframe. We limited test throws because the glider was hard to repair, which limited how much we could tune it.
- Replace the clay nose ballast with a cleaner, fixed weight for a more repeatable CG.
- Measure the glide angle on a steady segment to get a real L/D instead of assuming C_D0 = C_Di.

## Files
- [`docs/Glider_Presentation.pdf`](docs/Glider_Presentation.pdf): final presentation slides
- [Narrated presentation (YouTube)](https://www.youtube.com/watch?v=pDSVWfXZ0xc)

## Tools
Hand sketching · CAD · Video flight analysis · Balsa/hardwood fabrication
