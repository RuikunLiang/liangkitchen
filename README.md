# Kitchen

A white, landscape-first recipe viewer for a countertop iPad. React 19 and Vite serve three views. The local catalog runs with no keys, accounts, microphone access or external image requests.

## Run locally

Use Node 22.12+ and npm.

```sh
npm ci
npm run dev
```

Use **Cook this** to start at the checklist. Tap a row to mark it ready. Swipe left or right on the photo or instructions to advance or go back. Keyboard arrows work too. Finish returns to the menu. Escape backs out one view.

Home rotates after 6.5 seconds of inactivity. The current recipe stays open during a catalog refresh. Timer pills count down against an absolute deadline, survive slide changes and show a visual alert at zero. Timers and checkmarks are session state. Reloading clears them. Use a separate alarm for background or locked-screen alerts.

## Build and check

```sh
npm test
npm run build
npm run preview
```

With preview running at http://localhost:4173, run the following in another terminal.

```sh
npx playwright install chromium webkit
npm run test:browser
```

The browser suite checks menu filters, synthetic swipes, ingredient taps, timer controls, image loading, every recipe at 1024×768 and 1366×1024, and a narrow home layout. The Chromium pass also checks the service worker offline. Set KITCHEN_URL for a different preview URL.

## iPad installation

Serve the contents of dist/ at the root of an HTTPS origin. The build generates a service worker that caches the shell, icons, and local photography. Open the address in Safari, let it finish loading, then use Share → Add to Home Screen. In production, close all open copies and relaunch to activate a newly installed service worker. The local HTML preview is for trying the interface and does not install a service worker.

Screen wake lock is best effort. Confirm the screen remains awake after switching apps, test both swipe directions, and check legibility on the actual stand. If Safari releases the lock, check iPad Auto-Lock and power settings.

## Optional Base44 catalog

The checkout is unlinked. No remote resources are created by dev, build or preview. Use Vite build command `npm run build` and output folder `dist` on a static host. No Git remote is required.

1. Apply base44/entities/Recipe.jsonc to the intended Base44 app. The schema allows public reads of verified records and limits writes to admins. Review those permissions before using it for private content.
2. To populate the entity, supply BASE44_APP_ID and BASE44_ADMIN_TOKEN to a local shell from your secret manager. The token must be an app user token with the admin role. Run `npm run seed` once. It skips existing seed slugs. Never expose the token in client code, a VITE_ variable, or Git.
3. Copy .env.example to .env.local and set VITE_BASE44_APP_ID to the public app ID. Rebuild. The client loads verified rows in creation order, using bundled recipes when offline, unconfigured or empty. External image URLs should use HTTPS. Seed paths refer to the bundled public/images files.

Base44 manages id and created_date. The seed script maps the local id to slug. New remote records default to unverified until manually reviewed. Check ingredient labels for dairy before approving each recipe. A verified flag records a human decision, it cannot check a product label. The ingredient counts represent checklist rows, sometimes grouping related seasonings. The recipe quantities and steps are original adaptations of the supplied summaries. Dish images are AI-generated illustrations.

## Voice integration boundary

src/lib/voiceTools.json contains the four supplied function definitions. src/lib/voiceController.js validates their arguments and exposes an injectable session. The default app never opens a microphone or makes an OpenAI request.

Pass a function as the voiceTransport prop to App. It receives an object with tools, systemPrompt, getContext, onCall, and onStatus. Return a synchronous cleanup function to stop recording, close the session and cancel outstanding work. Start capture only after a user gesture and permission. Call getContext() for the current recipe, slide and catalog titles. Report listening, thinking, speaking or idle. Pass individual tool calls to onCall(), for example

```js
onCall({ name: 'navigate_step', arguments: { direction: 'next' } })
onCall({ name: 'start_timer', arguments: { minutes: 3, label: 'Noodles' } })
```

The dispatcher supports OpenAI function envelopes and JSON-encoded arguments. Slide zero is the ingredients list. A valid speak_answer uses browser speech synthesis without changing screens. Keep the OpenAI secret on an authenticated server. Before enabling live answers, enforce the dairy-free policy on that server and test the speech session on the target iPad. Argument validation alone does not check the dietary content of free text.
