# Smash Park

A kid-friendly driving game that runs in your web browser. You can drive, jump, crash and fix the car. There's nothing to install.

**Play it:** https://averexs.github.io/smash-park/

## What's in it

- Three cars: Racer, Pickup and Monster truck, with seven paint colors.
- Three speed settings: Gentle (about 30 mph), Normal (about 60 mph) and Turbo (about 100 mph).
- A stunt park with jumps and a table-top, plus a crash zone with crate walls, crate towers, barrels and a concrete wall.
- A bowling lane with giant pins, bumpy hills, and a road loop around the whole map.
- Cars dent where they hit things. One button fixes them, and the car keeps driving no matter how damaged it gets.
- Chase, far and hood camera views.

## Using a racing wheel

1. Open the game in **Chrome or Edge**, in its own tab.
2. Plug in the wheel and press a pedal, so the browser can see it.
3. On the menu, click **Set up my wheel** and follow the prompts. It takes about 30 seconds: hands off, turn right, press gas, press brake, then pick a "fix car" button and a "camera" button.
4. Check that the bars on the menu move when you use the wheel and pedals. Use the **Steering** slider if steering feels too twitchy or too slow.

The setup is saved in that browser. After that, holding the gas pedal on the menu starts a drive.

Xbox and PlayStation controllers work without setup:

- Left stick steers.
- Right trigger is gas and left trigger is brake.
- A is the handbrake, X fixes the car and Y changes the camera.

Browsers can't send force feedback to a wheel, so the wheel won't push back.

## Keyboard

| Key | Action |
| --- | --- |
| Arrows / WASD | Drive |
| Space | Handbrake |
| R | Fix car |
| C | Change camera |
| B | Back to start |
| Esc | Menu |

Once the car has stopped, holding the brake makes it reverse.

## How it's built

The whole game is a single `index.html` file. It uses [three.js](https://threejs.org/) r128 from cdnjs for 3D graphics, and the browser's Gamepad API for wheels and controllers. When you push to `main`, a GitHub Actions workflow publishes the game to GitHub Pages.
