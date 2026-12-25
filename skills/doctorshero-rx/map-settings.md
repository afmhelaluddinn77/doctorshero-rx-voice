# Settings in DoctorsHero Rx (Mac)

How to read this: **Bold** = exact on-screen words. *Default* = what the app shows when it is new. ⚠️ = risky or hard to undo: ask the doctor first. "(not confirmed)" = worked out, not seen on screen.

**For reference.** Change a setting only when the doctor names it. AI settings, keys, cloud transcription and speech models are the doctor's to change, never yours.

## Ways in
| Where | What opens |
|---|---|
| Left bar, gear icon (last icon), **Settings** | The Settings page: a search box **Find a setting** and cards. **Back to Settings** / **Back** return. |
| Prescription page, top bar button, hover text **Prescription Layout** | A window titled **Prescription settings** (part a). Fastest way to show/hide sections. |
| Doctor's name/photo, top right (account menu) | Quick switches and links (below) |

Leaving an unsaved prescription by the left bar asks **Unsaved changes**: **Cancel** / ⚠️ **Leave** (loses edits) / **Save & Continue**. Opening Settings from the account menu lays it over the prescription instead, so nothing is lost (not confirmed).

**Account menu, top to bottom:** **AI Credits** (press to refresh) · **Zoom** minus/plus (75–100%) · **Online Mode** switch (*on*) · **Profile** (opens the same Settings page, there is no separate profile page) · **Print Configuration** (opens part c directly) · **Indoor Rx** switch (*off*; on = ward, off = outpatient; it does not change a prescription already open, so use the **OPD** / **Indoor** switch in the top bar for that (not confirmed)) · **Monochrome Exam** switch (*on*; plain-colour vital signs tab) · Speciality and Version (read only) · **Settings** · ⚠️ **Logout**.

**Settings cards:** Prescription Settings · Active Sessions · AI Settings · Offline AI Models · Saved AI Responses · Recordings Archive · Scribe Sessions · Drug Database · Investigation Data Parity · Investigation Reports · Login Screen Image · Examination Sections · My Lists · Display & Zoom · Check for Updates · Preset Data Settings · Data Recovery · under **Restricted actions**: ⚠️ Clear All Local Data.

**Prescription Settings** card leads to: *On screen*: **Clinical sections & popups**, **Prescription Screen Settings**. *Printed prescriptions*: **Print Layout Configuration**, **Print Preview**. *Tools*: **Header & Footer Design**, **Scan / Duplicate Pad**, **AI Engine Settings**.

### Does it save by itself?
| Saves at once | Needs a button |
|---|---|
| Prescription Screen Settings, My Lists, Examination Sections, Display & Zoom, Default print view, Medicine Column Layout, Shaped Bangla, AI switches | Prescription settings window → **Save changes**; Print settings tabs → **Save Prescription Print Settings**; Letterhead text → also **Save letterhead**; Print Preview page → **Apply & Save**; Indoor page → **Save** |

The print, preview and indoor pages do **not** warn when you go back without saving: changes are lost silently.

---
## (a) Prescription window: what shows on screen

### A1. "Prescription settings" window (top bar button, or Clinical sections & popups)
Left list: **Screen & toolbar**, search **Find a section**, then sections under **Left column** / **Right column**, each with a **Visible** tick (hover: "Show … on screen"). Bottom: **Reset** menu, **Cancel**, **Save changes**. Top right: **Edit on screen** (only from the prescription page), **Close**. Closing with changes asks **Discard changes?** → **Keep editing** / ⚠️ **Discard**.

| Section | On screen | In print |
|---|---|---|
| Chief Complaint, Important Negative History, On Examinations, Diagnosis, Investigation | on | on |
| Reports | on | **off** |
| Co-morbidities, Other History, Special Notes | **off** | **off** |
| Surgical Plan, Operation Notes, Treatment Plan, Follow-up / Discount | on | on |
| Medicines (Rx), Advice, Signature (right column) | on | on |

**Tabs for each section:**
- **Text**: **Text size** default, xx-small, x-small, small, medium, large, x-large, xx-large (*default*); **Font style** Regular / Italic (*Regular*).
- **List**: **List markers** None, Bullet, Dash, Numbered, Circle, Roman, Letter (*Bullet*). Screen only; printed markers are separate (part c).
- **Spacing**: **Space around entries** Top, Bottom, Left, Right, 0–120 px (*0; Medicines and Advice 5 top/bottom, 10 left/right*).
- **Note**: **Show notes on the same line as the entry** (*off*).
- **Popup**: how the picker for that section looks (table below).
- **Print**: **Show in print**. For Surgical Plan, Treatment Plan, Operation Notes also: **Left column** / **Above Advice** / **Below Advice** (*Left column*), and a heading box for the two plans when not in the left column.
- Co-morbidities: **Inside Other History** (*default*) or **Own section**.
- Signature: tab is **Signature & print**: same options as part c, Codes & Signature.

**Screen & toolbar** page: **New version** / **Legacy version** (*New*), **Show layout dividers** (*on*), **Show popup borders** (*on*), **Show doctor information** (*on*), **Show appointment preview** (*on*) with **All appointments** / **Present + completed** / **Present only** (*All*), and print placement of the three plan/operation sections.

**Popup tab, by section** (Layout choices: Grid, 1 Col, 2 Col, 3 Col; search layout also has **Same as list**, the default)

| Section | Options (default) |
|---|---|
| Chief Complaint | List layout (Grid), Search results layout, **Show in the list** My List / All (My List), **Search in** (Same as list), **Show SNOMED code** (off), **Show details panel** (off) |
| Important Negative History | List layout, Search results layout, Show details panel (off) |
| Other History and Co-morbidities (shared) | Columns (2), details panel (on), **Details Placement** Side / Popup (Side), **Group Subheadings** (on), **Important negative history** (off), tabs: **Allergy Tab** (on), **Sexual history tab** (off), **Travel Hx Tab** (off), **Oncologic Tab** (off), **Show Group Wise** (on) |
| Diagnosis | Columns (2), My List / All (My List), **ICD Code** (on), details panel (off) |
| Investigation | Columns (2), My List / All (My List), **LOINC Code** (off) |
| Medicines | Columns Auto, 1, 2, 3, 4 (Auto), **Show in the list** All / Most Used / Recently Used / Pinned (All), **Show generic name in list** (on) |
| Advice | **Advice Text Size** Small / Medium / Large (Medium), layout |
| Plans, Operation Notes, Follow-up | layout only |
| Examination | button **Examination settings** (A3) |

**Moving sections:** press **Edit on screen**. Each section then shows four small arrow buttons (left column, up, down, right column). Press the top bar button again (hover: "Layout Edit Mode — click to save") → **Save changes** keeps the order; closing discards it. Outpatient and ward orders are kept separately (the window says **Outdoor** or **Indoor**).

⚠️ **Reset section** / **Reset all sections**: asks first (**Reset** / **Keep editing**). "All" restores text, lists, spacing and visibility, not popup or print options. Still needs **Save changes**, so **Cancel** undoes it.

### A2. Prescription Screen Settings (four tabs)
| Tab | Option | Choices / default | Changes |
|---|---|---|---|
| Window & toolbar | **Prescription window** | New version / Legacy version (*New*) | Whole prescription page. ⚠️ Legacy looks different: this map describes New. |
| | **Prescription Toolbar Layout** | Drag to reorder; L / C / R for each: EN / BN, New Prescription, Print Preview, Layout Settings, Draft, Template Search (*C*). **Reset all positions to Center** (no question asked) | Position of top bar buttons |
| | **Layout Dividers** | switch (*on*), **Divider Color**, **Divider Thickness** 0.5–3.0 px (*1.0*) | Lines between columns/sections |
| Header & appointments | **Show Doctor Info Header** | switch (*on*); **Placement** Prescription top / Top bar center (*Prescription top*); **Content** Profile info / Custom header design; with Top bar center: **Patient row placement** Inside card / Upper section | Doctor's name strip; where NAME / AGE / DATE sits |
| | **Show Appointment Preview** | switch (*on*); **Appointment Preview Filter**: Today Appointment List / Present List (Present + Completed) / Left Patients (Present only) (*first*) | Today's list beside the prescription |
| Titles & hints | **Section Titles & Hints** | **Show section hints** (*off*); titles UPPER / lower / Title / As Is; **Custom title (optional)** per section; ⚠️ **Reset titles & hints** (no question asked) | Section headings |
| | **Section Category Subtitles** | **History multi-subtitles** (*on*), **Examination multi-subtitles** (*on*) | "Drug History" etc. on screen, print and PDF |
| Popups & alerts | **Popup Borders** | *on* | Border only |
| | ⚠️ **Automatic Alert Popups** | *on* | Off = interaction/duplicate warnings no longer pop up; they only glow in the side rail and on badges |
| | ⚠️ **Medicine Alert Chips** | *on* | Hides Dose Range, Lab Monitoring, Lab Flags, Vaccines, AI Suggestions chips |
| | ⚠️ **Duplicate / Same-Group Alerts** | *on* | Off = no popup for same generic/group; DUP/GRP badges stay |

The three ⚠️ alert switches are safety features. Never switch off unasked.

### A3. Examination Sections (page title **Examination Tabs**)
Search **Find an examination**; press the tab's chip (hover "Change …") → **Quick access** (max 3) / **Extra tab** (max 4) / **Hidden**. Saves at once; **Undo** takes back the last change. **Quick Exam, My Exam and General are always available.** *Quick access default: Cardiovascular, Respiratory, Gastrointestinal.*
Others: Integumentary, Neurological, Musculoskeletal, Rheumatology, Paediatrics, Surgical, Oncological, Gynecology, Endocrinology, Geriatrics, Psychiatric, Dental, Dermatology, Ophthalmology.
If quick access is full, remove one first ("Quick access is full…").
There is no separate "tab order" page to reach in this version; order = Examination Sections.

### A4. My Lists
Pick **Chief complaint** / **Diagnosis** / **Investigation**, pick a tab, tick what the picker shows by default. **Search this picker…** looks across tabs; **In my list** shows only ticked ones. Search in the prescription still reaches everything. ⚠️ **Reset to default** discards all the doctor's additions and removals for that picker (asks **Reset this list?**).

---
## (b) Prescription layout: type, header, footer, columns, spacing
**Print Layout Configuration** opens **Select Prescription Layout**: **Indoor Prescription** (part d) or **Outdoor Prescription** (part c). This only chooses which settings to edit. To *write* a ward prescription use the **OPD** / **Indoor** switch in the prescription page's top bar.

Same page, bottom: **Default print view**: **Print window** (*default*; finished document, ready to print) or **Page setup first** (paper, margins, pages first). Applies to Print Preview and Save & Print.

**Header & Footer Design** = the Letterhead tab in part c. **Scan / Duplicate Pad** = that tab in part c.

---
## (c) Print settings, outpatient (OPD)
Open by **Print Configuration** (account menu) or Print Layout Configuration → Outdoor Prescription. Live sample on the right (narrow window: **Preview** / **Hide preview**). Button **Save Prescription Print Settings**. Header button **Indoor Settings** appears only when opened from Settings.

**Strip on top: Hospital / Chamber Profiles.** Choose a saved chamber to switch the whole print setup. **Save as profile** (type **Chamber / Hospital name** first), **Save** (overwrite active), **Rename**, **Export JSON**, **Import JSON**, **Sync now**, **Save as my default**, ⚠️ **Reset to my default** (replaces current setup at once), ⚠️ **Delete** (asks **Delete chamber profile?**).

| Tab | Options (default) |
|---|---|
| **Paper & Layout** | **Hospital Paper Layout**: Custom, Green Life Hospital (top 5.0 / bottom 3.0), Square Hospital (4.5/3.5), Apollo Hospital (4.0/3.0), United Hospital (5.5/4.0), Labaid Hospital (4.0/2.5). ⚠️ Picking "Custom" sets margins back to 3.0/3.0. **Page Width** (21.0 cm), **Page Height** (29.7), **Left Column Width** (7.0). **Margins**: Top 3.0, Bottom 3.0, Left 1.5, Right 0.8 cm. **Clinical column side** Left / Right (Left). **Gap between columns** 0–24 mm. **Show patient info row (Name / Age / Date)** (on) with chips Age, Date, Patient ID, Rx ID, Phone, Address (all on). |
| **Letterhead** | **Letterhead Mode**: **Pre-printed pad** (leaves top and bottom blank), **Text letterhead** (Bangla + English text and crest), **Header & footer images**, **Full-page letterhead**. Text: Bangla Column (Left) and English Column (Right), each name, degrees, hospital, phone; **Center / Chamber Heading (optional)**; **Show divider line below letterhead**; **Custom Footer Lines**; crest **Upload logo** / **Crop from pad** / **Clean paper bg** / ⚠️ **Remove**. Images: **Print header image strip**, strip height, gap; same for footer. ⚠️ **Sync from account** replaces what is on screen; **Save letterhead** saves to device and account. |
| **Scan / Duplicate Pad** | Four steps: **1. Capture / Aid** (Take photo, Upload photo or PDF, Print 1:1 Calibration Strip) → **2. Corners & mm** → **3. Zones, OCR & Logo** → **4. Save Chamber** (**Apply to current setup only** or **Save as Chamber Profile & Apply**). ⚠️ Applying replaces margins and letterhead. |
| **Codes & Signature** | **Signature**: name line and subtitle (blank = profile), **Use profile defaults**; **Screen column** Left column / Right column / Both columns (Right); **Print position** **Below medicines (conventional)** or **Pinned on the page** (pinned, bottom right). **QR Code** (on, 2.0 cm, bottom right), **Allow QR code outside printable area** (off), content **Digital Rx link** / **Custom QR text / URL**, caption. **Prescription barcode** (on): **In the footer band** (default; prints only when a footer prints) / **Pinned on the page**, width 4.0 cm, caption. |
| **Medicines** | **Default printed drug name** Brand name / Generic name (Brand). **Schedule direction** Across / Stacked (Across). **Show manufacturer company name** (off). **Align medicine schedule columns** (on). **Medicine schedule separators** None, Dot, Bullet, Dash, Line, Dashed line (Dashed line). **Medicine Column Layout**: drag to reorder Medicine, Dosage, Advice, Duration; drag edges to resize; saves at once; ⚠️ **Reset to defaults** (no question asked). |
| **Sections & Fonts** | **Clinical list markers** None, Dot, Bullet, Circle, Dash, Number, Roman, Letter (Bullet). **Section Visibility** switches: Chief Complaint, History, Examination, Diagnosis, Investigation, Advice, Follow-up, Referral, Notes (shown on). **Borders & Lines**: Solid / Dashed / Dotted, thickness (0.5 pt), Black / Dark Gray / Light Gray / Blue, vertical divider, horizontal lines, outer border, section underlines (all off). **Font Family**: Noto Sans, Kalpurush (default), SolaimanLipi, Nikosh, Noto Serif Bengali. **Shaped Bangla (HarfBuzz)**. **Font sizes** left 9.0 pt, right 9.0 pt, range 6–14. |

⚠️ **History and Notes trap.** Two places control what prints: the section's **Print** tab in the Prescription settings window, and **Section Visibility** here. The first wins once it has been saved. If it never was, History and Notes do *not* print in a new copy of the app even though this page shows them on, and saving this page once (for any reason) makes them start printing. To be sure, set it in the Prescription settings window and check the preview.

**Print Preview** (Settings → Prescription Settings → Print Preview): tabs **Fonts, Layout, Columns, Sections, Lines**, with a page marked **Live** (current prescription) or **Sample**. Extra options found only here: header font 8–20 (10), footer font 6–16 (8), section spacing 2–20 pt (6), line height 1–2× (1.25), spacing between medicines (4), schedule line gap (2), indent (16), column gap (8), **Patient info separator** (Line under patient row (default) / Box around patient row / Box around name only / No line or box), hide/show the Duration and Advice columns ("The dose always prints"). **Show Header** / **Show Footer** switch at once, without Apply. ⚠️ **Reset** (top right) puts every value back to factory, no question; not stored until **Apply & Save**, so press Back to escape.

---
## (d) Indoor (ward)
Settings → Prescription Settings → Print Layout Configuration → **Indoor Prescription**. Page **Indoor Prescription Layout**, button **Save**.

| Block | Options (default) |
|---|---|
| **Print Document** | **Indoor order** (default) or **Discharge**. The rest of the page changes with it. |
| List markers & separators | As part c, kept separately for ward prints |
| **Institution Information** | **Institution Logo** → **Upload Logo**, **Remove** (Remove does not seem to work: the logo stays; upload another instead (not confirmed)). Institution Name, Institution Name (Bengali), Address, Phone Number. **Doctor letterhead** (off) |
| **Page Layout** | Portrait (default) / Landscape |
| **Order sheet identity** | The patient box on the order sheet. Rows and cells: change **Label**, **Width**, **Tall**, **Add cell**, **Custom label**, **Remove cell**, **Add row**, **Remove row**, row **Height**; **Box height** 1, 1½ or 2 lines (2). Default row 1: Patient, Age, Sex, Ward, Bed, Barcode; row 2: Father/Husband, Unit, Department, R/N, Admitted. ⚠️ **Reset to default** (no question asked) |
| **Margins & Padding** | Top, Bottom, Left, Right 0–100 (20); **Content Padding** 0–50 (16) |
| **Typography** | **Font Size** 10–24 (14), **Line Spacing** 1–3 (1.5), **Word Spacing** 0.5–3 (1) |
| **SOAP column** | **SOAP box** (on), **Line between SOAP and orders** (follows the outpatient vertical line until set), **SOAP column size** 0.25–3 (1 = half the page), **Line Width** 1–5 (2) |
| **Investigation slip fields** | Ticks for the A5 slip: Age, Sex, Patient ID, Registration no. (R/N), Hospital ID, Unit, Department, Ward, Bed/Cabin, Father/Husband, Admitted on, Type: Urgent / Routine, Sample, Duty Doctor and Department. Name and date always print. ⚠️ **Reset to default** |

**With Discharge chosen:** **Discharge Certificate Pages**: four half-pages on one landscape sheet, both sides, folded (Page 1 front cover, 2 inside left, 3 inside right, 4 back cover). Per page: **Heading**, **Add section**, and for each section Move up, Move down, **Print on another page** → Move to page … / ⚠️ **Do not print**. A line says **Every section is placed.** or **Not printed: …**: read it out before saving. ⚠️ **Reset to hospital form** (no question asked). **Discharge Printing**: **Rotate side 2** (off): turn on if side 2 comes out upside down.
Sections available: Discharge certificate, Chief complaints, History, Co-morbidities, Important negative history, Examination, Diagnosis, Investigations, Investigation results summary, Progress notes (SOAP), Treatment given, Diet, Operation notes, Plan, Treatment plan, Treatment on discharge, Condition on discharge, Advice, Follow-up, Referral, Notes, Doctor's signature, Footer.

---
## (e) Presets and saved data
**Preset Data Settings** (list on the left, search on top):
- *Clinical Data*: Prescription Template, Chief Complaints, Diagnosis, Investigations, Follow-up, My Lists
- *Medicine Data*: Medicine Usage, Frequency Options
- *Injection Options*: Injection Frequency, Unit, Route, IV Dilution, IV Infusion Rate
- *Form-Specific*: Syrup Unit, Spray Unit, Inhaler Unit, Inhaler Device, Nose Route
- *Topical*: Application Area, Time, Instruction, Suppository Route
- *Referral*: Referral Doctors

Mostly for viewing (with "Used … times"). Templates: **Clone template** only; **Create** just says "Create template from prescription screen". Follow-up phrases: **Add**, **Edit**, ⚠️ **Delete** (asks).

| Page | What you can do |
|---|---|
| **Recordings Archive** | **Change location**, copy session ID, ⚠️ **Delete recording?** (permanent). **Retention** 7 days / 30 days / Keep forever (*Keep forever*): this choice does not seem to delete anything (not confirmed). |
| **Scribe Sessions** | Review, export, ⚠️ delete past AI Scribe sessions |
| **Saved AI Responses** | Read, copy, ⚠️ Delete, **Remove expired**, ⚠️ **Clear all**. Kept 30 days. |
| **Data Recovery** | Read only. Says **All local data opened normally** or lists files that were refreshed. If data looks missing: keep the app as it is and contact support. |

---
## (f) AI settings (names and choices only)
**AI Settings** has tabs:
| Tab | Choices |
|---|---|
| **Routing** (AI Providers & Routing) | **AI Mode**: **Managed Backend (recommended)** or **Cloud & BYOK (your own keys)**. **Pause AI** (master off switch). **Use my Gemini key when backend fails**. ⚠️ **Add key**, **Edit**, **Delete** (cannot be undone): the doctor types keys, never the assistant. **Managed Backend Status**. **Scribe live cloud proxy** switch. **Task Routing (advanced)**: a model per task, **Reset**. |
| **Engine** | **Enable Web Search Augmentation**, ⚠️ search key (Save, Test, Clear), **Drug Interaction AI Cascade**, ⚠️ **Cloud transcription (patient consent required)** |
| **Offline STT** | Speech models: MediBeng STT, Bengali Zipformer STT, Whisper Base STT. Buttons to fetch, use, verify and ⚠️ delete each one: the doctor's to press. Same page as the **Offline AI Models** card. |
| **Knowledge** | The doctor's own reference notes for the AI (not the Knowledge Hub book). **Add entry**, **Import file**, ⚠️ Delete |
| **Usage** | Spend and calls this month; **Export CSV** copies to the clipboard |
| **Saved** | Same as Saved AI Responses |
| **Audit** | AI sources, call log, patient access log. **Refresh now**, **Reset session tally**, ⚠️ **Clear call log** |
| **QA Tests** | **Run Local Model QA**, **Run Cloud Model QA** (developer checks) |
| **Sessions** | Scribe sessions |

---
## (g) Everything else
| Page | Options |
|---|---|
| **Display & Zoom** | Slider or 75, 80, 85, 90, 95, 100% (*100%*); **Reset to 100%**. Cannot go above 100%. |
| **Active Sessions** | Devices signed in; **Refresh**; ⚠️ **Revoke** one, ⚠️ **Logout Other Devices**, ⚠️ **Logout All Devices** (this one too). Each asks. |
| **Investigation Reports** | Reading of uploaded reports: **Ask every time** (*default*), **Backend OCR** (needs internet), Gemini with the doctor's own key, **Local AI**, **Local OCR** (offline), **Never run OCR**. **On-device report reader**: the doctor can add it, or press **Offer this again**. OCR only pre-fills: the doctor confirms every value. |
| **Drug Database** | Fetches missing drug facts from the web. **এখন চালান / Run Now**, last report, search a generic → **Update**, **View Drug Info** |
| **Investigation Data Parity** | Technical check. **Compare pipelines** is read only; **Run backfill, then compare** writes: leave to the developer |
| **Login Screen Image** | **Upload New Image**; ⚠️ **Reset to Default** (asks) |
| **Check for Updates** | Opens the update window |

---
## ⚠️ Never without the doctor's clear yes
1. **Clear All Local Data** → **⚠️ Clear All Data?** → **Yes, Delete Everything**. Deletes patients, prescriptions, appointments, files, saved sign-in and preferences on this Mac. "This action CANNOT be undone!" Despite the card's subtitle, it does **not** show a review of unsynced visits first. Work not yet uploaded is lost.
2. **Logout**. If work is not uploaded it asks **Not uploaded yet** (**Cancel** / **Log out anyway**): unsent *prescriptions* stay, unsent *patients* are removed from this Mac. If everything is uploaded it logs out **at once, with no question**.
3. **Logout All Devices**, **Logout Other Devices**, **Revoke**.
4. **Leave** on **Unsaved changes**; **Discard draft** on **Restore prescription draft?** (choices: **Keep for later** / **Discard draft** / **Restore**). Safe choice: Keep for later. A kept draft can still be replaced by new work for the same patient.
5. Any **Delete** (profile, recording, saved response, key, phrase, session, speech model).
6. Any **Reset** (My Lists, sections, titles, columns, order sheet, hospital form, my default). Marked "no question asked" above where it acts at once.
7. AI keys, cloud transcription, and the three alert switches.
