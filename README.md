# Friendship Card

A warm, responsive friendship card built with HTML and CSS. The page asks someone to confirm a friendship, shows a success state after a "Yes", and records both button responses through Google Apps Script.

## Features

- Elegant glass-style card design
- Soft floating-heart background
- Responsive layout for desktop and mobile
- Animated success and button states
- Optional response logging to Google Sheets or another Apps Script endpoint

## Preview

Open `index.html` directly in a browser, or serve the project locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Usage

1. Open the page and choose **Yes, absolutely ♡** or **Maybe...**.
2. Choosing **Yes** displays the success card.
3. Choosing **Maybe...** moves the button and sends a `No` response.

The current Google Apps Script URL is configured in `index.html`:

```js
const scriptURL = "...";
```

Replace it with your own deployed Google Apps Script web app URL if you want to collect responses. The request uses `mode: "no-cors"` and sends a plain-text `response` field containing `Yes` or `No`.

## Project Structure

```text
.
├── index.html
└── README.md
```

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts
- Google Apps Script
