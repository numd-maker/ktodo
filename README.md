# 📚 Study Room (나만의 디지털 공부방)

Organize homework by subject and work through the list during a timed study session.

[Open the live demo](https://k-hto.netlify.app/)

<img src="docs/screenshots/app.png" width="860" alt="A running 25-minute session with two of four assignments checked and a half-filled progress ring.">

*A running 25-minute session with two of four assignments checked and a half-filled progress ring.*

## ✨ Features

* Add or remove assignments in four subject groups.
* Set the focus time in minutes and start the countdown.
* Check off work, watch the progress ring update and see a celebration when every task is complete.

## 🛠️ Built With

React 18, JSX, Babel Standalone, SVG and Tailwind CSS.

## How it works

React calculates the percentage from the current list instead of storing it separately. That one value drives the text and the length of the colored arc. The timer effect clears its interval when the state changes.

## Try it

Choose a subject, type an assignment and select **추가** (Add). Add a second task, check one off and press **시작** (Start). The ring reads 50% while the clock counts down.

Tasks last for the current page session. Starting the timer again uses the configured duration. The [companion React component](https://github.com/numd-maker/koreatodo) also supports editing and reset.

## Run locally

From the repository folder, start a local web server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) with an internet connection to load the external libraries.
