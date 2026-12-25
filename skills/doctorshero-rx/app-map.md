# DoctorsHero Rx: map of the app

Mapped on 25 December 2026 for the Mac app. **Bold** is the exact wording on screen. Lines marked (not confirmed) were worked out and not seen on screen. If the screen differs, go by the screen and tell the doctor that the map needs an update.

## Which file to open

| The doctor wants | Open |
|---|---|
| A score or calculator | map-calculators.md: read the first part, then search for the tool's name |
| An examination finding | map-examinations.md: read parts 1 to 5 and 21, then the system |
| A setting, layout, letterhead or print change | map-settings.md |
| A topic in the book pages (Knowledge Hub) | map-knowledge.md |
| A meal plan | "Medical Diet Planner" below, with meal-plan-rules.md |
| SOAP note, handout, certificate, referral | "Documents" below, with documents-guide.md |
| Dictation inside the app | "AI Scribe" below |
| Windows | "Web version" below |

Load only the part you need. The calculator and examination files are long: search them for the name.

## Fastest routes

| Task | Route |
|---|---|
| Weight and height | Add Patient or Edit Patient form, Height and Weight boxes. Then check that both also show in the planner. |
| A lab result | Patient on the page > **Reports** > **Record investigation result** > type the test > pick it > type the value and unit > **Save result**. **Upload Lab Report** is the tab beside it. |
| One spoken examination finding | **Search or type examination...** box under On Examinations. Click a line with a plus to add it, or type your own words and press Return. Don't pick **Weight** or **Height** there: it adds the bare word with no value. |
| A mostly normal examination | **Quick Exam**: tick the abnormal findings first, then **Rest of exam normal**, then look for contradictions |
| A specialist finding | **All systems** > **Find a system or field** > type it |
| A meal plan for one illness | Documents & diet > Meal plan > **Smart Diet Plan** |
| A meal plan for two or more illnesses | Documents & diet > Meal plan > **Oral Meal Plan**, and tick each one |

**Vital signs trap:** the Weight box under Examination > General can keep only the last digit typed (82 became 2 in testing). Use the patient form or My Exam, then read weight, height and body mass index back. Body mass index did not update after a correction in My Exam, so work it out yourself: weight in kg ÷ height in metres ÷ height in metres.

## Medical Diet Planner

**Open:** prescription page > **Documents & diet** > Meal plan or Ramadan diet, or right-hand strip > **Meal Plan**. This is the version to use: it reads the page.
The separate **Meal Planning** item in the left menu (Select patient) uses only the saved patient record: age, sex, weight, height, long-term conditions. It has no page medicines, no visit allergies, no creatinine and no Add to Rx.

Tabs: **Smart Diet Plan**, **Oral Meal Plan**, **Tube Feeding / IV**, **Ramadan Diet**.

### What reaches the planner from the prescription page

| Item | Smart | Oral | Tube / IV | Ramadan |
|---|---|---|---|---|
| Weight, height | Yes | Yes | Yes | Yes |
| If weight missing | Blank, **no diagnosis or lab limits at all** | 60 kg, no warning | 60 kg, no warning | 60 kg, amber note |
| If height missing | 165 cm | 165 cm, no warning | 165 cm, no warning | 165 cm, **not mentioned in the note** |
| Age (if missing) | Yes (40) | Yes (55) | Yes (55) | Yes (55) |
| Sex | Yes | **No, always starts Male** | **No, always starts Male** | Yes |
| Diagnosis | Yes, as limits; only diabetes also picks the profile | Yes, ticks chips | Yes, ticks chips | Yes, ticks chips |
| Medicines | Yes, food advice | Yes, warnings | Yes, warnings | Yes, warnings |
| Allergies | Yes, but swap / add lists still show those foods | Yes, foods removed | Warns only, not removed | Yes, foods removed |
| Recorded lab results | Yes | Yes | Shown; do not change the feed | Yes |
| Creatinine box | No box | **Usually blank: type it** | **Usually blank: type it** | **Usually blank: type it** |

#### Where each must be entered
- **Weight, height**: the first one found is used.
  1. The saved patient record (Add / Edit Patient window).
  2. The Weight and Height boxes in On Examinations.
  3. Examination text written exactly like "Weight: 72 kg" and "Height: 170 cm".
  - The patient record wins, so an **old saved weight can beat today's**.
  - "Wt 72" or "72 kg" typed or dictated as plain text is not read.
  - Pounds in the examination box are read as kg. Enter kg.
  - For a brand-new patient, weight typed in the Add Patient window may not arrive. Enter it in On Examinations too.
- **Age, sex**: patient details in the page header.
- **Diagnosis**: the Diagnosis list. Matched by words, see below.
- **Medicines**: the medicine list on the page.
- **Allergies**: allergies in History plus those on the saved patient.
- **Labs**: the **result window**. Click the test, or use Record investigation result (Reports). Enter value **and unit**, then **Save result**. A patient must be added first. The prescription need not be saved.
  - Results from earlier visits (up to 2 years) are read too.
  - A value typed as a note beside the test is not read.
  - A value without a unit never sets a limit.
  - Values read from a scanned report count only after the doctor confirms them.

**On opening, always check:** weight, height, age and **sex** match the patient, the right conditions are ticked, creatinine is filled for kidney disease, and **Lab context** shows today's results. 60 kg, 165 cm, 55 years, Male are the app's defaults, not the patient.

#### Diagnosis words that tick a condition
- Diabetes: diabetes, DM. Kidney: CKD, chronic kidney, renal failure, ESRD (not "acute").
- Liver: **only** cirrhosis, decompensated liver, hepatic encephalopathy, end-stage liver. Not fatty liver, hepatitis or "chronic liver disease".
- Stroke / CVA; post-op / surgery; heart failure; IHD, angina, MI, ACS, CAD; hypertension; gout, high uric acid.
- **Nothing** for peptic ulcer, reflux or gastritis. No ulcer choice exists in any tab and spicy, sour and fried foods may be offered. Remove them by hand.

### Which labs change what

| Result | Threshold | Effect |
|---|---|---|
| Potassium | 6.0 or more | Limit 2,000 mg, high-potassium foods removed, warning to acknowledge |
| | 5.5–5.9 | Limit 2,400 mg, high-potassium foods removed |
| | 5.0–5.4 | Advice only |
| | Below 3.5 | "Do not restrict" |
| Phosphate (kidney disease only) | Above 5.5 | Limit 800 mg, high-phosphate foods removed |
| | 4.6–5.5, not on dialysis, not stage 5 | Limit 1,000 mg |
| eGFR as a recorded result, kidney disease ticked | 45–59 / 30–44 / 15–29 / below 15 | Stage 3a / 3b / 4 / 5; sodium 2,000 mg. Below 30 also fluid 1,500 mL |
| HbA1c | 9 or more | Uncontrolled: sugar 15 g, high-sugar foods removed, 5 meals |
| | 7–8.9 | Sugar 25 g, 5 meals (even if diabetes is not ticked) |
| | Below 7 with diabetes | Controlled profile |
| Albumin | Below 3.0 | Protein at least 1.0, target 1.2 g/kg, not in liver disease or nephrotic syndrome; warns if kidney disease |
| Uric acid | Above 7 | Purine limit only if gout |
| Sodium | Below 130 | Warning only |
| Urea raised; eGFR low without kidney diagnosis | | Advice only |

- **No effect**: glucose, haemoglobin, bilirubin, ALT / AST, ammonia. 
- **Never change limits**: lipids, calcium, magnesium, bicarbonate, INR. With warfarin the app only says to recheck INR.
- **Creatinine**: a recorded creatinine is shown in Lab context but does **not** set the kidney stage. Type it in the Creatinine box, or record an eGFR. Smart has no creatinine box, and creatinine typed in Oral does not reach Smart.
- **Age of result**: potassium, sodium, phosphate, glucose count for 45 days (after 14 asks to recheck); creatinine, eGFR, urea, albumin 90 days; HbA1c, uric acid 180 days. Older results are advice only.

**Lab context** card (all tabs): shows each value and its age. Click a value > **Override … for this visit** > New value, Reason > Apply (or Restore fetched). It changes this plan only and is never saved. Expand it to see merged targets.

### Buttons at the top
Rx Layout, Print, AI Refine (Oral, Tube), **Add to Rx** (not Smart), **Save Plan**, **History (n)**, **Templates**, Reset (Oral, Tube), Close.

- A red or amber banner means a serious clash (allergy food, excluded food, potassium 6 or more, purine in gout, risky fast, conflicting limits). Print, Add and Save then ask **I Acknowledge — Proceed**. Only the doctor should press it.
- **Save Plan at the top does nothing on Smart.** Use Smart's own Save.
- **Reset** sets 60 kg, 165 cm, 55 years **and ticks Diabetes**. Avoid it; re-enter everything if pressed.
- **Editing weight or height and pressing Enter writes both boxes back to the examination**, including a default 60 or 165. Correct both first.
- **History** lists saved plans for this patient. A saved Oral or Tube plan is rebuilt from the inputs and may not have the same foods as the screen. Print if the exact menu matters.
- **Templates**: Save as Template / Load. Loading does not bring back the foods; it says "Re-generate to apply".
- No JSON or spreadsheet export was found.
- Printing Oral may also print a patient handout.

### Tab 1: Smart Diet Plan
- **Diet Profile** with starting kcal: General / Healthy Eating (default, 2,000); Weight Reduction Male 1,650, Female 1,350; Diabetes Type 2 Controlled 1,700, Uncontrolled 1,600; Diabetes Type 1 2,000; CKD Early 1,900; CKD Dialysis 2,000; Cardiovascular 1,700; Hypertension (DASH-adapted) 1,800; Pregnancy / Lactation 2,200; Pediatric 1,400; Geriatric 1,600; Post-Surgical Recovery 2,000; High Protein / Fitness 2,400; Vegetarian 1,800; Liver Disease / Hepatic 1,900; Custom 1,800 (800–4,000).
- Only diabetes picks its profile by itself. **Choose the CKD, liver or heart profile yourself.**
- Fields: Gender, Weight (kg), Height (cm / m / ft), Weight Goal Maintain (default) / Lose / Gain with Target Wt and Weeks, Daily Calorie Target, Language EN / বাংলা.
- With weight and height, energy = resting need x 1.2 (sedentary). There is no activity choice here.
- Meals: Breakfast 22%, Morning Snack 8%, Lunch 32%, Evening Snack 10%, Dinner 28%.
- Generate, Shuffle, AI Suggest, Print Plan, **Add to Prescription**, Food Repository, Save, History. Foods can be swapped, added, removed or changed in amount; it may ask "Keep daily target balanced?".
- Bars for sodium, potassium, phosphorus, purine. Section **Medication & Meal Timing**.
- **AI Suggest** sends the patient's name, age, sex, weight, height, profile and limits to an outside AI (60 kg / 160 cm if blank). It is a proposal to accept or reject.

### Tab 2: Oral Meal Plan
1. **Patient Profile**: Weight, Age, Height, Gender, Waist (optional). Female: Pregnancy / breast-feeding (Not pregnant; 1st, 2nd, 3rd trimester; Breast-feeding first 6 months / after 6 months), Gestational diabetes. Under 18: setting (Outpatient, acutely ill, stable) and activity (Inactive, Low active, Active, Very active).
2. **Diagnosis**: Diabetes, CKD, Liver / HE, Stroke / Dysphagia, Post-Surgical, Heart Failure, IHD, Hypertension, Gout. Extra fields when ticked:
   - Diabetes: Fixed insulin doses.
   - CKD: Creatinine; On Dialysis (Haemodialysis / Peritoneal, 24-h urine output, glucose absorbed); Kidney transplant (weeks); Protein plan 0.8 (default) / 0.6 / very low 0.3 with keto-analogue; Potassium limit by blood level (default) / 3,000 / 2,500 / 2,000 mg.
   - Liver: HE Grade 0–3; Post-paracentesis weight; Ascites None / Mild −5% / Moderate −10% / Severe −15%; Leg oedema −5%; Malnourished or sarcopenic.
   - Heart failure: Ejection fraction, NYHA class. Hypertension: Sodium limit 2,000 (default) / 1,500; potassium advice.
   - Stroke: Texture Soft, Minced, Puree, Full liquid, Clear liquid.
3. **Oral Diet Settings**: Activity Bed Rest 1.2 (default) / Light Walking 1.3 / Low active 1.5; Weight Goal; Gluten Free, Lactose Free, Vegetarian; **Vary Foods**; Calorie Target and Protein Target (Auto, or type your own).

- Meals: Breakfast, Mid-Morning, Lunch, Afternoon, Dinner.
- Best tab when there are several illnesses.
- **After ticking Gout, IHD, Post-Surgical, Gluten Free, Lactose Free or Vegetarian, press Vary Foods.** The plan does not refresh by itself.
- Compare the plan's protein, sodium and potassium with the targets. The food picker does not enforce the sodium limit, and the Post-Surgical tick does not raise kcal or protein.
- Add to Rx closes the planner.

### Tab 3: Tube Feeding / IV
- Same profile and diagnosis fields. No activity choice.
- Feeding Method: NG Tube (default), PEG Tube, TPN (IV Only), Peripheral IV.
- Feed Interval: every 2, **3** (default) or 4 hours, Continuous (pump). First feed 06:00.
- Formula: Home Blended (default, 1 mL per kcal) or Commercial Powder: Ensure 1.0, Ensure Plus 1.5, Glucerna 1.0, Nepro 1.8, Peptamen 1.0, Nutren 1.0 or 1.5, Fresubin 1.0, Boost 1.0 kcal/mL.
- If the volume is over the fluid limit it changes to a denser formula. Check the name.
- Lab limits do not change the feed; choose the formula with potassium and phosphate in mind. Allergies are warned about, not removed.
- TPN gives only a product name and rate. It is not a full order.

### Tab 4: Ramadan Diet
- Weight, Age, Height, Gender; chips Diabetes, CKD, Heart Failure, Liver / HE, Gout, IHD, Hypertension; Creatinine and On Dialysis with CKD; Allergy exclusions.
- Iftar 18:30, Dinner 21:00, Suhoor 04:00. Energy 20% / 45% / 35%. Carbohydrate 60% of energy, 45% with diabetes. Resting need x 1.2.
- Buttons: Vary Foods, Print PDF. Red box **Clinical Fasting Guidelines**.
- Warns strongly for insulin or sulfonylurea, late kidney disease and hepatic encephalopathy. **It does not decide whether the patient may fast; the doctor does.**
- Fried iftar foods are not removed for ulcer or reflux.

### Foods, allergies, medicines
- 135 built-in foods plus 30 more and the doctor's own (Smart); about 76 (Oral); 38 (Ramadan); 47 recipes.
- Allergy groups: Shellfish, Fish, Tree nuts / peanut, Egg, Milk / dairy, Gluten, Soy, Sesame, plus the food's own name.
- Medicine advice: PPIs, levothyroxine, sucralfate 30–60 min before meals; metformin, NSAIDs, steroids, fat-soluble vitamins, pancreatic enzymes with food; insulin and sulfonylureas with regular meals; warfarin and vitamin K; phenytoin and tube feeds; simvastatin, lovastatin, atorvastatin and grapefruit / jambura; ACE inhibitors, ARBs, spironolactone, eplerenone, potassium and high-potassium foods.

### The app's numbers per illness

| Condition | Energy | Protein g/kg/day | Sodium mg | Potassium / phosphate | Fluid | Other |
|---|---|---|---|---|---|---|
| Healthy adult | Resting need x 1.2 / 1.3 / 1.5 | 0.8 (1.0 from age 65) | none | none | 30 mL/kg, at least 1,600 F / 2,000 M | BMI 30+: adjusted weight |
| Diabetes | As adult | 0.8 | none | none | As adult | No fixed carb %; at least 130 g; sugar by HbA1c |
| CKD, no dialysis | 30 kcal/kg | 0.8 (option 0.6 or 0.3 + keto) | 2,000 once staged | By blood level | 1,500 mL if eGFR below 30 | No creatinine or eGFR = no stage, no sodium limit |
| Haemodialysis | 30 kcal/kg | 1.2 | 2,000 | By blood level | Urine + 750 mL, min 1,000; 1,500 if unknown | |
| Peritoneal dialysis | 30 kcal/kg less absorbed glucose | 1.2 | 2,000 | By blood level | No fixed limit | |
| Kidney transplant | 30 kcal/kg | 1.4 first 4 weeks, then 0.8–1.0 | 2,000 once staged | By blood level | As CKD | |
| Cirrhosis | 35 kcal/kg dry weight | 1.2 (1.5 if malnourished) | 2,000 | none | 1,500 mL if HE | 5 meals + late snack; protein not cut in HE |
| Heart failure | As adult | 0.8 | 2,000 | none | No routine limit | 5 meals; no fatty or salty foods |
| Hypertension, IHD | As adult | 0.8 | 2,000 (or 1,500) | none | As adult | |
| Gout | As adult | 0.8 | none | none | As adult | High-purine foods removed |
| Pregnancy | +0 / +340 / +452 kcal by trimester | 1.1, min 71 g | none | none | As adult | Gestational diabetes: at least 175 g carb |
| Breast-feeding | +330, later +400 kcal | 1.3 | none | none | As adult | |
| Child | By age and activity | 0.85–1.5 by age | 1,200–2,300 by age | none | By weight | |

Weight goals: 7,700 kcal per kg, at most 1,000 kcal a day change, never below 1,200 (F) or 1,500 (M). Target BMI at least 18.5 (22 from age 65). Without target and weeks it uses ±500 kcal. An unsafe goal is blocked: **Use safe recommendation** or **Override — document reason**.

These are the app's rules, not advice from this guide. The doctor decides.

## Documents

**Where:** bottom bar > **Documents & diet** (Clinical summary, Patient handout, Medical certificate, Investigation slip, Meal plan, Ramadan diet), or right-hand strip (Summary, Handout, Inv. Slip, Med Cert, Meal Plan).

| Document | Needed first | Prescription saved? | Outside AI |
|---|---|---|---|
| Clinical Summary | Patient ID, and patient already stored on this computer | Not itself needed, but a brand-new patient may say "Patient not found" until saved | On by default (**Use AI narration**) |
| Patient Handout | One diagnosis or medicine | No | Only if **AI Analyze** is pressed |
| Medical Certificate | Patient name and ID; doctor profile | No | Only if **AI polish** is on (off by default) |
| Investigation Slip | One advised test | No (prints "Save to get QR" if unsaved) | None |

All of them use what is on the page now. Reopen the document after changing the prescription.

### Clinical Summary
Tabs: **FHIR Bundle**, **SOAP Note** (opens first), **Grand Rounds**, **Referral Letter**.

- **Use AI narration**: on by default. FHIR never uses AI. It sends details to an outside AI service, so switch it **off** before Generate. Only the doctor switches it on.
- **Optional context**: Extra symptoms (this encounter), New physical findings, Pending / new results (Add row: Name, Value), Free-text notes, tick **Save additions to record** (off).
- **Generate** or **Skip form & generate**.
- Result: Paper Plain / Preset Rx; Copy, Mark reviewed, Sign, Print, Save PDF. Export PDF needs reviewed and signed. FHIR also has Copy JSON and View raw JSON.
- The text can be edited for copying and printing. An edited text cannot be signed; "Restore generated text" undoes it.
- English only; no language choice was found.
- An amber note means the AI failed and the plain template was used.

**Safety: medicines are not reliable here, AI on or off.**
- AI on: SOAP and Grand Rounds normally give the AI only medicine names, without strength, dose or duration. It can say the dose is missing or make one up (seen: omeprazole 40 mg for a 20 mg prescription).
- AI off: nothing is invented, but medicines picked from the list normally show only form, generic name and duration. **Strength and dose are left out.**
- Always read every medicine against the prescription and type in strength and dose before printing or signing.
- The SOAP AI is also not given the examination or past history typed on the page, so check Objective.

**Referral Letter fields**
- Referred to (required; filled from Follow-up / Refer) and Search doctors.
- Urgency: Routine (default), Soon (within days), Urgent — same day.
- Reason. Questions for the specialist (one per line).
- Attach: Rx copy (off), Investigation reports (on), Patient handout (off). This only lists them as attached; attach them yourself (not confirmed).
- Letter order: date, to, from, clinic, urgency, reason, relevant history, investigations, working diagnosis, current medications, questions, attached, closing, contact.
- Examination findings and allergies are **not** put in the letter. Add them by hand.

**Grand Rounds**: History, Examination Findings, Investigations, Assessment / Differential Diagnosis, Management Plan, and with AI also Learning Points. Without AI it lists medicine names only. With AI, its diagnoses, tests and medicines come from the patient's **saved** prescriptions, not from the unsaved page, so save first.

**FHIR Bundle**: computer-readable patient, diagnoses, medicines and tests, for another system rather than for a patient.

### Patient Handout
No form to fill. It opens as a ready PDF in English and Bengali.

- Contents: Name, Age, Gender, PID, date, doctor; Diagnosis; Your Medicines (Medicine, Company, How to take, Days, Note); Advice for You (page's advice); General Lifestyle Advice (app's own library matched to the diagnosis, up to 8 lines); Follow-up; Seek Immediate Care If (the same 4 general warnings for everyone).
- **Plain Paper** / **Preset Paper** (remembered).
- **AI Analyze** (then **Re-analyze**) adds up to 3 Clinical Alerts, 2 extra advice lines, medicine tips and up to 3 diet tips. These go straight onto the page, so read them before giving it out.
- AI Analyze sends age, sex, weight and height, diagnoses, medicines and known history. It does not send the name in the parts read.
- **Open / Save**, **Share** (asks to confirm permission), **Print**.
- Text cannot be edited here. Change the prescription and reopen.
- The lifestyle advice comes from loose word matching, so check that it fits the diagnosis.

### Medical Certificate
Preview updates as you type. Nothing is saved until Print, Save PDF or Save .md.

**Types:** Sick Leave (default), Fitness, Travel, Maternity, Visa, Office Joining, Sick Certificate, Student, Sports/Gym, Driving, Admission/Rest, Injury.

**All types**
- **EN / BN**: Bengali if the page's Bengali typing is on, otherwise English.
- **From / To**: today to today + 2 = 3 days, both days counted. Limits: 1 year back, 2 years ahead. **Maternity also starts at 3 days, so set its dates.**
- **Guardian relation** (Father, Husband, Mother, Wife, Guardian), **Father/Husband name**, **Address**: filled from this patient's last certificate if there is one.
- **BP, Pulse, Temp**: filled from the examination boxes if recorded; can be typed.
- **Notes (optional)**, **Advice / restrictions (optional)**, **Follow-up date** (off; opens at today + 7).
- **Show diagnosis**: on by default. It appears only when there is a diagnosis and the certificate is for a third party (all types except Sick Certificate and Admission/Rest, which always print it). Off: the wording says "an illness requiring rest and medical care". **Ask the patient before leaving it on.**
- **AI polish** (off): changes wording only, but sends the whole certificate, including the name, to an outside AI. Re-check names, dates and days.
- **Paper**: Plain or Preset Rx.
- Buttons: Regenerate, Copy, Save .md, Print, Save PDF. Certificate text can be edited; changing the form later asks before replacing your edits.

| Type | Extra fields | What it states |
|---|---|---|
| Sick Leave | none | Unfit for work / duty / study for N days |
| Fitness | Fit from date (default) / Fit w/ restrictions / Unfit | Fit from the From date; or with restrictions (blank advice prints a standard light-duty line); or unfit for the period |
| Travel | none | Fit to travel between the dates |
| Maternity | none | Maternity leave for N days |
| Visa | Destination country, Passport no. | Fit for travel / visa. Gulf countries show a GAMCA/Wafid notice; Malaysia a FOMEMA notice |
| Office Joining | Employer / organization, Designation (optional) | Fit to join from the From date |
| Sick Certificate | none | Was ill on the From date, for record |
| Student | none | Absence from classes / exams unavoidable |
| Sports/Gym | none | Fit for sports or gym |
| Driving | none | No condition found that impairs driving |
| Admission/Rest | none | Admitted on the From date, rest until the To date |
| Injury | Notes become **Injuries / findings description** | Injuries found; always prints "not for medico-legal use" |

**Check before issuing**
- Sick Leave, Student and Driving use he/his for anyone whose sex is not recorded as female, **including a blank sex**.
- Visa, Driving, Sports and Fitness state that the patient was examined and found fit. The doctor must confirm that is true.
- **BN**: title and labels are Bengali, but the main sentence is English in every type, and dates use English month names. Edit the sentence by hand or use EN. AI polish may translate it (not confirmed); check it.
- Signature line has BMDC Reg. No. from the doctor's profile. The clinic line comes from the profile address.
- First Print or Save gives a serial such as DH-2026-00001, stored on this computer. Changing the type starts a new serial.

### Investigation Slip
A5 page headed **INVESTIGATION FORM**, inside the print window. No AI.

- Always printed: Name and Date.
- Tests grouped as Haematology, Biochemistry, Serology / Immunology / Molecular Biology, Clinical Pathology & Microbiology, Radiology & Imaging, Cardiac & Other Procedures, Others.
- Also: hospital or chamber name if known, discount line if set on the prescription, doctor's name, degrees and registration number, barcode.
- **Slip fields**, on by default: Age, Sex, Patient ID. Off: Registration no. (R/N), Hospital ID, Unit, Department, Ward, Bed/Cabin, Father/Husband, Admitted on. These fill only for an indoor patient; otherwise a blank line prints. With default fields, an indoor patient's Ward/Bed prints anyway.
- Form lines, on by default: Type: Urgent / Routine; Sample: Blood / Serum / Urine …; Duty Doctor and Department (signature).
- **Urgent (this slip)**: off. If not ticked, both Urgent and Routine boxes stay blank.
- Choices are remembered. **Default** resets them. Same list in Settings > Indoor prescription.
- Paper Size, Orientation, Pages, Page Filter, Pages Per Sheet, Scaling, then **Print**.
- **Add the patient first.** With no patient, the slip prints the words "Patient Name" as the name instead of a blank line.

## AI Scribe

**For reference only.** AI Scribe sends the consultation to an outside AI service. The doctor starts, records and generates. You may explain a button and check the finished note against the prescription.

### Open it
- Prescription page > right-hand strip > **Scribe**. Session list shows **New session**, earlier sessions, a language menu, a gear (**Scribe & AI settings**) and close. Closing saves automatically.
- First use: **Microphone System Check** (Microphone Permission, Input Device, Stream Initialisation, Amplitude Signal). Buttons: Run Check, Skip for now, All Clear — Start Scribe.
- Language: Auto-detect (default), বাংলা, English, বাংলা + English. Set it before recording.
- If the button is missing, this copy of the app does not have it switched on, and no setting changes that.

### Get the words in (four ways)
1. **Record**: timer and sound wave; **Cancel** or **Stop & Transcribe**.
2. **Upload audio**: wav, mp3, m4a, aac, ogg, flac. Keep under about 10 minutes (about 14 MB).
3. **Paste transcript**, e.g. "Doctor: … Patient: …".
4. **Demo**: loads an invented example. Never use it on a real patient.

- Words do not appear live. The app records in 8-minute parts and transcribes each finished part in the background. Silence is removed. No total recording limit was found.
- Closing while recording offers: Stop & transcribe, Continue in background, Stop & save audio only, Discard. After 2 quiet minutes it asks "Still there?".

### Transcript, then note
- Transcript shows Doctor / Patient turns that can be edited, with a বাংলা / English switch. On-device transcription gives one block and does not separate speakers.
- **Re-transcribe** with Local (on-device), Managed backend or BYOK (your key).
- **Insert raw → section…** puts plain transcript text into one section, with no AI note.
- **Generate Structured Note** makes the note. It runs in the background, so the window can be closed.

### Review and insert
- Sections: Chief Complaint, History, Systemic Enquiry (negatives), Examination, Diagnosis, Investigation, Medications.
- Each item shows the quote it came from, a confidence and a tick box, with **Edit** and **Insert**. Items with no quote in the transcript are dropped.
- Buttons: Insert, Insert all (section), **Insert selected**. Also Compare, Merge, Re-structure.
- Below the confidence limit (75% by default) items start unticked and ask "Insert anyway".
- It refuses to insert if the session belongs to another patient.
- Nothing reaches the prescription until the doctor inserts it. Inserting does not save the prescription.

| Fills | Does not fill |
|---|---|
| Chief complaints with details and duration | Patient name, age, sex, weight, height |
| History by category; negative history | Vitals boxes (spoken BP, weight etc. become a text line under examination) |
| Examination as text lines | Investigation results (only names of tests ordered) |
| Diagnoses the doctor said | Allergy list (only as history text) |
| Tests ordered (names) | Advice, follow-up date, referral, treatment plan, operation note |
| Medicines: name, strength, dose, frequency, duration, route, instruction | Certificate, saving, printing, signing |

Because spoken weight and height become text, check them in the boxes before using the diet planner.

### Medicines
- Each spoken medicine is compared with the app's medicine list.
- One clear match: brand is preselected. Several: up to 3 choices, or "As typed". None: "No local DB match", insert as typed.
- A name shared by a herbal and a non-herbal product is never preselected.
- **Always check brand, strength, dose and duration of each medicine.** A part dose said in words ("half tablet") that does not fit the boxes is left blank with a note.
- **Medicine suggestion** (AI proposes medicines) is separate and off by default.

### Settings
- Auto-insert confidence 50–100% (75%); Show English translation; Audio retention Keep forever (default) / 7 / 30 / 90 days; Delete audio after insert (off); Silence threshold 50–500 (150); Skip first seconds 0–30 (off); Show confidence borders; Show raw JSON.
- Chunk duration 2–15 min is shown but has no effect; parts are always 8 minutes.
- Speech route: Auto, Local STT, Cloud, BYOK. Separate routes for transcription, structuring and medicine suggestion.
- **Manage offline STT models** (download once): MediBeng STT (Whisper Tiny, Bengali + English, 110 MB, "Recommended for scribe"); Bengali Zipformer STT (Bengali, about 90 MB, described as best for Bengali); Whisper Base STT (198 MB, for noisy recordings).
- Cloud transcription uses Google Gemini, through DoctorsHero's cloud or the doctor's own key.
- The note can be made by DoctorsHero's cloud or by the doctor's own key. Listed companies: Anthropic, OpenAI, Google, Azure OpenAI, OpenRouter, Nous Research, OpenCode Zen, DeepSeek, Groq, Together AI, MiniMax, Ollama Cloud, Kimi (Moonshot), xAI, Mistral AI, SiliconFlow, Fireworks AI, Hugging Face, Cohere, Replicate, AWS Bedrock.

### Privacy
- Cloud transcription is refused until the doctor accepts the **Cloud Transcription Notice** ("Enable cloud transcription" or "Cancel — Use Local Only"). Ask the patient's consent each visit.
- With Local STT the sound stays on the computer. **The note step still sends the text out**, unless the doctor stops at the transcript.
- Audio is sent as recorded, so spoken names go with it.
- The note step sends patient name, age, sex, transcript, and known history and medicines. Only phone numbers, e-mails, dates and long ID numbers are stripped. **The name is not.**

### Kept and deleted
- Audio, transcript and note are kept encrypted on this computer until deleted.
- **Delete session** removes all three for good. Automatic audio retention removes only the sound; transcript and note stay.
- **Scribe Session History** (AI settings): search, Edit Transcript, Delete.
- Settings > **Recordings Archive** is an older store with its own 7 days / 30 days / Keep forever choice. New Scribe recordings probably do not appear there (not confirmed), so delete from the session list.

## Keyboard shortcuts (Mac)

**Control is the Control key (⌃), not Command (⌘)**, unless ⌘ is shown. "(not confirmed)" = worked out, not tried.

### Prescription page
Work while the Prescription page is open, even when the cursor is in a text box.

| Keys | Does |
|---|---|
| ⚠️ **Control + P** | **Save & Print** (saves, then opens the print view). Not just print. |
| **Control + Shift + P** | Print preview, without saving |
| **Control + B** | Switch typing between Bangla and English. Message: "বাংলা মোড চালু" or "English mode" |
| **F2** | Medicines (on Mac keyboards usually Fn + F2) |
| **Option + 1** or **Option + C** | Chief Complaint |
| **Option + 2** or **H** | History |
| **Option + 3** or **E** | Examination (also sets English typing) |
| **Option + 4** or **D** | Diagnosis (also sets English typing) |
| **Option + 5** or **I** | Investigation (also sets English typing) |
| **Option + 6** or **M** | Medicines |
| **Option + A** | Advice |
| **⌘ or Control + =** / **−** / **0** | Zoom in / out / back to 100%. Range 75–100%, so zoom in does nothing at 100% |

No shortcut exists for: Save alone, New Prescription, Follow-up, undo of a section change, or the left bar pages. **⌘ + S and ⌘ + P do nothing.**

⚠️ These keys can still act when something else lies on top of the prescription, such as a small window or Settings opened from the account menu (not confirmed). They are blocked only while the print preview is open. Do not press Control + P unless the prescription itself is in front and the doctor asked to save and print.

### Escape
| Where | Escape does |
|---|---|
| Section open in the prescription (complaint, history, examination, diagnosis, investigation, plans) | Closes the whole section. ⚠️ Also when a Bangla suggestion list is showing: it may close the section, not just the list (not confirmed). Items already added stay; half-typed search text is lost. |
| **Medicines** | Goes back **one level** each press: "more" menu → sub-page → medicine search or schedule → closes. Several presses may be needed. |
| **Follow-up** | Leaves "create doctor" or review first, then closes |
| **Advice, Reports, Operation Notes, decision support page** | Closes the page |
| Appointment detail | Back to the list. ⚠️ Not a "cancel" for one field |
| Interaction / duplicate warning sheet | Closes it, **not** counted as acknowledged. ⚠️ It also closes when the pointer moves off it, or after 5 seconds |
| **Restore prescription draft?** | Same as **Keep for later** (safe) |
| Print preview | Closes the preview |
| Print window (finished document) | Back |
| Drop-down list, new referral doctor form | Closes it |
| **Prescription settings** window, **Clear All Data?** | Nothing: use the buttons (not confirmed) |
| Ordinary small windows | Usually closes, same as Cancel (not confirmed) |
| Prescription page with nothing open | Nothing |

### Return
| Where | Return does |
|---|---|
| ⚠️ **Print preview** | **Prints**, wherever the cursor is. That includes the page numbers box and the Hospital course box, where it prints instead of starting a new line, and a **Cancel** button reached with Tab (not confirmed). Use the mouse here. |
| ⚠️ Chief Complaint and Important Negative History search | Adds **exactly what was typed** as a custom entry. It does *not* pick the top suggestion. To pick a listed item, click it. |
| Examination custom box | Adds the typed text as it is; **Shift + Return** starts a new line |
| Special Notes, plan and operation note lines, extra medicine instruction | Adds the typed line |
| Medicine custom frequency, duration, interval | Applies the typed value |
| Dose preset name | Saves the current dose as a preset |
| Diagnosis and Investigation search | Nothing: click the item (not confirmed) |
| ⚠️ New/edit patient form | In **Name** and **Patient ID**: **saves the patient at once**, even if age or phone is still empty (not confirmed). In Phone: moves to Patient ID. Use Tab between boxes. |
| Patients search, decision support search | Runs the search |
| Knowledge Hub search | Opens the first topic found |
| Settings boxes for titles and hints | Saves (so does leaving the box) |

### Tab
- Normally moves to the next box.
- ⚠️ **Bangla mode with suggestions showing:** Tab **takes the highlighted suggestion** and stays in the box. Down/Up choose another; Return takes a suggestion only after you moved with the arrows; Escape hides the list.
- In boxes that only *offer* Bangla for typed English (medicine instructions, for example), Tab moves on and keeps the English.

### Print preview only
| Keys | Does |
|---|---|
| **Return** | Print |
| **Escape** | Close |
| **Arrow keys** | Previous (left, up) / next (right, down) page, also while in a text box (not confirmed) |
| **Control + =**, **−**, **0** | Zoom in, out, reset (⌘ does not work here) |
| **O** / **D** | Ward prints only, when not typing: **Indoor order** / **Discharge** |

### Other places
| Where | Keys |
|---|---|
| Settings → Print settings, sample page on the right (tabs Paper & Layout, Scan / Duplicate Pad) | Click a blue guide line, then arrow keys move it 1 mm; **Shift + arrow** 5 mm |
| Research Lab chat | **⌘ + V** or **Control + V** pastes text or a picture as an attachment |
| Any text box | Usual Mac keys: ⌘ + A, C, V, X, Z |

### Safe habits for the assistant
1. English drug and diagnosis names: check typing is English first. Control + B *switches*, so read the message; pressing it twice returns to the start.
2. To choose a suggestion, click it; do not press Return.
3. Never press Return in the print preview, or Control + P, to "confirm" something.
4. Before Escape, make sure the last item appears in the section's list.

## Web version (for Windows)

**Not yet tested with Claude.** Address, as the owner of the app gave it: rx.doctorshero.com. It is a separate version of the app made for the browser. It is an ordinary web page, so Claude in Chrome should be able to read its words and boxes directly and not only from pictures (not confirmed).

**Same idea, some other names:**

| Mac app | Web version |
|---|---|
| AI Scribe | Quill |
| PaperLab AI | Lumen |
| Knowledge Hub | Gyris |
| Drug Formulary | Leaflet |
| Clinical Tools & Calculators | Tools |

Left side: Rx, Patients, Appts, Research, Leaflet, Gyris, Settings. Right side: Tools, AI Tools, Quill, Lumen, Summary, Handout, Med Cert, Meal Plan, Index (medicine information).

**What differs (the live site may be newer or older than this):**
- **Saving:** the page keeps a draft in that browser by itself. **Save to account** is the button that puts the prescription in the doctor's account and the patient's history. A draft alone is not a saved prescription.
- **Examination:** Quick Exam, vital signs and single detailed fields. The specialist pages with drawings (teeth, skin maps, eye drawings) are not there.
- **Calculators:** fewer. The newer bedside scores, such as the dengue fluid estimate and NEWS2, may be missing.
- **Reports:** earlier visits' reports are not shown. A result can be typed with **Record a result** under Investigation. Reading a photographed or scanned report is not there.
- **Ward (Indoor) page:** not found. Use the Mac or Windows app for ward orders and discharge.
- **Mail**, speech recognition on the computer itself, fingerprint sign-in and automatic updates are not there.
- **Clinical Summary** is built from the open page, so a new patient should not give "Patient not found". Still check every dose.
- **Printing:** Chrome's own print window, or save as PDF. The doctor prints.
- **Microphone:** Chrome asks for permission the first time Quill records. The doctor allows it. Keep a recording under 7 minutes.
- **Keyboard:** none of the Mac shortcuts above. Escape closes a panel. **In medicine search, Return adds the first result**, so read the list and click the right line.
- **New prescription** asks for confirmation. The Mac app does not.
- Never press **Clear All Local Data** in Settings.
