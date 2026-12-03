# testing-main — Experience Page update v3

Based on testing-main-experience-v2 (hologram kept as it is). One change from
BOSS's test on the hologram-with-smoke repo:

## Real-time countdown: the number is now the REAL seconds left
Before (v2): the number counted down from 15. If the load actually took
1 minute on very slow data, the number reached 1 and held there with
"Almost there..." while the files were still downloading — it still looked
stuck, just at 1 instead of at 3.

Now: the page measures the phone's real data speed and works out the real
seconds left, and shows that number:
- The speed is measured from the 3D dish download (it starts the moment the
  page opens, so there is usually a speed sample before the customer even
  taps Scan) and again from each engine file as it finishes downloading.
- Seconds left = (bytes still to download) / (measured speed), +2 seconds
  for the camera itself to start. The file sizes are fixed numbers from
  this zip: engine 1.4 MB + 1.7 MB, target photo file 886 KB (McArt),
  440 KB (MR-Pizza) or 244 KB (VegPizza).
- Slow data: the number can be big, like 45 or 60, and it counts down from
  there, one number per second. Fast data: a small number like 2 or 3.
- The number jumps to the newest real estimate whenever a file finishes,
  so if the connection gets faster or slower, the number follows it.
- The first second or two it may show 15 while the speed is still being
  measured, then it jumps to the real number.

One honest limit: the last step (the camera starting) does not report its
own progress, so if the connection gets even slower during that last step,
the number can still hold at 1 for a short while — but it shows
"Almost there..." with moving dots, so the customer can see it is still
working, and the "← Back to menu" button is always there.

## Kept from v2
- Countdown ticks once per second, holds at 1 with "Almost there..." if
  still loading, "← Back to menu" button on the loading screen (cancelling
  never shows an error or retries the camera start).
- Detach works straight away: it finishes the pop-up animation first, so
  the pizza can never vanish if Detach is tapped in the first 1.5 seconds.
  "Attach back" puts the pop-up animation back.
- Hologram disc under the pizza, unchanged. Experience screen
  "YOU ARE NOT READY FOR THIS Experience", camera opens when ready.
  Smoke button (off by default), 360° button + auto-spin. No Drag:
  Rotate/Move button. No bottom drag lines (only "Point at the dish
  photo" while aiming). Clean one-row top bar, yellow label below it.
- 3 dishes, prices, models, targets, posters, menu/cart/kitchen, libs/.

## Upload
Upload the WHOLE folder to the hologram-with-smoke repo, replacing
everything. Wait 2 minutes, then scan in Incognito. Test on slow mobile
data: watch the number start big and count down, and tap Detach the
moment the pizza appears.
