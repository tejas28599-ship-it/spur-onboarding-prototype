# Spur onboarding: connecting WhatsApp

A clickable prototype of a redesigned onboarding flow for [Spur](https://www.spurnow.com/en), made for a design assignment.

The flow is quick until it reaches WhatsApp. Connecting a number happens in Meta's window, outside Spur, and it fails if the user has the wrong access, uses a number that's already on WhatsApp, or picks an existing account. The original screens explained those checks in text beside a phone mockup. This redesign keeps what works and replaces the mockup with short videos that show exactly what to do.

## Run it

No build step and no dependencies. It's one HTML file.

1. Download the code: click **Code → Download ZIP** on GitHub, or run
   `git clone https://github.com/tejas28599-ship-it/spur-onboarding-prototype.git`
2. Open `index.html` in a browser.

The prototype opens on an overview page. The sidebar on the left jumps to any page, and **Design notes** at its foot turns the notes on or off. On narrow windows the sidebar folds into a **Screens** button.

## What's in it

| Step | Screen | Status |
| --- | --- | --- |
| 1 | Build your AI agent (plus "Other training sources") | Kept as is |
| 2 | Pick a channel | Kept as is |
| 3 | Where is your WhatsApp number today? | Phone mockup removed |
| 4 | Check your Facebook access | Redesigned: video walkthrough |
| 5 | Confirm your business details | Kept as is |
| 6 | Have the number ready | Redesigned: video walkthrough |
| 7 | Create a new WhatsApp Business account | Redesigned: video walkthrough |

Each screen has design notes: the problems found in the original screen (or what already worked), what changed and why, and what to measure. Numbered pins on the screen mark the elements each note refers to.

## How it's built

- `index.html`: all screens, styles and scripts (plain HTML, CSS and JavaScript).
- `assets/`: the workspace avatar used in the header.
- The three tutorial videos are animated in HTML and CSS with a shared player: chapters, captions, a moving cursor, highlights and zoom. In the product they'd be real screen recordings of Meta's pages with the same chapters and captions.
- Store names, emails and phone numbers in the prototype are made up.
