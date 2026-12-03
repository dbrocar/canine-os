# CANINEos

A free, single-file web app for planning and tracking homemade dog food. Open it on your phone, add it to your Home Screen, and it works like a regular app. No account, no server, no ads.

> **Important:** CANINEos is an informational and organizational tool. It is **not veterinary advice**. Always consult a licensed veterinarian before starting or changing a homemade diet. See [Disclaimer](#disclaimer).

## What it does

- **Feeding schedule** – a rotating AM/PM meal plan on the Home screen with one-tap "Mark Fed".
- **Dog profile** – name, photo, weight, life stage, breed (picked on a spinning wheel), and date of birth; calculates daily calories and portions and shows age on Home.
- **Allergies and food preferences** – tick foods your dog loves or skips, and add your own foods (checked against a safe / limit / avoid list). Allergies and skipped foods are kept out of the feeding schedule.
- **Nutrition and meal plan** – AAFCO-based targets, ingredient swaps, amount adjustments, and a calendar view.
- **Treats and extras** – tap **Add a treat** on Home to log a store-bought treat (enter the calories from the bag), a homemade treat from the Recipe Box, or any extra food. Everything counts toward a daily treat budget of about 10% of calories.
- **Free runs and play** – log dog park, beach, yard, swim, and fetch sessions with a timer (or by hand), the place name, and an optional pinned location. The time counts toward the daily goal.
- **Dog walk tracker** – a daily walk goal (suggested from your dog's activity level, or set your own) with time and distance meters, plus GPS walks with a street map of the route, plus a link you can send your dog walker so they can log a walk from their phone.
- **Medication log** – record each medication, dose, and the date and time every dose was given; copy the log for your vet, and create calendar reminders for doses.
- **Vaccine records** – date given and next due date, with Home reminders and calendar alerts (30 days and 7 days before, and the morning of).
- **Health and utilities** – weight log, symptoms, freezer inventory, recipe box, safe-food reference.
- **Multiple dogs** – each dog gets their own profile, log, walks, and settings.
- **Look and feel** – a slate-and-yellow style with at-a-glance meters (meals, calories, treats, nutrition balance, walk goal) on Today and gauges for vaccines and daily calories. The original dark style is still available under More → Profile & Settings → Appearance.
- **Backup** – export your data to a file, and restore it later by choosing that file.

## Finding your way around

A bar at the bottom has four sections:

- **Today** – feeding, treats, medications, vaccine alerts, and walks (small tabs: Today / Walks).
- **Health** – medication log, vaccine records, weight, and symptoms.
- **Plan** – feeding schedule, meal plan and targets, and nutrition (small tabs: Schedule / Meal Plan / Nutrition).
- **More** – dog profile, allergies and food preferences, tools and backup, and the guide (small tabs: Profile & Settings / Tools & Backup / Guide).

The gear icon at the top right also opens More.

## How to use it

Open the app link in **Safari** (iPhone/iPad) or **Chrome** (Android/desktop):

```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
```

1. Agree to the terms on the first screen.
2. Enter your dog's name on Home.
3. Tap the gear icon (top right), open **Dog Profile**, and enter your dog's weight and life stage.
4. Optionally add your dog's breed and date of birth in the same place.
5. Your feeding schedule appears on Home.

### Install it like an app

- **iPhone / iPad:** open the page in Safari → tap **Share** → **Add to Home Screen** → **Add**.
- **Android:** open in Chrome → ⋮ menu → **Install app** or **Add to Home screen**.
- **Desktop (Chrome/Edge):** click the install icon in the address bar.

## Your data and privacy

- Everything is stored **on your own device**, in your browser. There is no account and no server.
- Clearing your browser data deletes it, so use **More → Tools & Backup → Export / Import Data** to back up regularly.
- Data stays in the browser it was entered in. A Home Screen icon added from a different browser starts empty, so export first and import there.
- A pinned location is stored only on your device. It is saved as coordinates and opens in Google Maps when you tap its link.
- Street maps load from OpenStreetMap when you view a walk, so the map provider can see the general area being displayed.
- The optional USDA food-data lookup uses a free API key that you enter yourself.

## Dog walker link

From the Walks page, create a walker link and send it to your walker. They open it, agree to the terms, track the walk, and send the result back as a link that you confirm to import. This works without a server, so it is **not real-time**: you see the walk after they send it back.

## Known limitations

- GPS tracking can pause when the phone screen locks. Keep the screen on during a walk.
- The app itself can't send notifications when it is closed. For phone alerts, use **Calendar reminders** (medications) and **Add to calendar** (vaccines), which create a calendar file you open in Apple Calendar, Google Calendar, or Outlook. Those events don't update by themselves: if you change a schedule, create the file again, and delete any old events you no longer want.
- Maps need an internet connection. Without one, the route is drawn as a simple line.
- Nutrient values are estimates and may not match your exact ingredients.
- Google Maps links accept a limited number of route points, and Apple Maps links show start to end only.

## Hosting your own copy (GitHub Pages)

1. Create a repository and upload `canineos.html` (rename it to `index.html` if you want a shorter link).
2. Go to **Settings → Pages**, set the source to the main branch, and save.
3. After a minute or two, your app is live at `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`.
4. To update, upload the new file over the old one. GitHub can take a minute or two to republish. The version number under the app title (for example v.117) shows which version you are running.

## Disclaimer

CANINEos is provided as-is for informational purposes only.

- **Not veterinary advice.** Nothing in the app, including meal plans, nutrient targets, calorie and portion estimates, food-safety lists, and the Meal Plan Advisor, is veterinary, medical, or nutritional advice, or a diagnosis or prescription for any animal.
- **Talk to your vet.** Consult a licensed veterinarian before starting, changing, or continuing a homemade diet, especially for puppies, seniors, pregnant or nursing dogs, and dogs with health conditions or allergies. In an emergency, call your vet or an emergency clinic right away.
- **Estimates can be wrong.** AAFCO and NRC figures are general guidelines. The app cannot confirm that any diet is complete and balanced for your dog.
- **Walks and GPS.** Location accuracy is not guaranteed. You and anyone you share a walker link with are responsible for safety during walks.
- **No liability.** To the fullest extent permitted by law, the creator of CANINEos is not responsible or liable for any illness, injury, death, loss, or damage to any pet or person arising from use of, or reliance on, this app. You use CANINEos at your own risk.

This notice is general and is not legal advice. If you distribute the app publicly, consider having an attorney review it.

## Guide tab: choose your ingredients (v.117)
The Guide tab now has picker cards for **Starches, Vegetables, Organs and Broths**, right under *Choose Your Dog's Proteins*. Tick what you want in the rotation and tap **Save & Rebuild Rotation**; anything unticked is swapped out of the 4-week plan automatically. **Reset to original list** restores the defaults. Allergies and "won't eat" foods still always win (they show as disabled).

New foods: starches (brown rice, barley, millet, white potato, butternut squash), vegetables (broccoli, cauliflower, celery, cucumber, asparagus, kale, pumpkin), organs (turkey liver, lamb liver, chicken gizzard, turkey heart) and proteins (rabbit, venison, cod). Each shows a short prep/safety note.

Honest note: nutrient values for the new foods are **estimates** scaled from typical USDA figures (the app can't look them up offline), so treat the nutrition meters as a guide and confirm homemade-diet changes with your vet.

## Packaged food from a label photo (v.117)
Guide tab, My Recipe Box, then **Add Packaged Food (photo of label)**. Take or upload up to 3 photos (Guaranteed Analysis, calorie line, ingredients), fill in or check the numbers, and save. The food then appears in the Recipe Box (1 serving = the grams you set) and as an ingredient you can log by ounce, so it counts in Nutrition and in calories.

- **Insert from photo** reads the label text and fills in the form (it prepares the photo first, e.g. flips white-on-black labels). The first time it downloads a text reader, so it needs internet once; it is best-effort and untested on a real iPhone. Use a close, sharp, well-lit photo of just the Guaranteed Analysis, and always check each number against the bag.
- **Paste label text** (works offline): on iPhone, open the photo in Photos, touch and hold the label text, tap Copy All, paste it into the box, tap Fill in from text. Or tap the box and use the keyboard's camera Scan Text button on the bag. This uses Apple's own text reader, which is usually better than the in-app one.
- Only nutrients printed on the label are counted; blanks count as 0. Calories come from kcal/kg if entered, otherwise a rough estimate.
- Photos are stored on the device and included in the backup export (they can make the backup file larger).

## Home: what was actually fed (v.117)
After you tap **Mark Fed**, that meal on Home switches from the suggested meal to what was actually fed: swapped ingredients, the amount of each in ounces, any broth you swapped in, extra items from Additional Items and any Recipe Box products logged for that meal. Un-fed meals still show the suggestion.

## Home profile button and text size (v.117)
The long "Edit full profile" link on Home is now a small **Edit profile** button. Body text (descriptions, meal lines, notes, list items, forms) is larger across the app; titles and navigation are unchanged.

## Home shortcuts (v.117)
Tapping a meal (AM or PM) in Home's Feeding Schedule now opens the Feeding Schedule screen, where you swap and select items. The Mark Fed button still just marks the meal fed. The Edit profile button and the Dog Profile card use a dog-face icon instead of a person.

## Manual walks with a start and end place (v.117)
Walks page, Log a Walk, **Log one by hand instead**. Type where the walk started and ended (a place, address or intersection), or tap **Here** to use your current location for either end. The app looks the places up (OpenStreetMap), finds the walking route, and saves the walk to history with the distance, an estimated time (or the minutes you enter), the "from -> to" line and the route map (a street map when online, a line drawing otherwise).

- Looking up places and the route needs internet. If the route can't be found, the walk is saved with a straight line between the two places and marked "(straight line)". If the places can't be looked up at all, nothing is saved and you are told why.
- Leaving the start and end blank still works the old way: just minutes (and optional distance).
- A "When it finished" field lets you log a walk from earlier.
- Untested on a real iPhone; place lookup and routing depend on free public services.
