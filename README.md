# Speed Coach

A phone web app that reads the hills and speed limits on your route and shows the speed that saves gas. The suggested speed is shown big and turns green when you're on it.

## Using it on an iPhone

1. Open the app's GitHub Pages link in Safari.
2. Tap **Share**, then **Add to Home Screen**. From then on it opens like a normal app.
3. Type a destination, pick it, and check the route card. It shows distance, total climb, steepest grade, and how much of the route has posted speed limits.
4. Tap **Test drive (simulated)** to watch it work without moving, or **Start drive** to use it for real. Put the phone in a dash mount; the screen stays on while the drive screen is open.

## What it tells you

| Situation | Suggestion |
|---|---|
| Flat road | Hold the limit (or a few mph under, if you set that in Settings) |
| Hill coming within ~0.3 mi | Build up to the limit now, so momentum does some of the climbing |
| Climbing | Steady throttle and let the speed sag. It only asks for gas once you drop below your climb floor (10 under the limit by default), and then only up to that floor |
| Near the top | Ease off early and let the truck roll over the crest |
| Downhill | Off the gas and let it roll up to the limit |
| Lower limit or a turn ahead | Slow down starting about 100 m (330 ft) before it |

The colors mean: **green** = on target, **white** = speed up gently, **amber** = ease off.

**The small number under the goal** is where to be 4 seconds from now, based on the grade of the road you'll cover in those 4 seconds. Going up, it asks for the same engine effort on any grade. Each 1% of climb takes about 0.22 mph/s worth of that effort, so a 5% hill gets a step about half as big as level road, and gravity adds to the step going downhill. It won't build speed you'd just brake away for a turn or lower limit ahead, and that limit is stricter at the bottom of a hill. When you need to slow down, it counts down at the rate lifting off actually slows you on that grade: faster uphill, barely downhill. It hides when you're at the goal. If the hill is about to slow you for a light, turn or lower limit anyway, it says **Lift off the gas** a little early and lets the climb do the braking.

**On a climb**, a small gray line under the message shows what building back up to the goal would cost, compared with holding your speed: about how many ounces of extra gas, and whether most of that speed would just be braked away at the top. It's a rough estimate from the truck's weight, its drag and the length of the climb that's left. You can change the climb floor in Settings → Lowest on a climb (0 to 20 mph under the limit).

**Your current speed (top right) turns red** with "easy on the gas" when you accelerate harder than about 3 mph per second (0–40 in ~15 sec). You can change that in Settings → Acceleration warning.

The speed-limit sign shows where the limit came from: **posted** (mapped from a real sign), **est. from road type** (a guess based on the kind of road), or **unknown** (your setting). Tap **−5 / +5** to correct it. Your correction sticks until the road changes.

## Vehicles

Each vehicle keeps its own saved routes, light history, drive log, settings and recent places. The app opens to the vehicle you used last. To switch, tap the **Driving … Switch** button under the title. From that menu you can add, rename or delete vehicles. Deleting a vehicle removes only that vehicle's data, and the last vehicle can't be deleted.

**Home** is the one destination every vehicle shares. Open your home address (from Recent or a search) and tap **Set as home**. Every vehicle shows a one-tap Home button, including ones you add later. Setting home doesn't change anything else; recent places stay per vehicle.

Data saved before vehicles existed belongs to the first vehicle and stays where it was. **Back up** saves every vehicle. Restoring an older backup puts its data into the vehicle you're on.

## My routes: which way has the least time at lights

1. Tap **Record a new route**, drive the way you normally go, then tap **Stop & save**. Give the route a name (like "Via Bangerter") and say where it goes (like "Work"). Routes with the same destination are compared against each other.
2. Every time you drive a saved route, Speed Coach logs your stops at lights: where, what time and day, and how long you waited. It does this automatically at lights on the map. If it doesn't know about a light, a **Stopped at a light? Tap to log it** button appears while you're stopped, and it remembers that light for next time.
3. For each destination, My routes picks a route. Once every route has 4 or more drives with mpg entered, it picks the **best average mpg** ("Use Via 5600 — about 2.3 mpg better than Via Mt View"), unless the routes are within 0.5 mpg. Until then, or on a near-tie, it picks the **least expected time stopped at lights** for the current time of day and kind of day (weekday or weekend). Routes that start where you are show first. Ones you're already at the end of are dimmed and shown last.
4. While you drive, before your routes split, it checks again using when you'll actually reach the split. If another route looks 15+ seconds better, a green tip says so. If you take the other route, it switches to that one without rerouting.

A trip only counts as complete if you actually drove most of the route. Starting a route from its far end shows a "wrong one?" warning. A stop at a turn (like a stop sign) isn't counted as waiting at the light just after it. If a route was saved while the speed-limit and light download failed, the app retries the download the next time it opens.

It needs about 8 trips per route at similar times before the picks mean much. Until then, it says "still learning," and about 1 day in 4 it suggests the route it knows least about.

Your routes and trips are stored on your phone only. Use **Settings → Back up** now and then to keep a copy.

The **light ahead** cue ("Light in 400 ft — be ready to coast") comes from traffic lights on OpenStreetMap. It doesn't know what color the light is.

## End of a drive: grade and truck numbers

When you arrive (or tap **End**), a summary shows your **grade**: the share of moving time you followed the coaching. That counts time on target, easing up or easing off toward the goal, sagging on climbs and rolling downhill. Being under the goal without building speed gets half credit, since it doesn't waste gas. Being above the goal without easing off, and hard accelerations, count against you. Older drives are re-scored with this rule. A is 90% and up, B is 80%, C is 70%, D is 60%. Time stopped isn't graded.

Then enter the numbers from your truck's trip display: **distance** (prefilled from GPS), **average mpg**, and **odometer** (prefilled as your last odometer plus this drive). Reset the truck's trip meter at the start of each drive so its average covers just that drive. **Skip the numbers** still keeps the grade.

The outside temperature is logged with each drive automatically, because cold mornings lower mpg on their own. After a route recording, it asks for mpg too.

The **Drive log** lists past drives with mpg, grade, distance, temperature and odometer. Averages are shown separately for each destination (To Work, To Home and so on), because uphill vs downhill and morning vs afternoon change mpg far more than driving style. With 6 or more drives in one direction, it also compares the mpg of the higher-graded and lower-graded halves. Tap one to fix a typo or delete it. The log's averages are weighted by distance. Each saved route also shows its own average mpg. Test drives show a grade but never save anything.

## Where the data comes from

All of these are free and need no account or key:

- Destination search: [Nominatim](https://nominatim.org) (OpenStreetMap)
- Route: [OSRM](https://project-osrm.org) public server, with the OpenStreetMap routing server as a backup
- Speed limits and traffic lights: OpenStreetMap `maxspeed` and `traffic_signals` tags via the [Overpass API](https://overpass-api.de)
- Elevation: Copernicus DEM GLO-90 via [Open-Meteo](https://open-meteo.com)

Map data © OpenStreetMap contributors.

## Limits

- Suggestions only. Always follow posted signs and traffic.
- OpenStreetMap is missing speed limits on many roads, and some mapped limits are wrong.
- The elevation data has a 90 m grid, so short dips and bridges are smoothed out.
- It needs signal to load a route. It doesn't run in the background, so keep it on screen.

## Files

- `core.js`: the logic for routes, hills, speed limits, and the suggested speed (no UI)
- `app.js`: the screens, GPS, voice cues, and the test-drive simulator
- `index.html`, `style.css`, `manifest.webmanifest`, `icons/`: the page and the home-screen install files
- `test/`: `node test/core.test.js` (logic) and `node test/ui.test.mjs` (full app in headless Chrome with the services faked)
