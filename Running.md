**English** · [[Türkçe|Çalıştırma]]

## Running

Run the binary and a window opens. From a console:

```bash
./transcriptor              # open the window
./transcriptor --check      # headless diagnostics (device, audio sources, models)
./transcriptor --no-window  # server only; opens your default browser
./transcriptor --port 5005
```

On Windows and Linux the app also sits in the system tray. Minimizing the
window hides it there; click the icon to bring it back, or right-click it to
start, stop or pause a recording without opening the window. Closing the window
still quits. Settings → General → System tray chooses how much of this you
want: minimize to the tray (the default), keep the icon but minimize to the
taskbar, or no tray icon at all. On Linux the icon needs a panel that shows StatusNotifierItems —
KDE Plasma does, GNOME needs the AppIndicator extension — and under Wayland,
where an app is never told it was minimized, "Hide to tray" in the icon's menu
does the hiding instead. Where no panel can show the icon, minimizing works as
it always has.

## Audio capture

- **Windows:** WASAPI loopback — any output device is recorded directly. Every
  speaker shows up in the source list.
- **Linux:** PipeWire/PulseAudio monitor sources are listed as loopbacks.
- **macOS:** the OS will not let you record system audio directly. A virtual
  output device is required:
  ```bash
  brew install blackhole-2ch
  ```
  Then create a multi-output device in Audio Settings and pick BlackHole as the
  source. The app detects it and marks it as a loopback; if it is missing, the
  UI explains why. (Microphone capture works on every platform.)

Selecting a second **microphone** in the source row mixes it into the system
audio in real time; gains and the peak limiter come from Settings.
