# DoctorsHero Rx

Speak a prescription and Claude fills it in the DoctorsHero Rx app on your Mac. It can also help with SOAP notes, patient handouts, medical certificates, examination findings, calculators and meal plans that use weight and lab results. You check everything, print it and sign it.

## Who it is for

Qualified doctors who already use DoctorsHero Rx. It is a writing assistant, not a medical adviser. It does not diagnose, choose treatment or replace your own checks.

## What you need

- A Mac with Apple silicon and macOS 26.5 or later
- The Claude Duet app for Mac, with Computer use turned on in Settings, This Mac
- DoctorsHero Rx installed and signed in with your own account

If Claude already works in your web browser, it can use the web version of DoctorsHero Rx there. This way has not been tested yet, so practise on a made-up patient first. Without either one, Claude turns your dictation into a written draft for you to enter.

The plugin does not install anything or change any setting on your computer. Computer use is off until you choose to turn it on yourself.

## Set up

1. Install this plugin in Claude.
2. Open Claude Duet on your Mac and make a channel called "prescriptions".
3. Open DoctorsHero Rx and type: "Check that DoctorsHero Rx is ready". Claude asks for access to that app, and you press Allow or decline.
4. Practise on a made-up patient before using it for a real one.

## Try it

- "Check that DoctorsHero Rx is ready."
- "New prescription. Practice patient Rahim, 45, male, no drug allergy. Diagnosis peptic ulcer. Omeprazole 20 mg, one in the morning and one at night, before food, one month. Follow up in one month."
- "Load my peptic ulcer template, change the duration to two months, and read it back to me."
- "Make a certificate: sick leave, seen today, three days, do not show the diagnosis."
- "Record creatinine 1.8 and potassium 4.6, then make a meal plan for diabetes and kidney disease."

## Safety

- Claude asks when a drug name, dose or allergy is missing or unclear.
- It reads the whole prescription back before saving, and saves only when you ask.
- It never signs. It prints or shares only when you ask for that step.
- Claude can mishear or pick a wrong line, so check every medicine, strength, dose and duration yourself.
- The app's interaction and alert screens can miss problems or be wrong.
- Some calculators in the app give no answer or a misleading one. Claude is told which ones to avoid.
- Meal plans are suggestions from published guidelines. You or a dietitian decide. No guideline covers liver and kidney disease together.
- Much of the app map has not been checked on screen yet, so Claude goes by what the screen shows.

## If something doesn't work

- **Claude says it has no access to the app:** send a new message from Claude Duet on the Mac, then press Allow.
- **Claude can't see the Mac at all:** Computer use may be off, or DoctorsHero Rx closed. Claude can still write a draft in the chat.
- **Typing stops halfway:** leave the mouse and keyboard alone, then ask Claude to continue.
- **A button isn't where Claude expects:** the app may have changed. Ask Claude to go by what is on the screen, and report it through Support below.

## Privacy

The plugin is written instructions only. It contains no program, server, tracking or data collection of its own. To work, Claude looks at pictures of the DoctorsHero Rx window through Claude Duet, or reads the web version in your browser, so patient details shown there are processed by Claude under your Claude account's terms. Some DoctorsHero Rx features, such as AI Scribe, send details to outside AI services, sometimes with the patient's name. The plugin tells Claude never to start those: only you can press them. Follow the privacy rules that apply to your practice.

## Support

For help or to report a problem, email modernmediks@gmail.com or drhelaluddin@doctorshero.com. Please leave patient details out of your message.

## Licence

MIT. See LICENSE.
