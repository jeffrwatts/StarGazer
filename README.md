# StarGazer

An Android app for planning a night at the telescope: what's up tonight, where to point, and
when the interesting events happen.

I built it from October 2023 to October 2025, before agent-driven coding. I wrote most of the
code myself; ChatGPT helped with some of the Jetpack Compose work. It is the predecessor
to [AstroPlanner](https://github.com/jeffrwatts/AstroPlanner), which rebuilds the idea for
Android and iOS with Kotlin Multiplatform and an agent-driven workflow.

## What it does

- **Sky tonight:** deep-sky objects and planets for your location and time, with objects below
  the horizon shown differently.
- **Object details:** altitude through the night, with images from NASA's SkyView.
- **Jupiter:** positions of the Galilean moons, moon and shadow events during the night, and
  Great Red Spot transit predictions.
- **Variable star planner:** variable stars to observe tonight, with details and links to the
  AAVSO.
- **Telescope setup tools:** stars for polar alignment (filtered by local hour angle, so stars
  whose declination is near your latitude don't throw it off) and for collimation, an
  altitude/azimuth tool, and a field-of-view view.
- **Background updates:** WorkManager jobs refresh the object and variable star catalogs and
  download images.

## How it's built

Kotlin with Jetpack Compose (Material 3), Hilt for dependency injection, a Room database for
the catalogs, WorkManager for background updates, Coil for images, and a small server
([StarGazerServer](https://github.com/jeffrwatts/StarGazerServer)) with data prepared in
[StarGazerData](https://github.com/jeffrwatts/StarGazerData).

| Package | Contents |
|---------|----------|
| `ui` | One package per screen, each with its ViewModel |
| `data` | Room database, DAOs and repositories for objects, stars and variable stars |
| `network` | APIs for the StarGazer server and NASA SkyView |
| `workers` | Catalog and image update jobs |
| `utils` | Astronomy calculations and time handling |

## Status

Replaced by AstroPlanner. Kept as the record of how the app started; about 200 commits over
two years.
