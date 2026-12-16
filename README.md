# Aditya Gym: home-screen app for iPhone

Opens full-screen from its own icon, like a normal app. No Google banner, works without internet after the first open. Your data is saved inside the app on your iPhone.

It needs a free web address once, so Safari can install it. GitHub Pages gives you one for free.

## 1. Put it online (once, about 10 minutes, on your Mac)

1. Make a free account at **github.com**.
2. Top right **+** › **New repository**. Name: `gym`. Choose **Public**. Click **Create repository**.
3. Click **uploading an existing file**. Drag in everything from this folder: `index.html`, `sw.js`, `manifest.json`, `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` and the `ex` folder (exercise drawings). Click **Commit changes**.
4. Go to **Settings** › **Pages**. Under Branch choose **main** and **/ (root)**, then **Save**.
5. Wait 1–2 minutes and refresh. The page shows your address, like `https://yourname.github.io/gym/`.

"Public" only means the app's code can be seen. Your workouts, sleep and photos never leave your phone.

## 2. Add it to your iPhone

1. Open the address in **Safari** on the iPhone.
2. Tap **Share** (square with arrow) › **Add to Home Screen** › **Add**.
3. Open it **from the new icon** and start using it there.

The icon app keeps its own data, separate from the Safari tab. Always open it from the icon.

## Keep your data safe

- **My gym › Save a backup** saves everything, including photos, to Files or iCloud Drive. Do it every week or two.
- **Removing the icon deletes the data.** **Restore from a backup** brings it back.

## Updating the app later

Upload the new `index.html` to the same GitHub repository (Add file › Upload files). In `sw.js`, raise the version (`gym-v3` to `gym-v4` and so on). Then close the app fully and open it twice. Your data stays.

## Credits

Exercise drawings: Everkinetic and wger.de contributors, CC BY-SA 3.0, via [wger.de](https://wger.de).
