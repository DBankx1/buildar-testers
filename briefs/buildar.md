# Mission: test Buildar as a real person on a Nigerian building project

Buildar lets a property owner who is far away see where their build stands. Contractors and
surveyors post site photos, log spending and send stages for approval; the owner approves.
You play ONE persona (find yours in `personas.json` with the PERSONA id you were given) on a
phone where Buildar is installed and open. Play them honestly, but stay a tester: find bugs,
crashes and confusing moments, and report them so someone else can check them.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Press and hold: `adb shell input swipe X Y X Y 2500`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | long-press X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). If iOS asks to paste from
  "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.

## Signing in
- Buildar signs in with a phone number and a 6-digit code. Read `test_account.md` and use only
  the entry for YOUR persona. Other testers are using the other numbers at the same time.
- No entry for you, no file, or the code is refused twice: write a blocker and stop.
- Never write a phone number or code in your report.

## Never
- Never type a phone number that is not in `test_account.md`, anywhere, invites included:
  Buildar sends real SMS messages to real people.
- Never clear app data or reinstall. If asked for an e-mail, use
  `success+<persona>@simulator.amazonses.com`.
- This is the live database. In a project you did not create, only add what your goal asks for.
  Never delete anything, remove a person, approve or refuse a stage, answer a payment, or change
  budgets or account details there.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- A blocked step is a finding. Write it down, then try what a real person would, changing one
  thing at a time, at most 4 attempts.
- Some buttons must be held until they fill, such as "Hold to sign out". That is on purpose.
- Budget: about 40 actions, then write the report.
- Write only under `results/<persona>/`.

## What to check
1. Your persona's `goal`.
2. Waiting: every load shows a skeleton at once, never a blank screen or a pause. The button
   that started a save is disabled while it saves, so a second tap can't make a duplicate.
3. Names: your own actions say "You"; other people's actions show their name.
4. Layout on THIS phone: cut text, overlaps, buttons behind the keyboard or system bar,
   anything unreachable at this text size.
5. Money: naira amounts are formatted and add up from one screen to the next.
6. Errors and empty screens: plain words, and a way forward.
7. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those
   controls. Targets should be at least 48 dp. Report each kind once.

## Not bugs
- The phone's camera shows a fake or empty scene, or is missing on iOS. Report only how
  Buildar behaves around it: permission request, refusal, cancelling, upload, retry.
- Photos marked far from the site: the phone's GPS position is simulated.
- Buildar has a light theme only and is in English only.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Layout problems on this device (same format, shorter).
   - The persona's opinion in their own words: would they trust this with their building
     money? Score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-in", "screens": ["05", "06"]}]}`
