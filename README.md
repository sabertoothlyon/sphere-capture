# Sphere Capture

Capture a full sphere — more than 360° — with guided phone photos, and stitch an equirectangular 360×180 environment in the browser.

**Live:** https://sabertoothlyon.github.io/sphere-capture/

![Sphere Capture](sphere-capture.jpg)

- 26 guided targets: 3 rows × 8 around, plus zenith and nadir
- Phone camera (`getUserMedia`) + device-orientation guidance, reticle, auto-capture when aligned, progress sphere map
- Desktop fallback: upload photos assigned to targets, or a synthetic sample sphere
- On-device stitch: each frame projected by orientation/FOV estimate, feather blend, exposure matching
- Export JPG/PNG equirect, inside-out 3D preview, Three.js `scene.background` / `scene.environment` snippet
- Privacy: photos never leave the device. Camera needs HTTPS; iOS asks separately for motion permission.

Limits: orientation-estimated, not feature-matched. Stand in one spot, rotate around the phone, overlap generously. The FOV slider is the main seam correction.
