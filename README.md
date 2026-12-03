This is a html page built so that you can spin the roulette and choose a random flight - and lock in for the same duration as the flight duration.
The start destination is currently fixed to Bangalore.

# This is how long you'll study

A slot-machine style web page that picks a random destination outside India and shows the flight time from Bangalore (BLR).

**Live page:** https://YOUR-USERNAME.github.io/flight-roulette/

## Features

- 62 destinations, with flight times between 1 and 10 hours
- Slot-machine reel for picking the destination
- Plane animation from Bangalore to the destination box
- Pulsing red glow on the destination box after landing
- Black, white and red theme
- Table showing the odds for the next spin
- Single HTML file with no dependencies, so it works offline

## How to run

Open the live page, or download `index.html` and open it in any modern browser.

## Rules it works on:

In round 1, every destination has an equal chance. From round 2 onwards, shorter flights become less likely.

For each destination *i*:

$$x_i = T_{max} - T_i$$

where $T_i$ is its flight time in hours and $T_{max}$ is the longest flight time in the list.

Its weight in round $n$ is:

$$w_i(n) = \prod_{j=1}^{n-1} \left(1 - (k x_i)^j\right), \qquad w_i(1) = 1$$

Its probability of being chosen is:

$$P_i(n) = \frac{w_i(n)}{\sum_m w_m(n)}$$

The decay constant is $k = 0.10$ per hour.

In words:

| Round | Weight |
|---|---|
| 1 | 1 |
| 2 | (1 − kx) |
| 3 | (1 − kx)(1 − (kx)²) |
| 4 | (1 − kx)(1 − (kx)²)(1 − (kx)³) |


- The longest flight has x = 0, so its weight is never reduced.
- No probability ever reaches zero, because kx stays below 1.
- The decay piles up with each round and levels off after about 10 rounds.

## Rounds

The round count survives a page refresh. To reset it, close the tab and open the page again.

## Flight times

All flight timings are approximate (needn't be completely accurate). Can be changed.

## Customising

Edit these in `index.html`:

- `PLACES`: destinations and flight times in minutes
- `K`: decay strength (keep it below 0.12)
