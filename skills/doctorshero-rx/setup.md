# Set up a new doctor (Mac or Windows)

## Mac

First find out what already works, and skip those steps. Give the doctor one step at a time, in plain words. Say where to look on the screen, what to press and what they should see next, as if guiding someone who can't see the screen. Wait for "done" before the next step.

### What they need
- A Mac with Apple silicon and macOS 26.5 or later. Menus may differ a little between versions.
- The Claude Duet app for Mac, from https://claude.ai/messages/get-the-app opened on that Mac.
- DoctorsHero Rx installed, with the doctor signed in. They type their own password. Never ask for it or type it.
- On Windows, use the web version. See "Windows" at the end.

### Steps for the doctor
1. **Open Claude Duet** on the Mac and sign in.
2. **Make the channel.** In the list of channels on the left, choose New channel and name it "prescriptions". Or they ask Claude in the main channel: "Make a channel called prescriptions". One channel keeps this work in one place, like one folder for one job.
3. **Turn on Computer use.** In Claude Duet, open Settings, then This Mac, and switch on Computer use. This is the switch that lets Claude see and press buttons in apps.
4. **Give the Mac's own permissions.** macOS may ask for Accessibility (lets Claude press and type) and Screen Recording (lets Claude see the window). For each one, open System Settings, then Privacy & Security, then that item, and switch on Claude Duet. If the Mac asks to quit and reopen Claude Duet, agree.
5. **Allow the microphone** when the Mac asks, so they can speak.
6. **Open DoctorsHero Rx** and make its window large. A large window shows dose, duration and food timing together, with no scrolling.
7. **Send a new message from Claude Duet on that Mac**, in the prescriptions channel, such as "Test the prescription app". After any setting change a new message is needed, because the connection comes with the message.
8. **Press Allow** on the card that asks to use DoctorsHero Rx and the full screen. Full screen is what makes whole-word typing work. The doctor leaves the mouse and keyboard alone while you type.
9. **Test on a blank page**: open the medicine panel, search one medicine, close the panel, and add no patient. Then tell them it's ready.

### Working from a phone or another computer (optional)
On the Mac, in Settings, This Mac, they turn on "Use this Mac from your other devices" and follow what it shows. The Mac must be awake, unlocked and have Claude Duet open. It may require trusted devices for the channel. Tell them before they agree that this can't be undone for that channel.

### Teach them how to speak
The fastest way is one message with everything, because each new message can make the Mac ask for permission again. Give them this pattern:

> "New prescription. Patient Rahim, 45, male, no drug allergy. Diagnosis peptic ulcer. Medicines: one, [name and strength], one in the morning and one at night, before food, two months. Two, [name], ... Advice: the peptic ulcer set. Follow up in one month."

Tips for them: say the strength, spell unusual brand names, say each dose as morning, noon, night, and say "save it" when they want it saved.

The quickest route of all is a **template**: once a common prescription is right, save it under a clear name with Draft. Next time they say "load the [name] template for this patient, and change ...".

## Windows (not yet tested)

The Mac app's screen control doesn't exist on Windows. There, Claude works in the web version of DoctorsHero Rx through the Claude in Chrome extension. Tell the doctor that this way is new and untested, and practise on "Practice Patient" first.

**What they need:** a Windows computer, **Google Chrome** itself (Edge, Brave and other browsers aren't supported), and a paid Claude plan (Pro, Max, Ultra, Team or Enterprise). On a company plan, an administrator may have to allow the extension.

**Steps for the doctor**
1. **Open Google Chrome.** Its icon is a red, yellow and green ring with a blue centre.
2. **Add the extension.** Go to the Chrome Web Store, search for "Claude", check that the maker is Anthropic, and press **Add to Chrome**, then **Add extension**.
3. **Sign in** to the extension with the same Claude account.
4. **Pin it.** Press the puzzle piece at the top right of Chrome, then the pin beside Claude. Its icon now stays in view.
5. **Open the app.** In a normal tab, not a private window, go to rx.doctorshero.com and sign in. The doctor types their own password. Never ask for it or type it.
6. **Allow Claude on that site** when the extension asks. Allow this site only.
7. **Test** on a blank page: search one medicine, add nothing, and close the search.

**While working:** read the page's text and boxes first, and use pictures only when that fails. The positions in screen-positions.md are for the Mac app and don't fit the web page. Names differ too: Quill is the AI Scribe, Lumen is PaperLab AI, Gyris is the Knowledge Hub. See "Web version" in app-map.md. A draft in the browser is not a saved prescription: that is **Save to account**, and only when the doctor asks. The doctor prints and signs.

If Chrome control isn't available, turn the dictation into a clean written prescription in the chat for the doctor to enter.

Source for the extension's needs: Claude Help Center, "Get started with Claude in Chrome", read on 25 December 2026.

## When something fails (Mac)

| What you see | What to do |
|---|---|
| "No applications are granted" | A new message ended the permission. Ask for access again and have the doctor press Allow. |
| No Mac tools at all | Ask for a new message typed in Claude Duet on the Mac. Then check Computer use and that the app is open. |
| "Written before there was a current picture" | Take a screenshot, then send the same batch in the next step. |
| "The user just moved the mouse" | Wait a few seconds, take a new screenshot, and ask the doctor to leave the mouse alone. |
| A Mac pop-up holds the keyboard | Ask the doctor to answer it. Never press it for them. |
| The app is held in the background | Release the app, then open it again for full-screen work. |
| Full screen was refused | Work in the background: one key per letter, in batches. Bengali letters can't be typed this way. Tell the doctor it is slower. |
| Typed words don't appear | Click the box once more and check that the cursor is in it. |
| The window changed size | Take a new screenshot and work out the positions again. |
| A red error or a blank page | The app has crashed and unsaved work is lost. Stop, tell the doctor, and ask them to close the app with Command and Q and open it again. Check the page before writing the prescription again. |
| A panel opened that you didn't want | Close it with its X. Look before clicking again. |

If the app has changed and the map is wrong, go by what is on the screen and tell the doctor that this skill needs an update.
