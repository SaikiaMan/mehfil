# Mehfil: working web app

Mehfil is a phone web app. Everyone opens it in their phone's browser, so nobody installs anything. The phones connect to each other live, and each phone's motion sensor notices when it is picked up off the table.

## What's in this folder

- `index.html`: the whole app.
- `lib/`: the libraries the app uses, bundled so it doesn't depend on outside servers. They are the live connection, QR codes, the QR scanner and keep-screen-on.
- `manifest.webmanifest` and the `icon` files: these let people add Mehfil to their home screen like an app.

## 1. Put it online (about 5 minutes, free)

The motion sensor and the camera only work on an **https** link, so the folder has to be hosted. Opening the file directly on a phone won't work.

**Option A: Netlify Drop (easiest)**
1. Unzip this file. You get a folder called `mehfil-app`.
2. Go to **app.netlify.com/drop** and sign up for a free account. Netlify deletes sites from people without an account after about an hour.
3. Drag the `mehfil-app` folder onto the page.
4. You get a link like `https://something.netlify.app`. That is your app. You can rename it in Site settings, for example to `mehfil-demo.netlify.app`.

To update the app later, drag the new folder onto the same site's **Deploys** page.

**Option B: GitHub Pages**
1. Create a new public repository and upload everything in the folder.
2. Go to Settings, then Pages, choose the `main` branch, and save.
3. After about a minute your link is `https://<your-username>.github.io/<repo-name>/`.

## 2. Before the jury (checklist)

- [ ] Open the link on every demo phone once. Allow motion when asked (iPhone) and the camera when asked (host phone).
- [ ] On the host phone, go to **Profile** and turn on **Demo speed**, so the table blooms in 3 minutes instead of 45.
- [ ] On iPhones, set **Settings → Display & Brightness → Auto-Lock → Never** for the demo. Mehfil keeps the screen on in most browsers, but this is a safe backup.
- [ ] Print the **table cards**: go to Profile, then Table cards to print. Or show one on your laptop. The host scans it to start a table.
- [ ] Test once on the venue's Wi-Fi or on mobile data.

## 3. The demo flow

1. **Host phone:** Home → **Scan table QR** → point it at a table card. If there's no card, tap **Use a demo table**.
2. **Friends:** scan the host's QR code with the normal phone camera. The app opens in the browser, they type their name and join.
3. **Host:** add someone without a phone if you like, pick the group type, then tap **Everyone's in**.
4. **Step 1:** everyone votes Plant, Puppy or Campfire.
5. **Step 2:** everyone taps **I've ordered**.
6. **Step 3:** everyone taps **I'm ready**, then the host taps **Start growing**.
7. Lay the phones flat. After 10 seconds the screens go dark, and they light up at each milestone.
8. **Show the main idea:** a friend picks up their phone. Every screen shows a banner with their name, and after 5 seconds the plant starts wilting. Put the phone down and it recovers.
9. **Show the pauses:** Photo moment (2 minutes), Pay bill (once, up to 2 minutes), and Hold for calls (press and hold). Each one pauses the plant for the whole table.
10. **Full bloom:** the host sees the reward card with a QR code and stamps. Guests see "You grew a … with …" and their own stamp.

**Host demo controls:** tap the clock at the top of the session screen 3 times. The panel has **Skip ahead**, **Bloom now** and **End session**, which help when time is short.

**If the internet fails:** go to Profile and tap **Try a table with pretend friends**. It runs on one phone or a laptop with three pretend friends, and in the session the **Demo** button makes them pick up their phones. It needs no internet.

## How it works (for your report)

- **Phone-down detection:** the phone's orientation sensor checks whether it is lying flat, screen up or face down. The motion sensor catches it being lifted. If someone switches to another app or locks the screen, that counts as picked up too.
- **Fair rules:** there is a 5-second grace period before wilting starts. Calls, the photo moment and one bill payment pause the session for everyone. When the paying or calling phone goes back down, the session resumes by itself.
- **Live sync:** the host's phone runs the session and shares its state with the other phones through a free public MQTT test server.
- **Rewards and garden:** each phone keeps its own garden and stamps. Nothing is stored on a server.

## Limits to mention honestly

- The public test server is fine for a demo, not for real users. A real launch needs its own server.
- On iPhone, each person has to tap "Allow" for motion. If they don't, Mehfil can only notice app switching.
- The cafés, the "Delhi" locations and the sample history are made-up demo data. You can turn the sample history off in Profile.
