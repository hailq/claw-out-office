# Claw Out!

[Play the game](https://claw-out-office.anhngx.chatgpt.site)

A cartoon office game with a nail salon and six modes. Choose a boss, decorate all ten nails, then swipe or tap to clear the stress meter. Choose Zen Salon for a manicure without a scratch round.

## Run locally

Open `index.html` in a modern browser. The game has no build step or external dependencies. To serve it over HTTP, run `python3 -m http.server 8000` in this directory and open [localhost:8000](http://localhost:8000).

## Photo controls

- Drag and zoom a portrait to frame the boss.
- Use a photo of the back of one hand with fingers pointing up. Tap the five nail centers from pinky to thumb. The game mirrors the hand, then lets you decorate each nail separately.
- Photos are processed in the browser and cleared on reset or reload. Saved nail designs and win counts use browser storage when available.
