# Firefly - web version

`firefly.html` is a single, self-contained page (no libraries, no network) that revives the 1993
FIREFLY program in any modern browser, including Safari on an iPad: open the file in a browser, or
host it anywhere that serves static files.

It uses the same simulation as the Swift version in `../FireflySwift` (a JavaScript port of
`CalcFlash` and the `DrawFlies` cell state machine from `../FIREFLY.C`), with touch controls and the
original keys `c/C e/E t/T r g/G`. Tap the picture to hide the control panel.

The page opens with its own start settings: Cells around 2, Energie 100 %, Threshold divisor 6, Glow on,
firefly bitmaps, 8 steps per second, 80 x 80 fireflies. (The original FIREFLY.C started with 4, 110 %, 4
and 120 x 100 squares.) The Reset button and the `r` key go back to these start settings.

The JavaScript engine was checked against `../FireflySwift/Reference/firefly_ref.c`, the portable C
port of the original: the complete state (level and energy of every cell) matched at every tick for
ten different settings, including large neighbourhoods, extreme threshold divisors and three
different Energie values (the C reference takes an optional `energie` argument for that).

## Why "Cells around" can seem to do nothing

This is the behaviour of the original, kept on purpose. In `CalcFlash` the neighbour kick is
`(int)(0.5 + 500/d) / Thresholddiv`, where `d` is the squared distance: the window size cancels out
of the formula and only sets a cutoff. The integer rounding makes the kick 0 beyond a reach that
depends on the threshold divisor (at the start value 6 that is 9 cells, at the original 4 it is 11, at 40 only 3). A bigger window
than that changes nothing, so the hint under the control shows the largest value that still counts
at the current divisor.
