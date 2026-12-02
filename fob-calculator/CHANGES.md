# FOB Calculator v8.1: suggested changes

This is a copy of Alan's FOB Calculator v8.1 with a few small fixes, so you can compare it with the original side by side. The fuel math is unchanged.

Original: https://alanspero.github.io/fob-calculator/

## What changed

1. **Clearer column names**
   - "Burn From Tap" is now **"Burn Tank (tap)"**. The old label read like a typo for "Tip."
   - "Left/Right Transfer Min" is now **"Left/Right Xfer (minutes)"**, so nobody reads "Min" as "minimum."
   - The status line now says "Tap a Burn Tank cell to pick the tank."

2. **No more duplicate keys**
   - The keypad had two backspace keys and two Enter keys. Now there's one of each.
   - Enter is a tall key on the right, so it's easier to hit in turbulence.

3. **Hide keypad button**
   - A new **Hide** key slides the keypad away, so all rows plus Save and Export CSV are visible.
   - A **Keypad** button brings it back, and tapping any green cell also brings it back.

4. **Version tag**
   - The title bar shows a yellow "suggested changes" tag so the two versions can't be mixed up.

## What did NOT change

- All calculations, including "tip empty" minutes. These still round **up** (92.3 shows as 93), which makes sense if the number means how long to run the pump to move all the fuel out of the tip.
- Settings, pump calibration, Save, Export CSV and Reset Flight.
- Saved data. This copy lives at a different web address, so it keeps its own separate saved data.
