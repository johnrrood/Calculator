# Shop Ballistics Calculator (Starter)

Local web app for tablets on the shop network.

## Run locally

1. Open a terminal in this folder.
2. Run:

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

3. On a tablet connected to the same network, open:

```
http://<server-ip>:8000
```

(Find the server IP with `ipconfig` or `ifconfig`.)

## Features (starter)

- Ammo library dropdown (pre-fills weight, BC, velocity)
- Manual inputs: weight, BC, sight height, barrel length, twist
- Live sliders: muzzle velocity and zero distance
- Trajectory graph (height above/below line of sight)
- Summary numbers at 100 / 200 / 300 yards

## Next steps

- Expand the ammo library
- Improve the ballistic model (or integrate a proper library)
- Add vital zone / MPBR shading
- Refine tablet layout and educational labels
- Optional: save common shop setups

This is intentionally simple so we can adjust the interface once the core behavior is right.
