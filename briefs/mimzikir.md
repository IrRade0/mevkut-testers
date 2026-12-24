# Brief: Mim Zikir (shared dhikr counter)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only the goal and the budget change (about 45 actions here).

About the app: Muslims count dhikr (short phrases of remembrance, like a digital
prayer-bead string) and see one shared total for the whole community. The
interface is Turkish on a Turkish phone and English on every other phone. The
dhikr names stay in Turkish or Arabic. Report interface text in the wrong language.

## Never do these
- On the first screen (consent) choose "Yalnızca telefonda say" / "Count on this
  phone only". NEVER choose "Kabul ediyorum" / "I agree", there or later, also not
  through Settings or the "Birlikte" / "Together" screen.
- Never use "Hesabımı ve verilerimi sil" (delete my account and data).
- Do not send the invite from the share sheet (opening and cancelling is fine).
- If the shared total ever shows a real number instead of "—" before you count
  anything, stop at once and write that first in your report: the server must be
  unreachable in this test.

## Your goal, as your persona
1. Get past the consent screen and any evening or verse screen to the home screen.
   A card "Nasıl çalışır?" / "How it works" should appear once. Screenshot it: is
   every sentence readable, are both buttons reachable? Close it with "Anladım" /
   "Got it". Then only watch for ten seconds, taking screenshots: a ring of beads
   goes down to "Zikirler", then "← Birlikte" / "Together" shows at the right. Say
   whether you understood what these two hints meant.
2. Open the dhikr list (tap the framed button or swipe up), start one, count at
   least 40 by tapping anywhere (wait 0.3 s between taps), stop for five seconds
   and check that the number comes back. Go back.
3. Add a count with a ✓ button and undo it. Long-press a ✓ and pick another number.
4. Run "Namaz sonrası tesbihat" for a few steps.
5. Open Settings (top right of the list). Tap "İpuçlarını yeniden göster" / "Show
   the tips again" and go straight back to the home screen: the card comes back.
   Does any message cover a sentence of the card? Take a screenshot at once.
6. Open "Birlikte" / "Together" (swipe left on the home screen).
7. Relaunch the app: are today's counts still there? Does the card stay away after
   you closed it?

## Android only: colour at night launch (do this last, do not skip it)
The app is dark at night and light by day, following Istanbul time, not the phone's
theme. Look for a light (cream) screen before the dark app appears.
1. `adb root`, `sleep 4`, `adb shell settings put global auto_time 0`
2. Day: `adb shell am force-stop com.mimselam.zikir`, `adb shell date -u 122509002026.00`,
   `adb shell monkey -p com.mimselam.zikir -c android.intent.category.LAUNCHER 1`,
   `sleep 12`, screenshot (the app should be light), press Home, `sleep 2`.
3. Night after day: force-stop as above, `adb shell date -u 122519002026.00`, launch as
   above, screenshot at once, then `sleep 12` and a second screenshot (dark now).
   Press Home, `sleep 2`.
4. Night after night: force-stop, launch, screenshot at once, `sleep 12`, screenshot.
Say for 3 and 4 what colour came before the app was drawn. The screen is also being
recorded, so if your screenshot came too late, say so instead of guessing.

## Report especially
Text cut off or overlapping at your text size, broken or clipped Arabic, buttons under
the system bars or the notch, touch targets too small to hit, and any moment you did
not know what to do next. If taps have no effect at all, say so in the first line.

Do not report: that the shared total shows "—" (the server is blocked in this test), or
the religious wording itself.
