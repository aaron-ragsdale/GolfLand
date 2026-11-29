# GolfLand

A browser-based 3D golf simulator controlled by your body. No physical club required.

## [Play GolfLand](https://aaron-ragsdale.github.io/GolfLand/)

If the link is not live yet, enable GitHub Pages under Settings → Pages → Deploy from a branch → main / (root).

## Game modes

- **TopGolf:** 18 shots, six targets, landing-based ring scoring, eight clubs, trajectory tracing and a ball-follow camera.
- **Mini Golf:** Three holes with walls, obstacles and ramps. Putt until you reach the cup.

## Controls

1. Choose a mode. In TopGolf, select a club and set your aim.
2. Test using the manual power slider and Hit ball button (or Space when a control is not focused).
3. For motion controls, enable camera and allow access. Stand facing the camera, with your full body visible, and keep the surrounding area clear.
4. Join your hands near your hips, click Calibrate ready stance and hold still until calibration finishes.
5. Hold the address stance, move hands toward your trail side, then swing across the calibrated starting position. Select handedness and adjust sensitivity as needed. Mini Golf uses a shorter putting gesture.
6. Press Next ball after a shot, or Next hole after sinking a putt.

## Technology

Three.js 0.170.0, Rapier 3D 0.17.3 and MediaPipe Tasks Vision 0.10.21. All webcam inference happens in the browser. Internet access is initially required to load libraries and the optional pose model. No API keys or backend. Range best score is stored locally; session data can be exported as JSON.

## Prototype limitations

Swing power is inferred from normalized wrist motion, not measured clubhead speed. Aim is selected manually; clubface and spin are not tracked. Physics and scoring are game approximations. The mini golf cup uses a proximity and speed test rather than a physical hole collider. Procedural course graphics are original. Browser and physical swing testing are still needed.
