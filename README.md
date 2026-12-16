# Visual timer

A full-screen visual countdown ("Time Timer" style) for a phone browser, followed by a free-time countdown.

1. **Start:** a green disc counts down (1 minute), then a yellow disc (2 minutes), then a solid red disc stays up.
2. **Started:** tap when the task is begun. The timer pauses and the color is locked in. Tap **Resume** to undo.
3. **Done:** tap when the task is complete. A free-time screen (5 minutes) opens in the locked color: lively for green, gentle for yellow, calming for red.

The gear on the start screen changes the times and sound. Settings are saved in that browser.

Everything is in `index.html`; there is no build step. Default times are in `DEF` (in seconds) in the script.

## Use it on an iPhone

Open https://mlbendall.github.io/visual-timer/ in Safari, tap Share, then **Add to Home Screen**. Opened from the icon, it runs full screen.
