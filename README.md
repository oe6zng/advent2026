# From the First Beep to the Satellite

**Advent calendar 2026 by r³** · [Deutsche Fassung](README.de.md)

24 doors, 24 do-it-yourself projects for radio amateurs and makers. Behind each door there is a ready-made prompt: copy it, paste it into the AI of your choice, build. Every day reuses something from the day before. On 1 December a browser beeps; on 24 December your voice travels through a geostationary satellite.

**Open the calendar:** <https://oe6zng.github.io/advent2026/index.en.html> · [German version](https://oe6zng.github.io/advent2026/)

## How it works

1. Open the calendar and click today's door. Doors unlock by date; a switch at the bottom unlocks all of them.
2. Read what the project builds on and what you need.
3. Press **Copy prompt** and paste the text into an AI model.
4. Build, test, and go back to the AI with what does not work yet.

Each prompt ends with a block **"It is done when:"** with three points you can check on your bench, and asks the AI to explain how to check each of them. That turns the prompt from a wish into a small specification.

## Three stages

| Days | Stage | What you need |
|---|---|---|
| 1–9 | Just a browser | Smartphone or PC, nothing else |
| 10–19 | The Pico on Wi-Fi | Raspberry Pi Pico 2 W, operated in the browser |
| 20–24 | Up into the gigahertz | ESP32-C5, Raspberry Pi, Adalm Pluto, SX1280 |

## The 24 doors

| Day | Project | Difficulty |
|---:|---|:---:|
| 1 | CW trainer with touch paddle | ●○○ |
| 2 | Morse tic-tac-toe | ●○○ |
| 3 | Morse modem | ●●○ |
| 4 | RTTY teleprinter | ●○○ |
| 5 | Feld Hell | ●○○ |
| 6 | 5-band equalizer | ●○○ |
| 7 | Acoustics lab | ●●○ |
| 8 | RLC meter on the smartphone | ●●○ |
| 9 | Live Smith chart | ●●○ |
| 10 | Four relays on Wi-Fi | ●○○ |
| 11 | Air-conditioner remote | ●●○ |
| 12 | DCF77 clock with NTP server | ●●○ |
| 13 | SID player | ●●○ |
| 14 | Medium-wave test transmitter | ●●○ |
| 15 | 24-bit LCR meter | ●●● |
| 16 | Frequency counter to 2.7 GHz | ●●○ |
| 17 | Antenna analyzer | ●●● |
| 18 | CW transceiver for 40 m | ●●● |
| 19 | Electric-fence blanker | ●●○ |
| 20 | Signal bar | ●●○ |
| 21 | Antenna tracker | ●●○ |
| 22 | GPS frequency standard | ●●● |
| 23 | Pluto transceiver in the browser | ●●● |
| 24 | Satellite phone for QO-100 | ●●● |

## Difficulty

| | Meaning |
|:---:|---|
| ●○○ | Works with almost any AI |
| ●●○ | Needs a good model and a few rounds of rework |
| ●●● | Development project: the AI delivers a concept; finishing it takes your own experience and test equipment |

## What to expect

These prompts describe projects that came out of r³ in 2026. Some of the originals work; others have never left the desk. The prompts were written from the key data of those projects and have not been run through every model. The difficulty ratings and the tolerances in the "done when" blocks are estimates, not measurements.

Rules of thumb:

- The browser days work with most models, paid or free. Days 7 and 8 are trickier because sound-card latency and phase have to be right.
- For the Pico days, a sketch that compiles is not yet a device that works. An AI that can compile and test by itself gets much further than a plain chat.
- Days 22 to 24 are development projects with any model.

If a prompt worked for you, or did not, an issue with the model you used and what happened is welcome.

## Safety

- **Never measure components that are under voltage.** Discharge capacitors first (days 8 and 15).
- **Switch extra-low voltage only** with the relay module unless you are trained for mains voltage (day 10).
- **Transmitting requires an amateur radio licence** (days 18 and 24). Test on a dummy load first. Via QO-100, never be stronger than the beacon.
- The medium-wave test transmitter (day 14) belongs right next to the radio with a few centimetres of wire, never on an antenna.
- The fence blanker (day 19) goes in the receive path only.
- Check every circuit an AI gives you before you apply power.

## Files

| File | Content |
|---|---|
| `index.html` | The calendar in German |
| `index.en.html` | The calendar in English |
| `README.md` / `README.de.md` | This description, English and German |

Both calendar pages are single HTML files without a build step. They load only their fonts from Google Fonts. Which doors you have opened is stored in your browser and nowhere else.

## Hosting it yourself

Fork the repository and enable GitHub Pages for it, or simply open `index.en.html` from any web server. No server-side code is involved.

## Prompt instead of source code

This calendar distributes project ideas as prompts instead of finished code. The upside: a prompt is short, readable in any language, and you end up with your own variant for your own hardware. The downside: the result depends on the model and is not reproducible. That is why every prompt carries its acceptance criteria, and why day 8 links to a running original.

## Related calendars

This calendar stands on two traditions and combines them.

**Electronics calendars that build up day by day** (the model for the thread):

- The Franzis/Conrad electronics advent calendars, written for many years by Burkhard Kainka: one component and one experiment per door, ending in a circuit worth showing. The [2008 booklet](https://elektronik-labor.de/Kainka/ELO/3199%20Booklet.pdf) is online.
- Franzis radio kits as advent calendars: a [medium-wave radio](https://radiomuseum.org/r/franzis_radiobausatz_adventskale.html) and an [FM radio](https://radiomuseum.org/r/franzis_adventskalender_ukw_radio_in_24_schritten_zum_2.html) in 24 steps without soldering.

**Prompt calendars** (the model for the form):

- [ki-spot.de](https://ki-spot.de/adventskalender/): one tested AI prompt per door.
- The [Ketchum AI advent calendar 2023](https://www.ketchum.com/germany/wp-content/uploads/sites/5/2023/12/Der-Ketchum-KI-Adventskalender-2023.pdf): 24 checked prompts for office work.
- Vercel's [Advent of Prompt](https://community.vercel.com/t/advent-of-prompt/2691): 25 days of prompt themes.

**AI and programming calendars** (the neighbourhood):

- [Advent of Code](https://adventofcode.com/), the best-known programming advent calendar.
- The [AI advent calendar by DFKI and RPTU](https://ki-adventskalender.de) for school students.

What we did not find anywhere: radio and hardware projects handed out as prompts, building on each other. If you know one, tell us in an issue.

## Credits

A project from r³. Calendar and prompts were created with AI assistance (Claude).
