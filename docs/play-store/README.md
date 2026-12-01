# PlayNest στο Google Play: δοκιμή στο Play Console

Όλα όσα χρειάζονται για να ανέβει το `gr.playnest.app` στο **Internal testing** από τον εταιρικό λογαριασμό της Viorilo Digital, και μετά στην παραγωγή.

> **Σε αυτή την έκδοση όλα είναι δωρεάν.** Το Plus είναι ανοιχτό για όλους (`PLUS_FREE = true` στο `src/lib/plus.ts`): και οι 250 δραστηριότητες, τα θέματα εποχής, τα packs, το 7-Day Challenge, τα printables και έως 3 παιδιά. Δεν υπάρχουν αγορές μέσα στην εφαρμογή.
> Το PlayNest AI και η αναγνώριση φωτογραφίας είναι κλειστά (`AI_ENABLED = false`), γιατί χρειάζονται το κλειδί `ANTHROPIC_API_KEY`. Στη θέση τους δουλεύουν χωρίς σύνδεση το **Smart Pick** και το **«Παίξε με ό,τι έχεις»**.

---

## 1. Το αρχείο που ανεβαίνει (AAB)

`app-release.aab`, υπογεγραμμένο με το κλειδί PlayNest (το **upload key** του Play Console). Το Google Play κρατά δικό του κλειδί για την τελική υπογραφή (Play App Signing, ενεργό από προεπιλογή).

Νέο AAB: GitHub → **Actions** → **Build PlayNest for Google Play** → **Run workflow** → κατέβασε το artifact **PlayNest-Play-Store-AAB**. Κάθε build παίρνει μεγαλύτερο `versionCode` αυτόματα, οπότε ανεβαίνει πάνω από το προηγούμενο.

> Το APK του δημόσιου συνδέσμου (GitHub) έχει άλλη υπογραφή από την έκδοση του Play. Όποιος έχει εγκαταστήσει το APK κάνει μία φορά απεγκατάσταση πριν βάλει την έκδοση του Play.

## 2. Δημιουργία εφαρμογής

Play Console → **Create app**
- App name: **PlayNest – Ιδέες παιχνιδιού**
- Default language: **Greek – el-GR**
- App or game: **App** · Free or paid: **Free**
- Αποδοχή δηλώσεων (Developer Program Policies, US export laws)

## 3. Internal testing (η γρήγορη δοκιμή)

1. **Test and release → Testing → Internal testing → Testers** → Create email list (π.χ. «PlayNest team») → πρόσθεσε τα Gmail των δοκιμαστών (έως 100).
2. **Releases → Create new release** → ανέβασε το `app-release.aab` → Release name `2.0.0` → Release notes (παρακάτω) → **Save → Review release → Start rollout to Internal testing**.
3. Στην καρτέλα **Testers** αντέγραψε το **Join on the web** link και άνοιξέ το από το κινητό, με τον ίδιο λογαριασμό Google → **Accept invite** → **Download it on Google Play**.
4. Η πρώτη φορά θέλει λίγα λεπτά ως λίγες ώρες μέχρι να φανεί στο Play.

> Ο λογαριασμός είναι **εταιρικός (organization)**, οπότε **δεν** ισχύει ο κανόνας «12 testers για 14 μέρες σε Closed testing» που έχουν οι νέοι προσωπικοί λογαριασμοί. Μετά τη δοκιμή μπορείς να πας κατευθείαν στην παραγωγή.

**Release notes (el-GR):**
```
<el-GR>
Πρώτη έκδοση του PlayNest: 250 δραστηριότητες για παιδιά 1–8 ετών, θέματα εποχής, εβδομαδιαίο πρόγραμμα, αστεράκια και ανταμοιβές, εργαλεία για γονείς. Όλα δωρεάν.
</el-GR>
<en-US>
First release of PlayNest: 250 activities for children aged 1–8, seasonal themes, a weekly plan, stars and rewards, and parent tools. Everything free.
</en-US>
```

### Τι να δοκιμάσεις στο κινητό
- [ ] Εγκατάσταση από το Play και πρώτο άνοιγμα (οθόνη υποδοχής, ξενάγηση ❓)
- [ ] «Βρες μου κάτι τώρα», Explore, μια δραστηριότητα που παλιά ήταν Plus (π.χ. «Πύραυλος από χαρτόκουτο»): πρέπει να ανοίγει χωρίς κλείδωμα
- [ ] Λειτουργία παιχνιδιού με χρονόμετρο, αστεράκι στο τέλος
- [ ] Εβδομάδα και υπενθύμιση (ειδοποίηση την ώρα που ορίζεις)
- [ ] Plus → Smart Pick, «Παίξε με ό,τι έχεις», 7-Day Challenge, Printables, δεύτερο παιδί
- [ ] Εναλλαγή γλώσσας ΕΛ/EN, κουμπί «πίσω» του Android, χωρίς internet

## 4. Store listing (Grow → Store presence → Main store listing)

Πρόσθεσε και **English (United States) – en-US** από το **Manage translations → Add your own translations**.

### Ελληνικά (el-GR)

**App name (≤30):** `PlayNest – Ιδέες παιχνιδιού`

**Short description (≤80):** `250 ιδέες παιχνιδιού για παιδιά 1–8 ετών, για κάθε στιγμή. Όλα δωρεάν.`

**Full description:**
```
Τι θα κάνουμε σήμερα; Το PlayNest δίνει στους γονείς έτοιμες, απλές ιδέες παιχνιδιού χωρίς οθόνες για παιδιά 1–8 ετών, ανάλογα με την ηλικία, τον χρόνο που έχετε και το μέρος όπου βρίσκεστε.

🎨 250 αναλυτικές δραστηριότητες
Δημιουργικές, μαθησιακές, κινητικές και ήρεμες, για το σπίτι, έξω, το αυτοκίνητο ή το εστιατόριο. Κάθε μία έχει υλικά του σπιτιού, απλά βήματα και τις δεξιότητες που καλλιεργεί.

✨ Μια ιδέα, τώρα
Πατήστε «Βρες μου κάτι τώρα» και έχετε ιδέα για την ηλικία του παιδιού σε ένα δευτερόλεπτο. Ή διαλέξτε γρήγορη λύση: βρέχει, χωρίς υλικά, 10 λεπτά, έχει ενέργεια, πριν τον ύπνο, στο αυτοκίνητο ή στο εστιατόριο.

🎄 Θέματα εποχής
Χριστούγεννα, Πρωτοχρονιά, Απόκριες, Πάσχα, καλοκαίρι, σχολείο, φθινόπωρο και Halloween. Αλλάζουν μόνα τους με το ημερολόγιο.

▶️ Λειτουργία παιχνιδιού
Ένα βήμα τη φορά, με μεγάλα γράμματα και χρονόμετρο, για να ασχολείστε με το παιδί και όχι με την οθόνη.

⭐ Αστεράκια, αυτοκόλλητα και ανταμοιβές
Κάθε δραστηριότητα δίνει ένα αστεράκι. Ορίστε δικές σας ανταμοιβές και τυπώστε δίπλωμα με το όνομα του παιδιού.

📅 Εβδομαδιαίο πρόγραμμα και υπενθύμιση
7 ισορροπημένες ιδέες για την εβδομάδα και καθημερινή υπενθύμιση την ώρα που σας βολεύει.

🧰 Εργαλεία για γονείς
Οπτικό χρονόμετρο, ρουτίνες «Τώρα → Μετά», τροχός συναισθημάτων και ένα λεπτό ανάσες για ηρεμία.

👑 Plus, δωρεάν για όλους
Smart Pick, «Παίξε με ό,τι έχεις», packs, 7-Day Challenge, printables και έως 3 παιδιά με κοινές δραστηριότητες για αδέλφια.

📊 Πρόοδος και ημερολόγιο
Μέρες στη σειρά, σήματα και μικρές σημειώσεις για να θυμάστε τις ωραίες στιγμές.

🔒 Χωρίς λογαριασμό, χωρίς διαφημίσεις, χωρίς αγορές. Τα δεδομένα μένουν στη συσκευή σας και η εφαρμογή δουλεύει και χωρίς internet.

Το PlayNest απευθύνεται σε γονείς και κηδεμόνες. Όλες οι δραστηριότητες γίνονται με την επίβλεψη ενήλικα.
```

### English (en-US)

**App name (≤30):** `PlayNest – Play ideas`

**Short description (≤80):** `250 screen-free play ideas for kids aged 1–8, for every moment. All free.`

**Full description:**
```
What shall we do today? PlayNest gives parents ready-made, simple, screen-free play ideas for children aged 1–8, matched to their age, the time you have and where you are.

🎨 250 detailed activities
Creative, learning, active and calm, for home, outdoors, the car or a restaurant. Each one uses things you already have at home, with simple steps and the skills it builds.

✨ An idea, right now
Tap "Find something now" and get an idea for your child's age in a second. Or pick a quick fix: rainy day, no materials, 10 minutes, lots of energy, before bed, in the car or at a restaurant.

🎄 Seasonal themes
Christmas, New Year, Carnival, Easter, summer, back to school, autumn and Halloween. They change on their own with the calendar.

▶️ Play mode
One step at a time, in large text, with a timer, so your attention stays on your child, not the screen.

⭐ Stars, stickers and rewards
Every activity earns a star. Set your own rewards and print a certificate with your child's name.

📅 Weekly plan and reminder
7 balanced ideas for the week and a daily reminder at a time that suits you.

🧰 Parent tools
Visual timer, "Now → Next" routines, a feelings wheel and a one-minute breathing break.

👑 Plus, free for everyone
Smart Pick, "Play with what you have", packs, the 7-Day Challenge, printables and up to 3 children with shared sibling activities.

📊 Progress and journal
Days in a row, badges and short notes to remember the good moments.

🔒 No account, no ads, no purchases. Your data stays on your device and the app works offline.

PlayNest is made for parents and caregivers. All activities are done with adult supervision.
```

### Γραφικά (στον φάκελο αυτό)

| Πεδίο | Αρχείο |
|---|---|
| App icon (512×512) | `icon-512.png` |
| Feature graphic (1024×500) | `feature-graphic-el.png` · `feature-graphic-en.png` |
| Phone screenshots (1080×1920, 2–8) | `screenshots-el/1-home.png … 8-week.png` · `screenshots-en/…` |

**Store settings:** Category **Parenting** · Tags: Parenting, Education, Kids & family · Email **info@viorilo.gr** · Website **https://playnest-family.kosbouris.workers.dev**

## 5. App content (Policy and programs → App content)

| Ενότητα | Απάντηση |
|---|---|
| **Privacy policy** | https://playnest.kosbouris.workers.dev/privacy.html |
| **App access** | All functionality is available without special access |
| **Ads** | No, my app does not contain ads |
| **Content rating** | Ερωτηματολόγιο IARC, κατηγορία *Reference, News, or Educational*. Όλα «No» (βία, σεξ, γλώσσα, ουσίες, τζόγος). Users interact / share content: No. Shares location: No. Digital purchases: No. Αναμενόμενο: PEGI 3 / Everyone |
| **Target audience and content** | Ηλικίες **18 and over** (η εφαρμογή είναι για γονείς). «Could your app unintentionally appeal to children?» → **No**. (Αν διαλέξεις ηλικίες κάτω των 13, μπαίνει στο πρόγραμμα Families με επιπλέον απαιτήσεις.) |
| **News app** | No |
| **Health apps** | No health features |
| **Government app** | No |
| **Financial features** | My app doesn't provide any financial features |
| **Data safety** | Βλ. παρακάτω |

### Data safety

Σε αυτή την έκδοση η εφαρμογή **δεν στέλνει δεδομένα πουθενά**: προφίλ, αγαπημένα, ημερολόγιο, ανταμοιβές και υπενθυμίσεις μένουν μόνο στη συσκευή (το AI είναι κλειστό).

- **Does your app collect or share any of the required user data types?** → **No**
- Έτσι η ενότητα κλείνει με «No data collected» και «No data shared».

> Αν αργότερα ανοίξει το PlayNest AI (`AI_ENABLED = true`), η δήλωση αλλάζει: Photos (Snap & Play, ephemeral), Other user-generated content (κείμενο υλικών, ephemeral), Device or other IDs (τυχαίο αναγνωριστικό, 2 ημέρες), όλα προαιρετικά, για App functionality / Fraud prevention, κρυπτογραφημένα (HTTPS). Η Anthropic είναι service provider, οπότε δεν μετράει ως sharing.

## 6. Παραγωγή (όταν πάει καλά η δοκιμή)

**Test and release → Production → Countries/regions** (π.χ. Ελλάδα, Κύπρος) → **Create new release** → **Add from library** (το ίδιο AAB) → **Send for review**. Ο πρώτος έλεγχος παίρνει συνήθως από λίγες μέρες ως μία εβδομάδα.

## 7. Για αργότερα

- **Συνδρομή Plus:** σύνδεση του Google Play Billing, `PLUS_FREE = false`, δήλωση «Contains in-app purchases».
- **PlayNest AI:** `ANTHROPIC_API_KEY` στο Cloudflare (`wrangler secret put ANTHROPIC_API_KEY`), `AI_ENABLED = true`, νέα δήλωση Data safety (παραπάνω).
- **iOS / App Store.**
