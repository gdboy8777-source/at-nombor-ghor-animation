# আট নম্বর ঘর — Ultra-Detailed Cinematic 2D Storyboard

**Project:** Bangla Story Worlds  
**Genre:** Realistic Scary / Crime Thriller (কোনো ভূত, জিন বা অতিপ্রাকৃত ঘটনা নেই)  
**Format:** 2D cinematic animation, narration-led  
**Narration source:** ব্যবহারকারীর সর্বশেষ সংশোধিত “আট নম্বর ঘর” স্ক্রিপ্ট  
**Primary production rule:** Audio narration-ই হবে edit-এর master track। শটের দৈর্ঘ্য আগে থেকে অনুমান করে lock করা যাবে না। চূড়ান্ত TTS audio তৈরি হওয়ার পর narration anchor-এর শুরু ও শেষ ধরে প্রতিটি শটের in/out বসাতে হবে।

---

## 1. এই স্টোরিবোর্ড কীভাবে ব্যবহার করবে

এই ডকুমেন্টটি ইচ্ছা করেই **audio-first** করে বানানো। এখানে প্রতিটি শটের সঙ্গে একটি নির্দিষ্ট **Narration Anchor** আছে। TTS অডিও তৈরি হলে সেই বাক্য বা বাক্যাংশ waveform/transcript-এ খুঁজে বের করবে। ওই anchor শুরু হওয়ার মুহূর্তে শট শুরু হবে, anchor শেষ হলে পরের শটে যাবে। কোনো শটের জন্য ৪ সেকেন্ড, ৬ সেকেন্ড বা ১০ সেকেন্ড আগে থেকে ধরে নেওয়া হয়নি, কারণ TTS voice, pace, pause ও expression বদলালে duration-ও বদলাবে।

### Sync workflow

1. প্রথমে চূড়ান্ত narration text অপরিবর্তিত রেখে TTS audio render করবে।
2. অডিওকে ছোট ছোট phrase/paragraph অনুযায়ী marker দেবে। Marker নাম হবে `A001`, `A002` ইত্যাদি।
3. এই storyboard-এর `Narration Anchor`-এর শব্দগুলো transcript-এ খুঁজে সংশ্লিষ্ট marker বসাবে।
4. কোনো anchor যদি একাধিক বাক্য জুড়ে থাকে, সেগুলোকে একই shot-এ রাখতে হবে কেবল তখনই, যখন ভিজ্যুয়াল একই থাকে। অর্থ বা স্থান বদলালে একই narration phrase-এর মাঝেও cut করা যাবে।
5. শটের শুরুতে ২–৫ frame visual anticipation এবং বাক্য শেষের পর ২–৬ frame reaction/hold রাখা যেতে পারে; এগুলো audio-র নীরবতা বা পরের বাক্যের সঙ্গে মিলিয়ে ঠিক করতে হবে। এগুলো fixed duration নয়।
6. Narration-এর কোনো শব্দ বাদ দেওয়া, নিজের মতো করে paraphrase করা বা storyboard-এর সুবিধার জন্য narration-এর ক্রম বদলানো যাবে না।
7. narrator এক কণ্ঠে সব সংলাপ পড়লে চরিত্রের মুখে জোর করে lip-sync করাবে না। dialogue scene-এ চরিত্রের gesture, body language, reaction, eye-line ও action দেখাবে। আলাদা character voice track থাকলেই কেবল lip-sync করবে।

### Timeline naming

- `A001` = narration anchor marker, audio timeline-এ বসবে।
- `S001` = storyboard shot ID।
- `E01` = environment/location ID।
- `C01` = character ID।
- `P01` = prop ID।
- Remotion sequence/clip-এর নাম হবে `S001_A001` ধরনের, যাতে audio marker ও shot আলাদা করে চিনতে সুবিধা হয়।

---

## 2. Visual direction / overall look

### Art direction

- **Style:** cinematic 2D hand-crafted animation; flat cartoon cutout নয়। Shape language সহজে পড়া যায়, কিন্তু environment ও character-এ material detail থাকবে।
- **Linework:** পরিষ্কার, controlled outline; মুখের expression-এর জন্য চোখ, ভ্রু, ঠোঁট, গাল ও jawline আলাদা readable shape হবে।
- **Lighting:** রাতের দৃশ্যে cool blue/green ambient + warm sodium/security bulb pools। ভয়ের দৃশ্য মানেই কালো frame নয়; দরজা, তালা, হাত, মুখ ও clue পড়তে হবে।
- **Depth:** foreground object, character plane, background architecture আলাদা layer-এ থাকবে। Parallax কেবল তখনই, যখন camera move আছে।
- **Texture:** টিনের চাল, পুরোনো কংক্রিট, স্যাঁতসেঁতে দেয়াল, লোহার তালা, ধুলা, বস্তার বোনা পাট, চালের দানা, প্লাস্টিকের ত্রিপল, কাঠের প্যালেট ও ময়লা মেঝেতে ভিন্ন texture দেখাতে হবে। একই generic texture সব জায়গায় ব্যবহার করা যাবে না।
- **Motion:** idle character-কে জীবন্ত রাখতে subtle breathing, weight shift, eye darts, finger movement, cloth settling ও blink থাকবে। তবে অকারণে হাত-পা নড়বে না।
- **Mood:** grounded industrial realism. কোনো supernatural visual, ghost silhouette, floating light, অস্বাভাবিক shadow বা horror cliché থাকবে না।

### Palette progression

- **Setup / দিনের গুদাম:** dusty warm beige, faded mustard, muted cement grey, rust brown.
- **রাতের গুদাম:** deep blue-grey shadows, dull green industrial tint, isolated warm bulbs.
- **Discovery:** cool neutral light + focused flashlight beam; evidence readable থাকবে।
- **Confrontation:** warm truck headlight বনাম cool warehouse shadow; চরিত্রের silhouette পরিষ্কার।
- **Aftermath:** desaturated morning grey, পরে Monir-এর ঘরে warm natural daylight; আবেগের দৃশ্যে আলো নরম হবে, অতিরিক্ত golden glow নয়।

---

## 3. Character continuity bible

### C01 — জামিল (narrator / night guard)
- বয়স: ২৬–২৯। গড়ন: slim-to-average, পরিশ্রমী কিন্তু ক্লান্ত শরীর।
- মুখ: লম্বাটে-ডিম্বাকৃতি, গালের হাড় হালকা prominent, চোখে ঘুমের ঘাটতির ছাপ।
- চুল: ছোট কালো চুল, সাধারণ side-combed; দাড়ি থাকলে হালকা stubble, shot-to-shot একই।
- পোশাক: faded slate-blue/grey shirt, dark trousers, পুরোনো black/brown sandal বা জুতা; ডিউটিতে সস্তা ঘড়ি, কোমরে key ring, হাতে flashlight। পকেটে budget phone।
- Acting arc: প্রথমে চাকরি বাঁচানোর সতর্কতা → কৌতূহল → সন্দেহ → ভয় ও দ্বিধা → নৈতিক সিদ্ধান্ত → মনিরের কাছে গিয়ে অপরাধবোধ/সহমর্মিতা।
- **Continuity lock:** ফোন, flashlight, key ring কোন হাতে আছে তা shot-to-shot মিলবে। জরুরি অ্যালার্ম চাপার আগে phone হাতে; অ্যালার্মের জন্য হাত বদলালে action স্পষ্ট দেখাতে হবে।

### C02 — শাহেদ সাহেব (warehouse manager)
- বয়স: ৪০–৪৫। মাঝারি গড়ন, পরিচ্ছন্ন কিন্তু দামি নয় এমন পোশাক।
- মুখ: চওড়া কপাল, ছোট চোখ, trimmed moustache বা clean-shaven; একবার ঠিক করা design পুরো গল্পে অপরিবর্তিত।
- পোশাক: pale cream/white office shirt, dark trousers, belt, wristwatch; অফিসে clip-board/ledger। রাতে shirt sleeve গুটানো থাকতে পারে, তবে continuity বজায় থাকবে।
- Acting arc: নিয়ন্ত্রিত ভদ্রতা → এড়িয়ে যাওয়া → সতর্ক করা → ভয় দেখানো → চাপে aggressive → প্রমাণের সামনে ভেঙে পড়া।
- **Rule:** শুরুতেই তাকে cartoon villain বানানো যাবে না। তার ভয়ংকর দিকটা আচরণের ছোট পরিবর্তনে প্রকাশ পাবে।

### C03 — রতন (accountant / witness)
- বয়স: ২৪–২৬। চিকন গড়ন, চোখে ক্লান্তি, কপালে ঘাম।
- পোশাক: faded light-green/checked shirt, dark trousers; অফিসে pen pocket, হাতে হিসাবের খাতা। আট নম্বর ঘরে আটকে থাকার দৃশ্যে একই শার্ট ধুলা-মাখা ও কুঁচকে থাকবে; আলাদা পোশাক দেখানো যাবে না।
- Acting arc: সাবধানী, কথা চেপে রাখা → ভয় → evidence লুকানো → বন্দি অবস্থায় মরিয়া সাহায্য চাওয়া → উদ্ধারের পর নির্বাক স্বস্তি।
- **Continuity lock:** তার কাছে থাকা আসল কাগজ জামার ভেতরে লুকানো; বাইরে আনার আগে কাগজ দৃশ্যমান করা যাবে না।

### C04 — মনির (former guard)
- বয়স: ৫৮–৬২। শুকনো শরীর, কাঁধ একটু ঝুঁকে থাকে, মুখে বয়সের রেখা।
- পোশাক: পুরোনো ধূসর/বাদামি শার্ট, ফিকে লুঙ্গি বা সাধারণ trousers, পুরোনো sandal; হাতে ভাঁজ করা কাগজ।
- Acting: অপমানিত কিন্তু ভেঙে পড়া নয়; নিজের নির্দোষিতা বোঝাতে চিৎকার করে না। চোখ নামিয়ে কথা বলে, কঠিন কথার পর দীর্ঘ নীরবতা।

### C05 — মালিক
- বয়স: ৫০–৫৫। অপেক্ষাকৃত সচ্ছল, পরিপাটি shirt, dark vest/waistcoat optional।
- Character function: তিনি deus ex machina নন; জামিলের call পাওয়ার পর পুলিশসহ আসেন। তার আগমন ঘটনার তদন্ত শুরু করে, কিন্তু সব সমস্যার তাৎক্ষণিক জাদুকরি সমাধান নয়।

### C06 — পুলিশ / পাশের পাহারাদার / ট্রাক কর্মী
- Supporting cast; প্রত্যেকের design আলাদা silhouette-এ পড়তে হবে। একই মুখ copy-paste করে crowd বানানো যাবে না।
- Police uniform স্থানীয় পরিবেশের সঙ্গে সামঞ্জস্যপূর্ণ; insignia বা badge অতিরঞ্জিত/ভুলভাবে readable text বানানো যাবে না।

---

## 4. Environment & prop bible

### E01 — গুদামের বাইরের এলাকা
- শহরের প্রান্তে শিল্প/ব্যবসায়িক অঞ্চল; রাস্তার পাশে কয়েকটি warehouse, shutter দোকান, বিদ্যুতের খুঁটি, দূরে ট্রাকের silhouette।
- দিনের বেলা ধুলা, মাল ওঠানামা, রিকশা/ভ্যান/ট্রাকের চলাচল; রাতের বেলা প্রায় ফাঁকা।
- রাস্তার দিক, front gate ও rear gate-এর geography সব shot-এ consistent রাখতে হবে।

### E02 — গুদামের মূল হল
- লম্বা corrugated metal roof, exposed truss, concrete floor, stacked jute rice sacks, কিছু প্যালেট, hand trolley, hanging industrial bulbs।
- room numbering: ১–৭ এক পাশে; ৮ নম্বর মাঝামাঝি/পেছনের অংশে; ৯–১২ অন্য অংশে। Layout একবার স্থির করে top-down map বানাতে হবে।
- চালের বস্তার উচ্চতা নিরাপদ ও believable; চরিত্রের ওপর অস্বাভাবিকভাবে হেলে থাকা stack নয়।

### E03 — আট নম্বর ঘর (front)
- ভারী পুরোনো metal door, rusted latch, বড় padlock, দরজার নিচে ধুলা ও সরু drag mark।
- দরজার নম্বর “৮” স্পষ্ট থাকবে, কিন্তু প্রতিটি shot-এ একই পাশে/উচ্চতায়।
- দরজার নিচ দিয়ে অল্প আলো বের হওয়ার visual কেবল প্রথম রাতের sound clue-তে; পরে clue-এর সঙ্গে consistent রাখবে।

### E04 — আট নম্বর ঘরের গোপন rear shutter
- ঘরের পেছনের দেয়ালে নিচু/মাঝারি উচ্চতার steel rolling shutter; বাইরে ভাঙা কাঠের pallet ও sack দিয়ে partially concealed।
- ভেতরের wall partition দিয়ে front door ও rear shutter একই room-এ যুক্ত।
- rear shutter খোলার direction ও truck loading geography establish করতে wide shot ব্যবহার করতে হবে।

### E05 — ম্যানেজারের অফিস
- ছোট কক্ষ; metal desk, হিসাবের ledger, calculator, steel almirah, plastic chair, desk fan, wall calendar, fluorescent tube.
- হিসাবের খাতায় “৮ নম্বর ঘর” এবং বস্তার সংখ্যা visual insert-এ বোঝাতে হবে; অপ্রয়োজনীয় ক্ষুদ্র লেখা তৈরি করে readable text-এর সমস্যা করা যাবে না।

### E06 — মনিরের বাড়ি
- গ্রামের ছোট টিনের ঘর, মাটির/সিমেন্টের উঠান, পুরোনো চেয়ার, দরজার পাশে ভাঙা সাইকেল।
- ভেতরে সাধারণ খাট, মশারি গুটানো, টিনের ট্রাংক, জানালা দিয়ে বিকেলের natural light। Poverty-কে caricature করা যাবে না।

### Props
- P01 flashlight: slim black metal torch; beam cone consistent.
- P02 key ring: কয়েকটি চাবি; আট নম্বর ঘরের key আলাদা shape-এ চেনা যাবে।
- P03 old padlock: rusted body, একই damage mark.
- P04 ledger: brown/green cover, handwritten columns; একই prop close-up-এ থাকবে।
- P05 Monir’s duty diary: small, worn, brown notebook, folded page.
- P06 Ratan’s evidence paper: folded, handwritten records; শার্টের ভেতরে hidden.
- P07 phone: dark budget smartphone; screen brightness low; recorded video UI readable না হলেও recording indicator বোঝা যাবে।
- P08 truck: small medium-duty cargo truck, faded off-white/blue body; rear gate approach consistent.
- P09 alarm button: red emergency button on wall near office entrance.
- P10 sacks: jute texture, same printed lot/number marks; repeated sacks must look like same batch.

---

## 5. Camera & animation grammar

- **Hook:** immediate close-up, controlled push-in, no long establishing shot before hook lands.
- **Suspense:** slow lateral track, foreground obstruction, flashlight reveal, negative space; camera move যেন কারণবিহীন না হয়।
- **Evidence:** insert/macro shot; text/number enough readable or visually simplified, but no gibberish pseudo-text.
- **Dialogue:** over-the-shoulder, reaction close-up, hands, eye-line. Narrator VO হলে spoken wordsের সঙ্গে mouth flapping নয়।
- **Confrontation:** stable medium-wide to show geography, তারপর selective close-ups. Axis 180° rule বজায় থাকবে।
- **Emotion:** no melodramatic tears; pause, gaze, hand movement, breath, posture দিয়ে emotion দেখাতে হবে।
- **Transitions:** cut on action, sound bridge, motivated match cut. Random zoom, whip-pan, glitch transition ব্যবহার নয়।

---

# 6. Ultra-Detailed Shot List

> প্রতিটি shot-এর **Narration Anchor** হলো চূড়ান্ত TTS transcript-এ খুঁজে পাওয়ার বাক্য/বাক্যাংশ। Audio render করার আগে কোনো duration final করবে না। Shot duration অডিওর anchor-এ যতটুকু সময় লাগে সেটাই। দীর্ঘ anchor-কে একই ভিজ্যুয়াল ধরে রাখতে হবে এমন নয়; প্রয়োজন হলে subshot-এ ভাঙা যাবে, তবে narration order অপরিবর্তিত থাকবে।

## SEQUENCE 01 — Cold open: তালাবদ্ধ ঘরের অসম্ভব হিসাব

### S001 — “ছয় মাস ধরে বন্ধ একটা ঘর…”
- **Narration Anchor:** “ছয় মাস ধরে বন্ধ একটা ঘর থেকে প্রতি দশ দিন পরপর আঠারো বস্তা চাল বের হতো।”
- **Visual:** একদম কালো থেকে warehouse-এর আট নম্বর দরজার extreme close-up। মরিচা ধরা তালা frame-এর foreground-এ। পেছনে soft focus-এ চালের বস্তা। কাট করে ledger-এর পাতায় “৮ নম্বর ঘর” ও repeated sack count-এর visual pattern।
- **Camera:** padlock-এর ওপর ধীর push-in; ledger insert-এ hard cut।
- **Acting/Motion:** কোনো চরিত্র নয়। বাতাসে ধুলার অল্প কণা; fluorescent bulb খুব subtle flicker, যেন electrical light—অলৌকিক নয়।
- **Sync:** “ছয় মাস ধরে বন্ধ” বলার সময় তালা; “আঠারো বস্তা চাল বের হতো” বলার সময় ledger থেকে truck-এর ছায়ায় match cut।
- **Transition:** sound bridge হিসেবে দূরের truck engine, পরের shot-এ Jamal-এর হাত।

### S002 — তালা আর ধুলার দাগ
- **Narration Anchor:** “আমি নিজে ঘরটার সামনে দাঁড়াইয়া তালা পরীক্ষা করতাম। তালায় মরিচা ধরছিল। দরজায় ধুলা জমা ছিল।”
- **Visual:** জামিলের কাঁধের ওপর দিয়ে door inspection। তার আঙুল তালার মরিচা ছোঁয়, পরে দরজার নিচের drag mark-এ নামে।
- **Camera:** over-the-shoulder medium close-up → hand insert → floor-level low angle।
- **Acting:** জামিল ভ্রু কুঁচকে দাগ দেখে; সন্দেহ হলেও ভয় নয়।
- **Environment:** concrete floor-এর ধুলা, পুরোনো shoe marks, sack fibers।
- **Transition:** জামিলের চোখের close-up থেকে রাতের অন্ধকারে cut।

### S003 — নাম ধরে ডাক
- **Narration Anchor:** “আর যেই রাতে ঘরের ভিতর থেকে কেউ আমার নাম ধরে ডাকলো…”
- **Visual:** রাতের একই দরজা। জামিল frame-এর এক পাশে, door center-right। অন্ধকারের ভিতর দরজার পেছনে কোনো silhouette দেখাবে না। কেবল দরজার নিচে সামান্য shadow shift।
- **Camera:** locked medium shot; “আমার নাম ধরে ডাকলো” অংশে খুব ধীর push-in জামিলের মুখে।
- **Acting:** কাঁধ শক্ত, চোখ দরজায় আটকে যায়, গলা শুকিয়ে ঢোক গিলে।
- **Sound:** low industrial hum; narration ছাড়া অতিরিক্ত ghost sound নয়।
- **Transition:** জামিলের চোখের reflection-এ warehouse bulb; সেটি match cut হয়ে দিনের বেলার bulb/office light।

### S004 — “চোরটা আমার পাশেই” reveal hold
- **Narration Anchor:** “সেই রাতে আমি বুঝলাম, চোরটা ঘরের ভিতরে না। সে আমার পাশেই দাঁড়াইয়া আছে।”
- **Visual:** জামিল দরজার দিকে তাকিয়ে; background-এর গভীরতায় একজন মানুষের অস্পষ্ট কাঁধ/আকৃতি তার খুব কাছ দিয়ে বেরিয়ে যায়—এটি পরে manager হতে পারে, কিন্তু এখন মুখ reveal নয়। Jamal বুঝতে না পেরে সামান্য ঘুরে তাকায়।
- **Camera:** foreground জামিল sharp; background-এ শাহেদের out-of-focus silhouette; shallow-depth effect 2D layered blur দিয়ে।
- **Acting:** জামিলের চোখ এক মুহূর্তে পাশের দিকে যায়; দর্শক মানুষটিকে পুরো দেখে না।
- **Transition:** match cut to first day; cold open-এর অস্বস্তি বজায় রেখে দিনের আলো আসে।

## SEQUENCE 02 — চাকরি, দায়, গুদামের নিয়ম

### S005 — চাকরি নেওয়ার কারণ
- **Narration Anchor:** “ঘটনাটা শুরু হইছিল আমার চাকরির প্রথম সপ্তাহে। আব্বার চিকিৎসার জন্য অনেক টাকা ধার হইছিল।”
- **Visual:** ছোট বাসার টেবিলে ওষুধের প্যাকেট, ডাক্তারের prescription, ধার লিখে রাখা কাগজ। জামিল কাজের পোশাক গুছাচ্ছে। আব্বাকে পুরো অসুস্থতার নাটকীয় close-up নয়; খাটে বসা অসুস্থ বৃদ্ধের হাত/ওষুধ দেখালেই যথেষ্ট।
- **Camera:** medium interior, তারপর medicine ও debt note insert।
- **Acting:** জামিল হিসাবের কাগজ ভাঁজ করে পকেটে রাখে; পরিবারের দিকে তাকিয়ে সিদ্ধান্ত নেয়।
- **Transition:** জামিল দরজা দিয়ে বের হয়; cut to warehouse exterior।

### S006 — গুদামের প্রথম wide
- **Narration Anchor:** “তাই শহরের বাইরে একটা চালের গুদামে রাতের পাহারাদারের চাকরিটা পাইয়া আর কিছু ভাবি নাই।”
- **Visual:** শহরের প্রান্তের warehouse row; সামনে dusty road, electric pole, parked truck, signboard shape (নির্দিষ্ট brand/name নয়)। জামিল ছোট ব্যাগ ও flashlight নিয়ে গেটের সামনে।
- **Camera:** wide establishing, slow lateral pan থেকে জামিলের entrance।
- **Environment motion:** দূরে একটা রিকশা/ভ্যান পেরোয়; ধুলা; তারের ওপর পাখি।
- **Transition:** gate opening-এর sound bridge।

### S007 — ম্যানেজারের সঙ্গে প্রথম দেখা
- **Narration Anchor:** “গুদামের ম্যানেজার শাহেদ সাহেব প্রথম দিনই সব নিয়ম বুঝাইয়া দিলেন।”
- **Visual:** অফিসের সামনে শাহেদ ledger হাতে; জামিল সোজা হয়ে দাঁড়ানো। ম্যানেজার ভদ্র হাসি দিয়ে নিয়ম বোঝাচ্ছেন।
- **Camera:** balanced two-shot; manager slightly foreground authority position।
- **Acting:** শাহেদ calm, practiced gesture; জামিল মনোযোগ দিয়ে শুনছে।
- **Transition:** manager-এর pointing hand follow করে warehouse map/row of rooms।

### S008 — ঘরগুলোর layout
- **Narration Anchor:** “এক থেকে সাত নম্বর ঘরে চাল আর ডাল রাখা হয়। নয় থেকে বারো নম্বর ঘরে প্যাকেট করার মালামাল।”
- **Visual:** warehouse-এর simple top-down map overlay বা smooth tracking shot: rooms 1–7 sack stacks, 9–12 packaging materials। আট নম্বর door frame-এ আসে না এখনো।
- **Camera:** overhead layout shot থেকে ground-level tracking।
- **Production note:** room geography স্থির রাখতে master floorplan তৈরি করবে; পরের সব shot সেই floorplan মানবে।
- **Transition:** শাহেদের হাত frame আটকে দেয় এবং আট নম্বর দরজার দিকে point করে।

### S009 — আট নম্বর ঘরের নিষেধ
- **Narration Anchor:** “কিন্তু আট নম্বর ঘরটা বন্ধ… ওইদিকে যাওয়ার দরকার নাই।”
- **Visual:** শাহেদ দরজার সামনে থামে, হাত তুলে boundary নির্দেশ করে। Jamal পিছনে। Door-এর ৮ নম্বর plate prominent।
- **Camera:** medium two-shot থেকে door-এর low-angle insert।
- **Acting:** manager-এর হাসি সামান্য কমে; নির্দেশটি নরম কিন্তু চূড়ান্ত। জামিল সম্মতি জানায়।
- **Transition:** lock-এর close-up।

### S010 — নষ্ট মাল আর padlock
- **Narration Anchor:** “ছয় মাস আগে বৃষ্টির পানি ঢুইকা সব মাল নষ্ট হইছিল। তারপর থেকে ঘরটা বন্ধ।”
- **Visual:** short visual flashback: ওই room-এর floor-এ পুরোনো পানির দাগ, ভেজা/ক্ষতিগ্রস্ত sack-এর এক ঝলক; তারপর বর্তমানের মরিচা ধরা তালা। Flashback স্পষ্টভাবে অতীত, কিন্তু বেশি সময় নয়।
- **Camera:** door insert; flashback-এর জন্য quick dissolve, তারপর return cut।
- **Acting:** জামিল বিশ্বাস করে মাথা নাড়ে।
- **Transition:** narrator বলে “প্রথম দিন কিছু জিজ্ঞাসা করলাম না”—Jamal turns away, camera stays on door।

### S011 — ধুলার নিচে drag mark
- **Narration Anchor:** “তবে দরজার নিচে ধুলার মধ্যে একটা সরু দাগ ছিল। যেন কোনো ভারী জিনিস নিয়মিত টেনে নেওয়া হয়।”
- **Visual:** floor-level close-up; dust layer-এর মাঝখানে সরু পরিষ্কার scrape path door থেকে corridor-এর দিকে। পাশে দু-একটি rice grain।
- **Camera:** macro lateral slide along mark।
- **Acting:** জামিলের জুতার পা frame-এ থামে, কিন্তু সে দাগটা এখনই অনুসরণ করে না।
- **Transition:** day-to-night time transition via exterior light change।

## SEQUENCE 03 — ট্রাক, রতন, প্রথম সন্দেহ

### S012 — তৃতীয় রাতের truck
- **Narration Anchor:** “তৃতীয় রাতে ঘড়িতে দুইটা সতেরো বাজতেই পেছনের গেটের কাছে একটা ট্রাক থামলো।”
- **Visual:** wall clock close-up 2:17; cut to exterior rear gate। Truck headlight নিভে যায়; engine vibration-এর কারণে rear-view mirror/loose tarp কাঁপে।
- **Camera:** clock insert → wide through barred window → truck medium profile।
- **Sound:** engine idles then cuts; narration-এর নিচে restrained ambience।
- **Transition:** truck door open-এর cut।

### S013 — দুই লোক নেমে যাওয়া
- **Narration Anchor:** “ট্রাকের পেছন থেকে দুইজন লোক নামলো। একজনের হাতে টর্চ। আরেকজন গুদামের পেছনের দিকে গেল।”
- **Visual:** silhouettes নয়, বাস্তব মানুষের partial profile; একজন flashlight beam নিচু রাখে, অন্যজন wall-hugging route দিয়ে rear shutter-এর দিকে যায়।
- **Camera:** Jamal-এর POV through glass/door gap; slight handheld drift, খুব বেশি shake নয়।
- **Acting:** জামিল জানালায় ঝুঁকে দেখে, তারপর বের হতে চায় কিন্তু দ্বিধা করে।
- **Transition:** truck tail lamp dark হয়ে যায়; morning cut।

### S014 — manager-এর অস্বীকার
- **Narration Anchor:** “সকালে ম্যানেজারকে জিজ্ঞাসা করলাম, রাতে কোনো ট্রাক আইছিল নাকি?”
- **Visual:** office morning, শাহেদ ledger-এ চোখ রেখে বসে। Jamal দরজার পাশে দাঁড়িয়ে প্রশ্ন করে।
- **Camera:** Jamal OTS, manager medium close-up; answer-এর সময় manager-এর চোখ ledger থেকে ওঠে না।
- **Acting:** জামিলের tone neutral; শাহেদ dismissive।
- **Transition:** ledger page flip sound bridge।

### S015 — “কোন ট্রাক?”
- **Narration Anchor:** “তিনি আমার দিকে না তাকাইয়াই বললেন, কোন ট্রাক?”
- **Visual:** শাহেদের আঙুল ledger-এর line ধরে এগোয়; সে চোখ তোলে না। Jamal-এর মুখে সন্দেহ।
- **Camera:** manager hand insert → face close-up → Jamal reaction।
- **Acting:** manager controlled, চোখের পাতা সামান্য ধীর; কোনো villain smirk নয়।
- **Transition:** Jamal exit।

### S016 — রতনের প্রথম সতর্কতা
- **Narration Anchor:** “দ্বিতীয় দিন দুপুরে গুদামের হিসাবরক্ষক রতনের সঙ্গে কথা হইলো।”
- **Visual:** দুপুরের warehouse; Raton ছোট ডেস্কে হিসাব লিখছে, আশপাশে sacks এবং adding machine/calculator। জামিল পাশে এসে দাঁড়ায়।
- **Camera:** medium desk two-shot; ledger foreground।
- **Acting:** রতন প্রথমে স্বাভাবিক; আট নম্বরের কথা উঠতেই pen থামে।
- **Transition:** notebook cover closing।

### S017 — “যা দেখবেন, প্রশ্ন করবেন না”
- **Narration Anchor:** “এই গুদামে যা দেখবেন, তার সবকিছু নিয়া প্রশ্ন করবেন না।”
- **Visual:** রতন নিচু গলায় কথা বলে; frame-এর পেছনে শাহেদ office doorway দিয়ে যায়, রতন চোখের কোণে দেখে।
- **Camera:** tight two-shot, slight push-in; background manager blurred but identifiable।
- **Acting:** রতনের চোখ দরজা ও জামিলের মধ্যে দ্রুত যায়; জামিল অবাক।
- **Transition:** Raton closes ledger; match cut to old man at gate।

## SEQUENCE 04 — মনিরের অপবাদ

### S018 — গেটে মনির
- **Narration Anchor:** “সেইদিন রাতে গুদামে ঢুকেই দেখি গেটের পাশে একজন বয়স্ক মানুষ দাঁড়াইয়া।”
- **Visual:** late afternoon gate; Monir হাতের ছাতা ও ভাঁজ করা কাগজ নিয়ে অপেক্ষা করছে। Manager তাকে দেখে এগিয়ে আসে।
- **Camera:** exterior wide then medium two-shot; Jamal background থেকে দেখে।
- **Acting:** Monir শান্ত; manager বিরক্ত কিন্তু নিজেকে নিয়ন্ত্রণে রাখে।
- **Transition:** manager's pointing finger থেকে Monir-এর হাতে কাগজ।

### S019 — বকেয়া বেতন ও অপমান
- **Narration Anchor:** “আমার বাকি তিন দিনের বেতনটা চাইতে আইছি… চুরির দায়ে বের করা হইছে।”
- **Visual:** manager office doorway-এ দাঁড়িয়ে, Monir নিচু হয়ে কথা বলে। কোনো নাটকীয় ধাক্কা/মারধর নয়।
- **Camera:** medium side angle; Jamal over-the-shoulder foreground।
- **Acting:** Monir-এর হাত কাগজ ধরে সামান্য কাঁপে; manager হাতের ইশারায় তাকে সরতে বলে।
- **Transition:** manager office-এ ঢুকে দরজা বন্ধ করে; Monir Jamal-এর দিকে আসে।

### S020 — মনিরের গোপন তথ্য
- **Narration Anchor:** “আট নম্বর ঘরের তালা দেখে সব বিশ্বাস কইরেন না। ওই ঘরের পেছনেও একটা রাস্তা আছে।”
- **Visual:** Monir Jamal-কে গুদামের rear wall-এর দিকে চোখে ইশারা করে; হাত দিয়ে hidden shutter-এর আনুমানিক অবস্থান দেখায়।
- **Camera:** close two-shot, then rack-focus toward distant rear wall।
- **Acting:** Monir নিচু স্বরে; Jamal-এর মুখে প্রথম সত্যিকারের alarm।
- **Transition:** Monir-এর হাতের কাগজের দিকে insert।

### S021 — আঠারো বস্তার হিসাব
- **Narration Anchor:** “আমি হিসাব মেলাইতে গেছিলাম। আঠারো বস্তা চাল নষ্ট দেখাইছে, অথচ মাল ভালো ছিল।”
- **Visual:** Monir-এর folded paper close-up; handwritten figures, sack icon/row mark; তার ওপর warehouse sacks-এর match cut।
- **Camera:** insert → memory-like brief visual of good sacks under tarp।
- **Acting:** Monir-এর মুখে তিক্ততা; সে চোখ সরিয়ে নেয়।
- **Transition:** “পরদিন গুদামের খাতায় আমার নামে চুরির হিসাব লিখে রাখছে” — ledger insert।

### S022 — চাকরি হারানো ও বদনাম
- **Narration Anchor:** “পরদিন গুদামের খাতায় আমার নামে চুরির হিসাব লিখে রাখছে।”
- **Visual:** flashback: ledger-এ Monir-এর নামের পাশে sack count; manager-like হাত signature mark করে। পরের shot-এ Monir গেটের বাইরে দাঁড়িয়ে।
- **Camera:** close insert, then wide static frame যেখানে gate ধীরে বন্ধ হয়।
- **Acting:** Monir কোনো প্রতিবাদী নাটক করে না; শুধু বন্ধ গেটের দিকে তাকিয়ে থাকে।
- **Transition:** Jamal's troubled face → night corridor।

### S023 — নিজের চোখে দেখার সিদ্ধান্ত
- **Narration Anchor:** “নিজের চোখে দেখবেন। তারপর সিদ্ধান্ত নিয়েন।”
- **Visual:** Monir চলে যায়। Jamal তার পেছনে তাকিয়ে থাকে, তারপর আট নম্বর দরজার দিকে তাকায়।
- **Camera:** side profile Jamal; slow pan to door 8।
- **Acting:** জামিলের jaw set; সন্দেহ এখন সিদ্ধান্তে বদলাচ্ছে।
- **Transition:** night shift begins।

## SEQUENCE 05 — গোপন শাটার ও প্রমাণের চেষ্টা

### S024 — rear shutter খোঁজা
- **Narration Anchor:** “সেই রাতে আমি প্রথমবার আট নম্বর ঘরের পেছনে যাওয়ার চেষ্টা করলাম।”
- **Visual:** জামিল flashlight beam low রেখে প্যালেটের ফাঁক দিয়ে এগোয়। পেছনের দেয়াল ভেজা, paint খসে পড়া।
- **Camera:** tracking from behind at shoulder height; foreground pallets briefly occlude frame।
- **Acting:** cautious steps, pauses to listen।
- **Transition:** beam lands on steel shutter।

### S025 — গোপন শাটার
- **Narration Anchor:** “সত্যিই একটা পুরান শাটার ছিল। সামনে কয়েকটা ভাঙা কাঠের প্যালেট রাখা।”
- **Visual:** steel shutter partly hidden behind broken pallets and torn sacks. Lower edge-এ fresh scratch, পাশের দেয়ালে নতুন হাতের দাগ।
- **Camera:** reveal from dark foreground to medium-wide; then insert on shutter seam।
- **Environment:** dust disturbed; no supernatural mist।
- **Transition:** rice grains insert।

### S026 — রতনের বাধা
- **Narration Anchor:** “আমি মোবাইল বের কইরা ছবি তুলতে গেছিলাম। ঠিক তখন পিছন থেকে একটা গলা শুনলাম।”
- **Visual:** Jamal phone তুলতেই frame-এর পেছনে Raton এসে তার কবজি/ফোন আলতো নামিয়ে দেয়।
- **Camera:** phone insert → quick over-shoulder reveal; abrupt but controlled cut।
- **Acting:** Jamal startled; Raton urgent but not aggressive।
- **Transition:** Raton close-up।

### S027 — পরিবারের কথা বলে ভয় দেখানো
- **Narration Anchor:** “আপনি একা থাকেন। আপনার বাড়িতে ছোট ভাই আছে না?”
- **Visual:** Raton সরাসরি চোখে তাকায় না; জামিলের phone-এ family wallpaper থাকলে subtle insert, নইলে Jamal-এর expression-ই যথেষ্ট।
- **Camera:** tight two-shot, background shutter soft focus।
- **Acting:** Raton-এর ভয় নিজের জন্য নয়, Jamal-কে বিপদ থেকে সরাতে চাইছে। Jamal প্রশ্নবোধক দৃষ্টি দেয়।
- **Transition:** Raton চলে যায়; corridor-এর empty frame hold।

### S028 — হিসাবের দ্বৈততা
- **Narration Anchor:** “প্রতি দশ দিন পরপর আট নম্বর ঘরের নামে আঠারো বস্তা চাল নষ্ট দেখানো হইছে।”
- **Visual:** অফিসের ledger খুলে repeated entry-গুলোর insert; একই sack lot number অন্য stock page-এ আবার দেখা যায়।
- **Camera:** top-down desk shot; pen দিয়ে two entries connect করা, তারপর number match cut।
- **Acting:** Jamal-এর আঙুল দুই line-এর মধ্যে থামে; সে বুঝতে পারে একই মাল দুইবার দেখানো হচ্ছে।
- **Production note:** সংখ্যা/লেখা পরিষ্কার ও consistent; random AI-generated gibberish text নয়।
- **Transition:** ledger closes; sound carries into night truck।

### S029 — প্রমাণ করার সিদ্ধান্ত
- **Narration Anchor:** “সেই রাতে ডিউটিতে আসার আগে একটা সিদ্ধান্ত নিলাম। কিছু ঘটলে শুধু মুখে বলব না। প্রমাণ রাখব।”
- **Visual:** Jamal phone charge check করে, storage space দেখে, flashlight ও key ring ঠিক করে। Phone camera app খুলে প্রস্তুত।
- **Camera:** close inserts of phone, battery icon (generic), keys, flashlight।
- **Acting:** হাত দৃঢ়; দুশ্চিন্তা আছে কিন্তু সিদ্ধান্ত পরিষ্কার।
- **Transition:** clock face to 2:17।

### S030 — চুরির footage
- **Narration Anchor:** “দুইটা সতেরো… ট্রাকটা আবার আসলো… দুইজন লোক পেছনের শাটার খুললো।”
- **Visual:** Jamal-এর phone-camera POV; দুই লোক pallet সরায়, shutter ওঠায়, sack বের করে truck bed-এ তোলে। Sack lot mark একবার clearly দেখানো হবে।
- **Camera:** partially hidden angle through gap; slight hand-held tremble, তবে footage readable।
- **Acting:** লোকেরা trained, দ্রুত; একজন বারবার gate-এর দিকে তাকায়।
- **Sync:** ট্রাকের arrival, shutter open, sack loading—narration-এর পৃথক phrase-এ action sync।
- **Transition:** Jamal's phone screen reflected in manager's eye/light; manager light turns on।

### S031 — ধরা পড়ে যাওয়া
- **Narration Anchor:** “ঠিক তখন গুদামের অফিসের বাতি জ্বলে উঠলো।”
- **Visual:** sudden fluorescent light; Jamal ফোন নামিয়ে প্যালেটের আড়ালে। Shahid office থেকে বেরিয়ে আসে।
- **Camera:** light switch insert → wide warehouse rear area → manager medium shot।
- **Acting:** Jamal freezes; Shahid-এর চোখ প্রথমে truck, তারপর Jamal-এর দিকে যায়।
- **Transition:** manager asks question; shot/reverse-shot।

### S032 — manager-এর চাপা হুমকি
- **Narration Anchor:** “বেশি চালাকি ভালো না। তোমার চাকরির দরকার, না?”
- **Visual:** manager Jamal-এর খুব কাছে আসে না; দূরত্ব রেখে নিচু স্বরে কথা বলে। truck-এর crew background-এ মাল তোলে, যেন কাজ স্বাভাবিক।
- **Camera:** medium two-shot; manager frame-এর সামনে, Jamal পিছনে একটু ছোট মনে হয় এমন perspective।
- **Acting:** Shahid মৃদু হাসির ভান করে; Jamal চোখ নামায় কিন্তু ফোন লুকিয়ে রাখে।
- **Transition:** Jamal's clenched phone hand → next morning folded note।

### S033 — রতনের অনুপস্থিতি
- **Narration Anchor:** “পরদিন সকালে গুদামে ঢুকেই দেখি অফিসের দরজায় তালা। রতনের চেয়ার খালি।”
- **Visual:** morning office, empty chair, open drawer, absent ledger. Chair সামান্য পিছনে টানা।
- **Camera:** slow dolly-in toward empty chair; Jamal enters edge of frame।
- **Acting:** Jamal থেমে যায়, চোখ টেবিলের দিকে।
- **Transition:** folded paper on table insert।

### S034 — “আজ রাতের পর আর এখানে আসবেন না”
- **Narration Anchor:** “আমার টেবিলের ওপর একটা ভাঁজ করা কাগজ… আজ রাতের পর আর এখানে আসবেন না।”
- **Visual:** note খুলছে Jamal-এর হাত; লেখা readable large lettering বা graphic overlay হিসেবে simple। কোনো ভুল বানান নয়।
- **Camera:** macro insert, then Jamal reaction close-up।
- **Acting:** শ্বাস আটকে যায়; সে কাগজ ভাঁজ করে পকেটে রাখে।
- **Transition:** office door shadow stretches naturally as manager enters later।

## SEQUENCE 06 — মিথ্যা অভিযোগ ও ফাঁদ

### S035 — ম্যানেজারের অফিসে ডাকা
- **Narration Anchor:** “সন্ধ্যায় ডিউটিতে আসার পর ম্যানেজার আমারে অফিসে ডাকলেন।”
- **Visual:** অফিসের দরজা অর্ধেক খোলা; শাহেদ টেবিলের এক পাশে, সামনে ledger ও blank report form। Jamal দরজায় দাঁড়ায়।
- **Camera:** symmetrical office wide; door frame যেন psychological trap তৈরি করে।
- **Acting:** manager ঠান্ডা; Jamal সতর্ক।
- **Transition:** manager hand pushes ledger forward।

### S036 — চাল কম পাওয়ার অভিযোগ
- **Narration Anchor:** “গত রাতে গুদাম থেকে কয়েক বস্তা চাল কম পাওয়া গেছে। আপনার ডিউটি ছিল।”
- **Visual:** ledger-এর stock column, missing count-এর পাশে empty box; manager pen দিয়ে Jamal-এর duty name দেখায়।
- **Camera:** insert on ledger → Jamal close-up।
- **Acting:** Jamal প্রথমে অবিশ্বাসে তাকায়; পরে বোঝে তাকে ফাঁসানো হচ্ছে।
- **Transition:** manager asks for phone; cut to Jamal's pocket।

### S037 — ভিডিও চাওয়ার চেষ্টা
- **Narration Anchor:** “আপনার ফোনে তো গত রাতের ভিডিও আছে… ভিডিওটা আমাকে দেন।”
- **Visual:** Shahid হাত বাড়ায়; Jamal phone বের করে না। ফোন pocket-এর ভিতর থেকে glow করে না—screen off থাকবে।
- **Camera:** tight hand insert; two-shot with manager's extended palm。
- **Acting:** Shahid-এর আঙুল স্থির; Jamal-এর হাত pocket-এর ওপর চেপে আছে।
- **Transition:** blank report form slide।

### S038 — মিথ্যা কাগজে সইয়ের চাপ
- **Narration Anchor:** “দায়িত্বে অবহেলার কারণে গুদামের মালামাল হারিয়েছে।”
- **Visual:** form-এর ওপর statement; manager pen রেখে দেয়। Jamal কাগজ পড়ে, সই করে না।
- **Camera:** overhead desk shot; pen ও blank signature line prominent; then Jamal's eyes।
- **Acting:** শাহেদের patience শেষ হচ্ছে; জামিলের হাত কাগজ থেকে সরে যায়।
- **Transition:** manager stands; chair scrape।

### S039 — চাকরি ও মনিরের ভয়
- **Narration Anchor:** “মনিরের কী হইছিল মনে আছে? চাকরি যায় নাই শুধু… চোরের বদনাম…”
- **Visual:** শাহেদ দাঁড়িয়ে Jamal-এর দিকে ঝুঁকে; পেছনে wall calendar ও warehouse map। খুব কাছের aggressive blocking, কিন্তু শারীরিক আঘাত নয়।
- **Camera:** slightly low angle on Shahid, eye-level on Jamal; no exaggerated villain low-angle।
- **Acting:** শাহেদের গলা নিচু কিন্তু ধারালো; Jamal গিলে ফেলে, চোখ স্থির রাখে।
- **Transition:** Jamal বেরিয়ে corridor-এ আসে।

### S040 — রাত একটা চল্লিশ
- **Narration Anchor:** “ঘড়িতে তখন রাত একটা চল্লিশ। আমার ভয় লাগতেছিল।”
- **Visual:** warehouse wall clock at 1:40; Jamal alone under one fluorescent pool. Empty aisles extend deep. Door 8 distant।
- **Camera:** static wide with negative space, then clock insert।
- **Acting:** জামিল chair-এ বসে, বারবার rear gate-এর দিকে তাকায়।
- **Transition:** sound of three knocks pre-laps next shot।

## SEQUENCE 07 — আট নম্বর ঘরের ভিতরের মানুষ

### S041 — দরজায় তিন আঘাত
- **Narration Anchor:** “ঠিক তখন আট নম্বর ঘরের ভেতর থেকে একটা শব্দ আসলো। ঠক। ঠক। ঠক।”
- **Visual:** door lock close-up; তিনবার short vibration। Dust flakes পড়ে। Door-এর গায়ে কোনো অদ্ভুত মুখ/হাত দেখা যাবে না।
- **Camera:** fixed close-up; each knock-এ slight micro-shake only।
- **Sound:** তিনটি বাস্তব knock; reverberation warehouse-সঙ্গত।
- **Transition:** Jamal enters frame।

### S042 — রতনের কণ্ঠ
- **Narration Anchor:** “জামিল ভাই! আমি রতন। দরজা খুলবেন না। আগে আমার কথা শুনেন।”
- **Visual:** Jamal door-এর সামনে এসে থামে। Ear-to-door pose, কিন্তু দরজায় কান অতিরিক্ত চাপাবে না।
- **Camera:** medium profile; then close-up on Jamal listening।
- **Acting:** প্রথমে অবিশ্বাস; নাম শুনে চোখ বড় হয়; এরপর শোনার জন্য স্থির।
- **Lip-sync:** narrator VO এক কণ্ঠ হলে Raton-এর মুখ দেখা যাবে না; voice-over চলবে দরজার ওপাশের spatial cue দিয়ে।
- **Transition:** Jamal whispers a question।

### S043 — “আমি রতন” নিশ্চিত হওয়া
- **Narration Anchor:** “ভাই, আজ বিকেলে শাহেদ সাহেব আমাকে ধরছে… আমারে এই ঘরে আটকে রাখছে।”
- **Visual:** door-এর পেছন থেকে Raton-এর হাতের ছায়া নিচে নড়ে; দরজার seam-এ ছোট কাগজ গুঁজে আসে, তবে evidence paper এখনো reveal নয়।
- **Camera:** floor-level insert through door gap; Jamal kneels slightly।
- **Acting:** Jamal shock ও empathy-র মধ্যে; Raton-এর হাত কাঁপে।
- **Transition:** বাইরে truck engine starts।

### S044 — ট্রাক আবার ফিরে আসে
- **Narration Anchor:** “ঠিক তখন পেছনের গেটের দিকে গাড়ির শব্দ হইলো।”
- **Visual:** rear gate-এর বাইরে truck headlamp spill দেয়ালে উঠে আসে। Jamal-এর মুখে আলো সরে যায়।
- **Camera:** Jamal POV to gate, then light sweep across frame।
- **Environment:** tarp flap, shadow moves due to truck light।
- **Transition:** truck stops; Shahid emerges।

### S045 — manager জানে রতন ভিতরে
- **Narration Anchor:** “আমি বললাম, স্যার, ভিতরে রতন আছে। তিনি একটুও অবাক হলেন না।”
- **Visual:** Jamal door-এ, Shahid truck-এর সামনে; Jamal কথা বলার পর Shahid-এর expression বদলায় না।
- **Camera:** clean shot/reverse-shot; Shahid-এর reaction একটু বেশি hold।
- **Acting:** manager's lack of surprise is the reveal; eyebrow movement minimal, jaw set।
- **Transition:** Shahid asks for key।

### S046 — চাবি চাই
- **Narration Anchor:** “জানি। তাই তো তোমারে চাবি দিতে বলতেছি।”
- **Visual:** Shahid হাত বাড়ায়; key ring Jamal-এর মুঠোয়। পেছনে door 8।
- **Camera:** key ring extreme close-up; foreground key, background manager blurred।
- **Acting:** Jamal-এর আঙুল চাবি চেপে ধরে; শাহেদ শান্ত গলায় কথা বলে।
- **Transition:** key ring থেকে locked door-এ match cut।

### S047 — চাকরি আর টাকা দিয়ে প্রলোভন
- **Narration Anchor:** “তোমার চাকরি থাকবে। মাসের বেতনও বাড়াইয়া দিব।”
- **Visual:** শাহেদ হাতের gesture দিয়ে টাকা/সুবিধার কথা বলে; সরাসরি টাকা দেখানো প্রয়োজন নেই। Truck crew loading অপেক্ষায়।
- **Camera:** medium side two-shot; Jamal-এর পেছনে locked room।
- **Acting:** Shahid smile ফিরিয়ে আনার চেষ্টা করে; Jamal-এর দৃষ্টি তার মুখ থেকে দরজায় যায়।
- **Transition:** Jamal-এর মুখ দৃঢ় হয়।

### S048 — নৈতিক সিদ্ধান্ত
- **Narration Anchor:** “স্যার, ওরে আগে বের করেন।”
- **Visual:** Jamal প্রথমবার ম্যানেজারের চোখে চোখ রাখে। key ring এখনও হাতে, কিন্তু সে দেয় না।
- **Camera:** straight eye-level close-up; stable frame, কোনো dramatic zoom নয়।
- **Acting:** ভয় পুরো যায় না, কিন্তু কণ্ঠ/দেহভঙ্গি দৃঢ়।
- **Transition:** Shahid steps forward; Jamal moves toward office।

### S049 — মনিরের মতো বানিয়ে দেওয়ার হুমকি
- **Narration Anchor:** “মনিরের কথা ভুইলা গেছো?”
- **Visual:** Shahid Jamal-এর পথ আটকে দাঁড়ায়। পেছনে truck workers, যারা কী হচ্ছে বুঝেও চোখ সরিয়ে রাখে।
- **Camera:** medium-wide showing blocked exit; তারপর শাহেদের close-up।
- **Acting:** Shahid-এর চোখ সরু; Jamal পিছোয় কিন্তু পালায় না।
- **Transition:** Jamal breaks frame and runs।

## SEQUENCE 08 — অ্যালার্ম, পুলিশ, ঘরের ভিতরের সত্য

### S050 — অফিসের দিকে দৌড়
- **Narration Anchor:** “আমি পকেট থেকে ফোন বের করলাম… মালিকের নম্বরে ফোন করলাম।”
- **Visual:** Jamal office-এ ঢুকে phone unlock করে মালিকের contact খোঁজে। ফোনের screen-এ readable UI minimal।
- **Camera:** tracking run → hand close-up; motion blur সীমিত।
- **Acting:** দ্রুত শ্বাস, আঙুল একবার ভুল tap করে আবার ঠিক contact নেয়।
- **Transition:** call connects sound।

### S051 — মালিককে খবর দেওয়া
- **Narration Anchor:** “গুদামে চুরি হচ্ছে। রতনকে আট নম্বর ঘরে আটকে রাখা হয়েছে…”
- **Visual:** phone call-এ Jamal এক হাতে desk ধরে; বাইরে manager shadow office door-এ দেখা যায়।
- **Camera:** medium close-up, slow push-in; door background-এ threat।
- **Acting:** Jamal দ্রুত কিন্তু স্পষ্ট করে তথ্য দেয়; voice panicked নয়, urgent।
- **Transition:** door удар/manager approach sound।

### S052 — ম্যানেজারের ধাক্কা ও অ্যালার্ম
- **Narration Anchor:** “শাহেদ সাহেব চিৎকার করলেন… গুদামের জরুরি অ্যালার্মের বোতাম চাপ দিলাম।”
- **Visual:** manager office door-এ; Jamal পাশ কাটিয়ে দেয়ালে alarm button চাপ দেয়। Button চাপার সঙ্গে red indicator জ্বলে, alarm beacon rotates/flashes।
- **Camera:** wide action geography → extreme close-up button → wide alarm light across warehouse।
- **Acting:** Jamal purposeful; Shahid এক মুহূর্তের জন্য থমকে যায়।
- **Sound:** loud warehouse alarm, কিন্তু narration intelligible থাকবে; mix-এ ducking প্রয়োজন।
- **Transition:** alarm light flashes into truck yard wide।

### S053 — লোকজন বেরিয়ে আসে
- **Narration Anchor:** “পাশের গুদামের পাহারাদাররা বের হইয়া আসলো। রাস্তার দোকানের লোকজনও ছুটে আসলো।”
- **Visual:** different doors open; ৩–৪টি আলাদা silhouette, কেউ torch হাতে, কেউ sandal পায়ে তাড়াহুড়ায়। Truck driver loading থামায়।
- **Camera:** broad exterior/warehouse wide with layered movement; no cloned crowd।
- **Acting:** মানুষ পরিস্থিতি বুঝতে চেষ্টা করছে; Shahid বিরক্ত হয়ে লোক সরাতে চায়।
- **Transition:** police vehicle light sweeps into frame।

### S054 — মালিক ও পুলিশ আসে
- **Narration Anchor:** “কয়েক মিনিটের মধ্যে গুদামের মালিক আর পুলিশ আসলেন।”
- **Visual:** police vehicle rear gate-এ থামে; owner নামেন; officer Shahid-কে থামতে ইশারা করেন।
- **Camera:** low but neutral vehicle arrival; medium group composition।
- **Acting:** owner দ্রুত পরিস্থিতি দেখে; police professional, exaggerated hero pose নয়।
- **Transition:** Shahid explanation starts; camera to his face।

### S055 — মিথ্যা ব্যাখ্যা ভেঙে পড়ে
- **Narration Anchor:** “রতন চুরি করতে গিয়া ধরা পড়ছে। আমি মাল উদ্ধার করতেছিলাম।”
- **Visual:** Shahid হাত দিয়ে room-এর দিকে নির্দেশ করে নিজের বক্তব্য সাজায়। Jamal কিছু বলে না। Officer প্রশ্ন করে, door খুলতে বলে।
- **Camera:** shot-reverse-shot; manager-এর বক্তব্যের নিচে door ও truck background-এ।
- **Acting:** Shahid rehearsed confidence; owner skeptical; Jamal exhausted।
- **Transition:** key turns in lock।

### S056 — আট নম্বর ঘর খোলে
- **Narration Anchor:** “কিন্তু আট নম্বর ঘরের পেছনের শাটার খোলার পর তার কথার আর কোনো দাম থাকলো না।”
- **Visual:** front padlock খুলে door ধীরে খোলে। প্রথমে অন্ধকার, flashlight beam sack rows-এ পড়ে। পরে rear wall shutter দেখা যায়।
- **Camera:** door POV reveal; slow push into room; cut to rear shutter wide।
- **Acting:** Jamal threshold-এ থামে; owner ও police ভিতরে ঢোকে।
- **Environment:** sack stacks believable weight and spacing; rear shutter clearly connects to truck loading path।
- **Transition:** sack label insert।

### S057 — ভালো চালের বস্তা ও নতুন লেবেল
- **Narration Anchor:** “ভেতরে ভালো চালের বস্তা রাখা। কিছু বস্তায় নতুন লেবেল লাগানো, কিন্তু নিচে পুরান নম্বর।”
- **Visual:** close-up of peeled label corner showing old lot mark underneath. Officer gloves/hand lifts label edge. Grain leak ছোট জায়গায় পড়ে।
- **Camera:** macro insert; rack-focus from new label to old number; then medium shot of entire room।
- **Acting:** Shahid-এর মুখ ফ্যাকাশে; Jamal এখন বুঝতে পারে তার সন্দেহ সত্যি।
- **Transition:** paper evidence brought into frame।

### S058 — মনিরের জাল স্বাক্ষর
- **Narration Anchor:** “একটা কাগজে মনির চাচার স্বাক্ষর নকল করে লেখা হয়েছে…”
- **Visual:** evidence paper with Monir's name/signature; signature close-up; cut to Monir’s hand holding folded paper in earlier memory, visual echo।
- **Camera:** overhead evidence table insert → close-up owner/officer comparing signatures।
- **Acting:** Jamal-এর চোখে উপলব্ধি; শাহেদ দৃষ্টি সরায়।
- **Production note:** handwriting stylized but coherent; exact Bengali text চাইলে post-production graphic হিসেবে বসাতে হবে।
- **Transition:** Raton-এর shirt pocket/hidden folded paper।

### S059 — আসল হিসাব উদ্ধার
- **Narration Anchor:** “রতনকে বাইরে আনার পর তার জামার ভেতর থেকে একটা ভাঁজ করা কাগজ পাওয়া গেল।”
- **Visual:** রতনকে দরজার বাইরে বসানো; সে নিজে কাঁপা হাতে shirt lining থেকে folded paper বের করে পুলিশের হাতে দেয়।
- **Camera:** medium two-shot; hand insert; police takes evidence।
- **Acting:** Raton weak, embarrassed, relieved; Jamal পাশে দাঁড়ায়।
- **Transition:** evidence page spread on desk।

### S060 — ছয় মাসের হিসাব
- **Narration Anchor:** “কোন দিন কত বস্তা বের হইছে, কোন ট্রাক আসছে, কোন চালের নম্বর বদলানো হইছে, সব লেখা।”
- **Visual:** unfolded sheets; dates, sack quantities, truck plate sketch/number block, lot marks. Camera travels down the columns. Short cutaways of matched truck and sacks. 
- **Camera:** overhead top-down; controlled macro pan; no unreadable tiny AI text।
- **Acting:** police photograph evidence; owner ledger সঙ্গে মিলায়।
- **Transition:** শাহেদের হাত থেকে clipboard নামিয়ে নেওয়া; তারপর Raton-এর release।

### S061 — জামিলের আশ্বাস
- **Narration Anchor:** “রতন কোনো কথা বলছিল না… আমি ওর কাঁধে হাত রাখলাম।”
- **Visual:** Raton outside room, seated against wall. Jamal পাশে বসে কাঁধে হাত রাখে। Background-এ officers Shahid-কে escort করে।
- **Camera:** intimate medium close two-shot; background action soft focus।
- **Acting:** Raton-এর চোখে পানি জমলেও কাঁদতে হবে না; Jamal ক্লান্ত গলায় আশ্বাস দেয়।
- **Transition:** morning light dissolve।

## SEQUENCE 09 — মনিরের বাড়ি: অপরাধের আসল মূল্য

### S062 — দুই সপ্তাহ পরের যাত্রা
- **Narration Anchor:** “দুই সপ্তাহ পরে মনির চাচার বাড়িতে গেলাম।”
- **Visual:** জামিল বাস/ভ্যান থেকে গ্রামের রাস্তার পাশে নামে; হাতে ছোট ফাইল/কাগজ। গ্রামের পথ, পুকুর, ধানের জমির edge, টিনের বাড়ি।
- **Camera:** wide rural establishing → follow shot behind Jamal।
- **Environment:** late afternoon sunlight; গাছের পাতা ও কাপড়ের হালকা নড়াচড়া।
- **Transition:** door of Monir’s house।

### S063 — মনিরের ঘর
- **Narration Anchor:** “ছোট্ট একটা টিনের ঘর। উঠানে পুরান চেয়ার। দরজার পাশে একটা ভাঙা সাইকেল।”
- **Visual:** yard composition: old chair, broken bicycle wheel, corrugated tin wall, water jar. Monir door খুলে দাঁড়ান।
- **Camera:** medium-wide, static; জামিলের arrival frame edge দিয়ে।
- **Acting:** মনির ক্লান্ত, অতিথি দেখে কৌতূহলী; জামিল সম্মান করে সালাম দেয়।
- **Transition:** জামিল পরিচয় দেয়।

### S064 — “আট নম্বর ঘরের হিসাব পাওয়া গেছে”
- **Narration Anchor:** “চাচা, আট নম্বর ঘরের হিসাব পাওয়া গেছে।”
- **Visual:** Jamal কাগজ/ফাইল এগিয়ে দেয় না সঙ্গে সঙ্গে; আগে কথাটা বলে। Monir স্থির হয়ে যায়।
- **Camera:** two-shot, তারপর Monir-এর reaction close-up।
- **Acting:** Monir-এর চোখে অবিশ্বাস, তারপর আশার ক্ষীণ ঝলক।
- **Transition:** Monir asks whether his name is cleared।

### S065 — সন্তানের প্রশ্নের কষ্ট
- **Narration Anchor:** “আমার নামে কি আর চোর লেখা থাকবো? … আমার নিজের ছেলে একদিন আমারে জিজ্ঞাসা করছিল, আব্বা, তুমি কি সত্যিই চুরি করছিলা?”
- **Visual:** Monir chair-এ বসেন; হাতের আঙুল জোড়া; কথার মাঝখানে একবার মাথা নিচু করেন। Very brief memory insert: ছোট ছেলে দরজায় দাঁড়িয়ে প্রশ্ন করছে, Monir উত্তর দিতে পারছে না—এটি বাস্তব স্মৃতি, অতিরিক্ত melodrama নয়।
- **Camera:** close-up hands → face → memory insert → return to same composition।
- **Acting:** কণ্ঠ narrator-এর; Monir-এর মুখে চাপা কষ্ট, চোখ ভিজে উঠতে পারে কিন্তু কান্না ঢেলে নয়।
- **Transition:** long quiet hold, then Jamal's lowered eyes।

### S066 — ক্ষমা নয়, সাক্ষ্য
- **Narration Anchor:** “আমি তার সামনে বসে রইলাম… শুধু একটা কথা বলতে পারছিলাম। চাচা, আপনার নামটা অন্তত মিথ্যা থেকে বাঁচছে।”
- **Visual:** Jamal কথা বলতে গিয়ে থামে; শেষ বাক্যে চোখ তোলে। Monir আস্তে মাথা নাড়ে।
- **Camera:** medium two-shot; no camera move; quiet composition।
- **Acting:** Jamal guilt/compassion; Monir-এর মুখে স্বস্তি ও অপূর্ণতা একসঙ্গে।
- **Transition:** Monir-এর নীরব মুখ থেকে one-year-later warehouse exterior match cut।

## SEQUENCE 10 — সময় পেরিয়ে যাওয়া, শেষ উপলব্ধি

### S067 — রতনের নতুন জীবন
- **Narration Anchor:** “কয়েক মাস পরে জানতে পারলাম, রতন নিজের গ্রামে ছোট একটা দোকান দিয়েছে।”
- **Visual:** গ্রামের ছোট মুদি দোকান; রতন তাক সাজাচ্ছে, খাতায় হিসাব লিখছে। সে আগের চেয়ে স্থির, কিন্তু খুব সুখী বা ধনী নয়।
- **Camera:** medium-wide exterior, then hand writing ledger।
- **Acting:** Raton customer-কে পণ্য দেয়, ছোট্ট হাসি।
- **Transition:** ledger page close → warehouse ledger/page close match cut।

### S068 — মনিরের চাকরি আর ফেরে না
- **Narration Anchor:** “তবে মনির চাচা আর কোনো চাকরিতে ফিরেন নাই।”
- **Visual:** Monir বাড়ির উঠানে বসে; ভাঙা সাইকেল মেরামত করার চেষ্টা বা নিঃশব্দে চেয়ার পরিষ্কার করছেন। তার পাশে খালি কাজের ব্যাগ।
- **Camera:** medium static, side light; কোনো অসহায় ভিক্ষুকের cliché নয়।
- **Acting:** স্বাভাবিক দৈনন্দিন জীবন; চোখে পরিণত ক্লান্তি।
- **Transition:** Jamal হাঁটতে হাঁটতে warehouse-এর পাশ দিয়ে যায়।

### S069 — আট নম্বর দরজা খোলা
- **Narration Anchor:** “আট নম্বর ঘরের দরজাটা খোলা। ভেতরে নতুন চালের বস্তা সাজানো।”
- **Visual:** present-day warehouse. Door 8 open, sacks arranged; rear shutter properly secured and visible. New wall light. The old padlock নেই।
- **Camera:** slow push from corridor into room; repeat S001 composition but now door open।
- **Acting:** Jamal frame edge-এ দাঁড়িয়ে তাকায়, ভিতরে ঢোকে না।
- **Transition:** light on wall becomes reflection in Jamal’s eye।

### S070 — তালা ও চাবির metaphor
- **Narration Anchor:** “আমরা অনেক সময় তালা দেখে নিশ্চিন্ত হই… কিন্তু তালা চোর আটকায় না, যদি চাবিটা চোরের হাতেই থাকে।”
- **Visual:** close-up new lock hanging open on a hook; beside it keys lie on a desk under transparent control log. Then cut to manager’s old hand holding key in memory, but do not glamorize him. 
- **Camera:** macro insert; gentle slow pull-out।
- **Acting:** কোনো dialogue mouth action নেই; Jamal’s gaze carries reflection।
- **Transition:** cut to Monir’s empty chair/old key memory।

### S071 — গরিব মানুষের বদনাম
- **Narration Anchor:** “গরিব মানুষের সবচেয়ে বড় বিপদ শুধু টাকা হারানো না। অনেক সময় তার সততা হারানোর অপবাদও বইতে হয়।”
- **Visual:** Monir’s face in soft daylight; memory insert of village people whispering near tea stall, but no villainous crowd exaggeration. Monir hears, lowers gaze, continues walking।
- **Camera:** close portrait with background villagers out of focus; slow lateral movement।
- **Acting:** dignified restraint; shame is imposed by others, not shown as guilt।
- **Transition:** Jamal turns away from warehouse; final road shot।

### S072 — শেষ প্রশ্নের আগে স্থিরতা
- **Narration Anchor:** “আপনার জীবনে কি কখনো এমন কাউরে দেখছেন, যে নিজের অপরাধ লুকাইতে নির্দোষ মানুষকে চোর বানাইছে?”
- **Visual:** Jamal stops by roadside and looks back at warehouse. In the distance, gate remains open; worker checks an inventory sheet. No dramatic villain reveal।
- **Camera:** medium rear three-quarter shot; slow pull-back opens negative space।
- **Acting:** Jamal thoughtful, not angry; one slow blink।
- **Transition:** second question follows without a new location cut unless audio pause supports it।

### S073 — Final image: চাবি কার হাতে?
- **Narration Anchor:** “আর ক্ষমতা যার হাতে, সত্যটাও কি শেষ পর্যন্ত তার হাতেই থাকে?”
- **Visual:** final symbolic but grounded image: warehouse key ring on a table; beside it a checked inventory ledger with multiple signatures. Camera holds, then the frame cuts to black on the final word/pause।
- **Camera:** top-down close-up, slow subtle push; no extra flourish।
- **Sound:** ambience resolves; music can taper after final narration, not before।
- **End card:** only after narration ends; do not put CTA text over the final emotional beat. If channel outro exists, place after a short natural silence।

---

## 7. Narration coverage checklist

নিচের প্রতিটি অংশ storyboard-এ থাকা নিশ্চিত করবে। Audio edit-এর সময় checkbox পূরণ করবে।

- [ ] Cold open: বন্ধ ঘর, আঠারো বস্তা, জামিলের নাম ধরে ডাক, চোর পাশেই।
- [ ] জামিলের পারিবারিক প্রয়োজন ও চাকরির শুরু।
- [ ] গুদামের ১–১২ নম্বর ঘর ও আট নম্বরের নিষেধ।
- [ ] রাত ২:১৭-তে ট্রাকের আগমন।
- [ ] manager-এর অস্বীকার এবং রতনের সতর্কতা।
- [ ] মনিরের আগমন, বকেয়া বেতন, অপবাদ ও rear shutter-এর তথ্য।
- [ ] গোপন শাটার, চালের দানা, রতনের ভয়।
- [ ] ledger-এর repeated ১৮ বস্তার হিসাব।
- [ ] Jamal-এর ভিডিও ধারণ ও manager-এর হুমকি।
- [ ] রতনের অনুপস্থিতি, সতর্কবার্তার কাগজ, মিথ্যা অভিযোগের ফর্ম।
- [ ] রাত ১:৪০, দরজার তিন knock, রতনের আটকে থাকা।
- [ ] Shahid-এর উপস্থিতি, key চাওয়া, চাকরির প্রলোভন ও মনিরের হুমকি।
- [ ] মালিককে ফোন, alarm, লোকজনের আসা।
- [ ] police/owner arrival, আট নম্বর ঘর খোলা, rear shutter ও চালের বস্তা।
- [ ] Monir-এর জাল স্বাক্ষর এবং Raton-এর আসল হিসাব।
- [ ] Raton উদ্ধার, Jamal-এর আশ্বাস।
- [ ] Monir-এর বাড়ি, ছেলের প্রশ্ন, নামের অপবাদ।
- [ ] Raton-এর দোকান, Monir-এর চাকরি না ফেরা।
- [ ] আট নম্বর ঘর খোলা, তালা-চাবির metaphor, শেষ প্রশ্ন।

---

## 8. Audio-to-visual sync sheet template

চূড়ান্ত TTS audio render হওয়ার পর এই টেবিল পূরণ করবে। এখন কোনো timecode বসাবে না।

| Shot ID | Audio Marker | Narration Anchor | Audio In | Audio Out | Visual In | Visual Out | Notes |
|---|---|---|---|---|---|---|---|
| S001 | A001 | ছয় মাস ধরে বন্ধ একটা ঘর… | পরে পূরণ | পরে পূরণ | পরে পূরণ | পরে পূরণ | hook close-up |
| S002 | A002 | আমি নিজে ঘরটার সামনে… | পরে পূরণ | পরে পূরণ | পরে পূরণ | পরে পূরণ | lock + dust trail |
| S003 | A003 | আর যেই রাতে… | পরে পূরণ | পরে পূরণ | পরে পূরণ | পরে পূরণ | voice reveal |
| S004 | A004 | চোরটা আমার পাশেই… | পরে পূরণ | পরে পূরণ | পরে পূরণ | পরে পূরণ | silhouette hint |
| S005–S073 | সংশ্লিষ্ট A-marker | প্রতিটি shot-এর anchor অনুযায়ী | পরে পূরণ | পরে পূরণ | পরে পূরণ | পরে পূরণ | waveform/transcript দিয়ে align |

### Recommended sync logic

- Narration phrase-এর প্রথম spoken sound = shot-এর visual start বা ১–৩ frame আগে visual anticipation।
- Narration phrase-এর শেষ শব্দ = একই shot-এর শেষ হওয়ার বাধ্যতামূলক মুহূর্ত নয়; পরের বাক্য একই visual action চালিয়ে গেলে shot carry করতে পারবে।
- নতুন clue প্রকাশ পেলে clue reveal narration শব্দের সঙ্গে sync হবে; reveal আগে দেখিয়ে suspense নষ্ট করবে না।
- সংলাপের ক্ষেত্রে narrator যে চরিত্রের কথা বলছে, সেই চরিত্রকে দেখানো যায়; কিন্তু আলাদা character voice না থাকলে মুখের syllable-sync করবে না।
- Silence থাকলে সেটি purposeful reaction, environmental movement বা cut transition-এর জন্য ব্যবহার করবে। ফাঁকা সময় পূরণ করতে random walking/zoom নয়।
- Music narration-এর নিচে থাকবে; গুরুত্বপূর্ণ clue, নাম, সংখ্যা, বা evidence line-এর সময় music কমবে।

---

## 9. Animation & continuity rules (must obey)

### Character performance
- একই shot-এ চরিত্রের body proportion বদলানো যাবে না। হাতের সংখ্যা, আঙুলের অবস্থান, shoulder joint, elbow bend, wrist connection ও foot contact সঠিক হবে।
- flashlight ধরলে grip believable হবে; beam-এর direction flashlight lens-এর সঙ্গে align করবে।
- key ring ধরার সময় আঙুল চাবির মধ্য দিয়ে যাবে না; phone হাত বদলালে movement দেখাতে হবে।
- হাঁটার সময় foot sliding নয়; grounded contact ও weight shift চাই।
- startled reaction-এ চোখ বড় হবে, কিন্তু মুখ ভেঙে cartoon scream নয়।

### Environment & perspective
- warehouse-এর aisle, front gate, rear gate, office, room 8 এবং hidden shutter-এর geography shot-to-shot consistent থাকবে।
- door-এর hinge side, lock side, shutter position এবং truck approach direction continuity sheet-এ lock করবে।
- sack stack perspective ঠিক থাকবে; দূরের sack ছোট, কাছের sack বড়। Floor vanishing lines একে অপরের সঙ্গে মিলবে।
- truck rear loading height ও shutter opening height believable হবে। বস্তা হাতে তোলার সময় মানুষের শরীরের সঙ্গে ওজনের প্রতিক্রিয়া দেখাবে।
- রাতের আলোতে shadow direction consistent; truck headlight এলে shadow direction বদলাবে।

### Texture & materials
- jute sacks: coarse woven fibers, seam stitching, dusty creases.
- padlock: oxidized metal, scratches, dark oil marks.
- concrete: worn patches, dust, tire marks, spilled rice grains.
- corrugated roof: repeated metal ridges, rust streaks, rain-water marks.
- office furniture: scratched metal desk, chipped paint, paper wear.
- clothing: cotton weave, sweat creases, collar wear; Monir-এর পুরোনো shirt visibly faded.
- skin: subtle shading and natural facial planes; plastic skin নয়।

### What NOT to do
- ভূতের ছায়া, অদৃশ্য হাত, floating object, glowing eyes, paranormal fog যোগ করা যাবে না।
- একই action-এর জন্য একাধিক unrelated zoom ব্যবহার করবে না।
- প্রতিটি narration বাক্যে নতুন shot বাধ্যতামূলক নয়; একই visual যদি অর্থ বহন করে, shot hold করো।
- প্রতিটি shot-এ চরিত্রকে দাঁড় করিয়ে কথা বলানো যাবে না; hand inserts, environment inserts, reaction shots ও motivated camera movement ব্যবহার করো।
- কোনো গুরুত্বপূর্ণ clue narration-এর আগে reveal করবে না।
- অসংলগ্ন stock-style warehouse, random foreign signage, ভুল পোশাক বা অযৌক্তিক prop যোগ করবে না।
- কোনো চরিত্রের মুখ/পোশাক/বয়স sequence বদলালে পরিবর্তন করবে না।

---

## 10. Final production QA checklist

### Story comprehension
- [ ] প্রথম ১০ সেকেন্ডে তালাবদ্ধ ঘর ও আঠারো বস্তার contradiction পরিষ্কার হয়েছে।
- [ ] দর্শক বুঝেছে আট নম্বর ঘরের সামনে তালা থাকলেও পেছনে hidden shutter আছে।
- [ ] মনিরের পুরোনো অপবাদ, রতনের বন্দি হওয়া, manager-এর চুরি—তিনটি একই অপরাধের সঙ্গে যুক্ত।
- [ ] Shahid-এর উদ্দেশ্য ও পদ্ধতি visual-এ বোঝা যায়; শুধু narration-এর ওপর নির্ভরশীল নয়।
- [ ] শেষের emotional beat-এ মনিরের চাকরি না ফেরার ক্ষত বোঝা যায়।

### Audio sync
- [ ] প্রতিটি narration anchor final audio-তে পাওয়া গেছে।
- [ ] কোনো shot narration-এর ভুল শব্দে শুরু হয়নি।
- [ ] dialogue scene-এ single narrator-এর সঙ্গে অযথা lip-sync নেই।
- [ ] গুরুত্বপূর্ণ শব্দ—“আঠারো বস্তা”, “দুইটা সতেরো”, “মনির”, “রতন”, “চোর”—visual cue-এর সঙ্গে sync।
- [ ] কোনো narration word বাদ/পুনরাবৃত্তি হয়নি।

### Visual quality
- [ ] warehouse layout consistent।
- [ ] room 8-এর front lock ও rear shutter একই room-এর অংশ বলে বোঝা যায়।
- [ ] character model ও costume consistent।
- [ ] body anatomy, perspective, hands, feet, props interaction logical।
- [ ] camera movement motivated; unnecessary zoom বা shake নেই।
- [ ] texture-rich environment আছে; flat empty backgrounds নেই।
- [ ] night scenes dark হলেও story information readable।
- [ ] no ghost / no supernatural imagery।

### Emotional & editorial quality
- [ ] Jamal-এর ভয় থেকে সিদ্ধান্তে যাওয়ার arc দৃশ্যমান।
- [ ] Raton শুধু plot device নয়; তার exhaustion ও ভয় দৃশ্যমান।
- [ ] Monir-এর অপমানকে অতিনাটকীয় না করে মর্যাদার সঙ্গে দেখানো হয়েছে।
- [ ] police arrival-কে action spectacle না বানিয়ে evidence reveal-এ focus রাখা হয়েছে।
- [ ] final image শেষ narration-এর পর যথেষ্ট emotional hold পায়।

---

## 11. Remotion implementation note

প্রতিটি `S###`-কে independent scene component বা shot component হিসেবে তৈরি করবে। Scene props-এ অন্তত এগুলো থাকবে:

- `shotId`
- `audioMarkerStart`
- `audioMarkerEnd`
- `visualDescription`
- `cameraMove`
- `characterState`
- `environmentState`
- `continuityRefs`

প্রথম assembly-তে narration audio timeline-এ lock থাকবে; visuals তার চারপাশে trim/extend হবে। Final render-এর আগে সব shot boundary audio waveform ও phrase transcript দিয়ে যাচাই করবে। Audio duration বদলালে shot timing পুনরায় map করতে হবে; storyboard-এর shot order বদলানো যাবে না, যদি না নতুন script edit অনুমোদিত হয়।

**Golden rule:** আগে narration-এর সত্যিকারের cadence শুনবে, তারপর ছবির timing বসাবে। ছবিকে জোর করে voice-এর ওপর চাপাবে না; voice-ই গল্পের clock।
