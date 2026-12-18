# Muscle Lab

A 3D muscle lab that runs in the browser. You watch about 60 muscles on each side work in slow motion, in 31 activities, with 67 muscles.

### ▶ [Open Muscle Lab](https://stevenwsharp-ctrl.github.io/muscle-lab/)

**Live site:** [stevenwsharp-ctrl.github.io/muscle-lab](https://stevenwsharp-ctrl.github.io/muscle-lab/)

## Anatomy atlas (December 2026)

Open **◎ Anatomy atlas** from the Modes menu or the floating atlas button. It is a dedicated workspace that preserves the original lessons.

- 97 searchable entries: 67 existing movement-model muscles/groups and 30 additional illustrative paths covering individual forearm flexors/extensors, the four-part quadriceps, individual hamstrings, popliteus, deep hip rotators, segmental spinal muscles, and intrinsic foot groups.
- Filter by region, depth, side, visibility and modeled movement state. Rotate, zoom, isolate, or locate the selected muscle.
- Switch between anatomy colors, movement states, and action relationships. Select an action to see muscles sharing or opposing that action, potential stabilizers and proposed fascial chain associations.
- Use the activity picker, playback speed and scrubber to inspect the movement. Compare left and right modeled lengths relative to the neutral schematic pose and the current movement's assigned workers/steadiers.
- Select **Relation lines** or **Endpoints** to see schematic connections and attachment endpoints. Back to lab restores the original activity and view.

The 30 detail paths are intentionally atlas-only: they use approximate paths on the existing skeleton, not independent activation or force models. This is not an exhaustive atlas of the human body's hundreds of muscles, a validated anatomical mesh, EMG, or a medical assessment. References: [Forearm anatomy](https://www.ncbi.nlm.nih.gov/books/NBK536975/), [Femoral muscles](https://www.ncbi.nlm.nih.gov/books/NBK500008/), [Intrinsic back muscles](https://teachmeanatomy.info/BACK/MUSCLES/INTRINSIC/), [Obturator muscles](https://www.ncbi.nlm.nih.gov/books/NBK589636/), [Foot arches](https://www.ncbi.nlm.nih.gov/books/NBK587361/).

The atlas is implemented in `atlas.js` and `atlas.css` alongside `index.html`. The original lesson engine remains intact.

## What it does

- **Activities:**
  - Arm raises, pull-up, push-up, squat
  - Running on asphalt, trail or track, jump rope, boxing, and a slam dunk (approach, penultimate step, plant, takeoff, dunk, landing)
  - Skiing on groomers, moguls and powder, ski jumping, and a freeride cliff drop (approach, load, pop, compact air, extend, absorb, ride away)
  - Piloting a boat in rough seas
  - Daily life and work: desk life (sitting and typing) and nursing (bedside care)
- **Breath, neck, hand and foot:** 4 lessons (breath mechanics, neck deep vs superficial, hand grip and fine control, foot arches and the windlass) and 8 new muscles: diaphragm, intercostals, transversus abdominis, pelvic floor, suboccipitals, thumb pad, little-finger pad and hand intrinsics. The breathing muscles follow the breath in every activity; the hand muscles light up when you grip. Each coach card has a "Breath link".
- **Animal mode:** 7 movements the body already knows but chairs and overuse let fade: koala climb (hug a tree, diagonal hand-foot pairs), vine swing (hang and pump a swing), monkey hang (passive and active hang, scapular pulls, knee raise, side swing), bear crawl, crab walk, ape squat and lizard crawl. Each explains which muscles work and why the pattern matters.
- **Yoga mode:** 26 poses and a sun salutation, with Sanskrit names. Pick up to three focus areas (hips, hamstrings, shoulders, spine, core, legs, balance, neck, feet, calm, or the muscle you picked in the coach). The flow follows a class arc: arrive, warm up, sun salutation, standing poses, balance, backbend, seated poses, cool down and rest. One-sided poses play on the left side, then on the right side. Short flows are free; full flows are Pro. Share a flow with a link.
- **Bath yoga:** 11 gentle poses in a bathtub (floating arms, neck release, shoulder circles, seated cat and cow, tub twist, knee to chest, figure four, foot waves, water forward fold, float and rest). Water and buoyancy are drawn on screen, and the gravity layer counts only about 10% of the weight below the waterline.
- **Muscle action focus:** pick Isometric, Concentric, Eccentric or Stretch in the coach or yoga panel, or click a row in the color legend. Only muscles doing that action light up, the panel explains the difference, and the plan tempo changes: holds for isometric, a pause then lift for concentric, a slow 3-count lowering for eccentric, long relaxed holds for stretch.
- **Breath option:** a breath circle and lungs and a diaphragm that move on the body. Paces: calm 4–6, even 5–5, box 4–4–4–4 and relax 4–7–8. In yoga, the breath follows the poses: inhale to lift or open, exhale to fold, twist or lower.
- **Activities button:** the bright ▦ Activities button at the top left opens a grid of every activity, the muscle coach, yoga and bath yoga.
- **Fast on phones:** muscle fibers draw in batches, colors are cached, and the coach reuses its movement samples. Phones start at a lower pixel ratio. If frames get slow, the app steps quality down by itself (sharpness, glows, fiber detail).
- **Easy to read:** 📖 Read pace (on by default) slows the motion when an instruction needs more time to read (about 200 words a minute), and each caption stays on screen long enough to read. Tap the caption to pause.
- **Recenter and color key:** ⌖ Recenter (or double-tap the body) brings the whole body back to the center. 🎨 Key explains every color: working, lengthening, holding, stretching, resting, the picked muscle, start and attach dots, gravity line and bones.
- **Share anything:** the 🔗 Share button copies a link to what you see now, with your settings: speed, view angle, sweep, layer, anatomy, labels, body, gravity, zoom panel, breath and pace, running surface, and (when paused) the exact frame: an activity (`#act-desk`), its counter moves (`#counter-desk`), a muscle in the coach (`#muscle-soleus`), a plan, one exercise, a yoga flow or one yoga pose (`#pose-tree`).
- **Find the muscle:** when you pick a muscle, the body turns to show it (front, back or side) and zooms in. A spotlight, a pulsing pink fill and a label show where it is. Green dots show where it starts (origin) and blue dots where it attaches (insertion). The coach card names both bones.
- **Countdowns:** in the slam dunk, cliff drop and ski jumping, a ring counts down to the takeoff, the dunk and the landing impact, then flashes JUMP!, POP!, SLAM! or IMPACT!.
- **Proper vs avoid:** in lessons that show a wrong form (back seat, slumping, stooping), a large red "✕ AVOID" badge and a red screen edge show the wrong part. A green "✓ PROPER" badge shows the correct part.
- **Counter moves:** each activity has a "↺ Counter it" row. It plays moves that undo the load of that activity, for example a chest opener and a neck reset after desk life.
- **Both sides and all angles:** every one-sided exercise and activity plays on the left side, then on the right side (boxing, slam dunk, ski jumping landing, desk mouse hand and nursing included). A large LEFT SIDE / RIGHT SIDE badge shows the side, and the camera mirrors to face it. The ↔↕ Sweep view swings the camera left-right and up-down.
  - Two gravity lessons: stacked vs slumped posture, and centered vs back-seat ski stance
- **Muscle colors:**
  - Red: shortening under load
  - Orange: lengthening under load
  - Yellow: holding
  - Blue: being stretched
- **Zoom:** close-up anatomy of one region at a time, with the sarcomere, length-tension curve, pennation angle, ground reaction force and ski vibration.
- **Muscle coach:** pick a muscle to see its synergists, antagonists, stabilizers and fascial chain from the feet to the head. Then play a generated plan from martial arts, sports, yoga, ballet and qigong.
- **Gravity and ease:**
  - center of mass and line of gravity
  - base of support
  - gravity load on each joint, in N·m
  - an Ease score
  - **Ski poles: work with gravity** (new lesson): quiet hands in front, a light grip in the strap, a pendulum pole swing, a touch (not a stab), and the body falling over the pole as a hinge into the next turn. It shows the wrong ways too: death grip with the hands back (back seat), and a big reach that blocks the turn. Includes steeps, pivot and slash in trees and bumps, and double poling on flats and traverses. Set up for a Moment Deathwish 184 (Triple Camber, 138-112-129, 25 m radius, twin rocker) at Snowbird.
- **Sharing:** links open a plan or one exercise directly. For example, `#plan-deltLat-wake` or `#move-soleus-kick`.
- **Phone mode:** the page detects a phone and changes its layout automatically.

## Plans

> **Now:** every feature is free. `CONFIG.allFree` is `true` in `index.html`. To turn on the paid plans, set it to `false`.


| Plan | What it includes |
|---|---|
| **Free** | 9 activities, the Muscle coach with plans for every muscle, the Gravity and Ease layer, sharing, and Zoom anatomy |
| **Pro** | All 18 activities, the physiology views, saved plans, and printing plans or saving them as PDF |
| **Coach** | Everything in Pro, plus your name, title and booking link on every plan you share, and branded printed plans |

### How to set up payment

1. In Stripe, make a Payment Link for each plan.
2. In each Payment Link, set **After payment → Redirect** to:
   - Pro: `https://stevenwsharp-ctrl.github.io/muscle-lab/?unlock=pro-7Q4K9X`
   - Coach: `https://stevenwsharp-ctrl.github.io/muscle-lab/?unlock=coach-3M8T2V`
3. In `index.html`, find `const CONFIG=`. Paste the Payment Link URLs into `pay`, and set the prices, your booking link and your email.

The unlock runs in the browser and is saved on the buyer's device. It is simple to set up, but a person who reads the page code can find the codes. To make the unlock secure, move the check to a small server, such as a Cloudflare Worker that verifies Stripe payments.

## Files

| File | Description |
|---|---|
| `index.html` | The complete app in one file. Open it in Chrome, or use the live site. |
| `README.md` | This file. |
| `LICENSE` | Copyright and terms: all rights reserved. |
| `icon.svg`, `favicon-32.png`, `apple-touch-icon.png` | Tab icon and phone home-screen icon. |

## Notes

This is a teaching model, not medical advice. Joint loads are static gravity loads for a 70 kg body. Fascial chains follow Myers' Anatomy Trains, and the app shows the evidence level for each chain (Wilke et al. 2016).

### 🌱 → ⚡ Wake to strong (activation ladder)
Every muscle page has 4 stages, based on the size principle (small motor units switch on first, big units last):
1. **🌱 Wake (~15% effort):** 3 gentle 3 s pulses with full relax. Rebuilds the brain-to-muscle link.
2. **🌿 Control (~35%):** slow full-range reps, about 3 s each way.
3. **🔥 Strength (~70%):** more load, 6–10 reps, slow 3 s lowering.
4. **⚡ Max (100%, short):** 5 s full-effort holds or 3–5 heavy reps, long rests.

An effort meter shows the stage. Muscles glow more as effort goes up. Share a stage with `#stage-<muscle>-<1-4>`.
New low-load moves: wall angel, dead bug, side-lying leg lift, clamshell.

### 🎯 Muscle ID view
Choose a muscle (tap it, or pick it from the full list) and the body shows it clearly:
- The muscle glows pink. Unrelated muscles fade.
- Green and blue dots show where it starts and where it attaches.
- Tags with lines show its **helpers**, **opposers** and **steadiers**.
- The label shows what the muscle does **now** (shortening, lengthening, holding, stretching or resting).
- "How it works" buttons (Shorten, Lengthen under load, Hold, Stretch, Rest) play a short demo of each way it works, with an example.

### 🦶 Feet close-up
When foot position matters (squats, ski stance, jumps, running, foot work, or captions about the feet), a small front view of the feet opens. It shows:
- the foot tripod (heel, big toe, little toe)
- the arch
- whether the knee tracks over the 2nd toe
- where the weight falls

Use the 🦶 Feet button to set it to auto, on or off.

### ◎ Modes and Simple view
A mode picker opens at the start: Train a muscle, Activities, Yoga, Bath yoga, Mudras, Breath and channels, Musician relief, Tai chi and qigong, Animal mode, Classical physique.
- **Simple view** (default) hides the lab panels (zoom, gravity data, layers).
- **Full lab** shows everything.
- Reopen the picker any time with ◎ Modes.

### 🧘 Teaching method (all lessons)
Every lesson uses yoga teaching methods to make it easier to follow:
- **Position:** each lesson says the start position. When the body changes position, the cue says so (⬇ down to the floor, ⬆ up off the floor, ↻ change position on the floor). The ready time is 4 s longer for a change. "Next" also shows the next position.
- **Breath with movement, two cues:** EASE: breathe in to rise or open, out to lower or fold. POWER: breathe out on the effort (lift, push, pull), in to lower. Each move gives both cues ("Breathe in for ease, or out for power"), and the lesson asks you to try both and feel which one makes power and which one makes ease. Breathe out on a twist. Yoga flows keep their own breath cues.
- **Watch first, then follow:** the first move shows one rep before you join in.
- **One focus:** each move names one main muscle to feel.
- **Pause and notice:** between moves, notice the muscle that just worked.
- **Safety:** if anything hurts, make the move smaller.

### 🌱 Made for new users
- **New here? 3 steps** box in the mode picker, with **▶ Start easy** (5 min, standing) and **🔊 Turn on Voice**. Hide it with "Hide this".
- **One short cue at a time.** The big line is breath + action + tempo, in plain words ("Breathe out (ease) or in (power). Lower for 3 s."). Anatomy and jargon (eccentric, concentric) stay out of the big line.
- **📖 Simple / Full.** Simple (default): the short cue, and a check on the first rep. Full: the short cue plus the anatomy below it (why it works).
- **Tip line under the cue:** position, **Think:** (an outcome cue, for example "Push the floor away"), **Check:** (a common mistake and the fix), **Effort:** (talk test: "you can talk in short sentences").
- **🔊 Voice:** the coach reads each cue aloud, so you do not have to look at the screen in a plank.
- **↕ Smaller range:** every move is about 60% as big. Easier to learn and to control. Works at once, in every lesson.
- **Next** shows the next move and its position, also on the phone.
- Settings stay on the device (Simple/Full, Smaller range).

### 🏛 Classical physique
Train the muscles that classical artists carved. Choose a statue, then a stage.

| Statue | Artist | Carved muscles |
|---|---|---|
| 🗿 Doryphoros (the Canon) | Polykleitos, c. 440 BC | Rectus abdominis, obliques over the hip, glute medius, vastus medialis, calf |
| 🗽 David | Michelangelo, 1501–1504 | Side and front deltoids, chest, serratus anterior, lats, obliques, SCM, forearms |
| ⭕ Vitruvian Man | Leonardo da Vinci, c. 1490 | Balance and range: side deltoid, lower trapezius, serratus, glute medius, adductors |
| 🥏 Discobolus | Myron, c. 450 BC | Rotation: obliques, serratus, glutes, quads, hamstrings, chest |

- 4 stages: 🌱 Wake → 🌿 Control → 🔥 Strength → 🗿 Statue (full-tension pose holds, or speed for the Discobolus).
- 10 new moves: contrapposto stand, stomach vacuum, suitcase side bend, side raise, serratus reach, push-up, split squat, woodchop, Discobolus wind-up and throw, Vitruvian reach.
- The carved muscles of the statue have a marble edge on the body.
- **Main tools:** 🔔 one 25 lb kettlebell, 🏋 2 × 5 lb dumbbells, 🏋 2 × 10 lb dumbbells.
  - Each move shows its tool for each stage, and the figure holds that weight.
  - Load ladder: body weight → 5 lb → 10 lb → kettlebell. Go up one step when all reps are clean with a 3 s lowering.
  - 5 kit moves: goblet squat (kettlebell), halo (10 lb dumbbell, then kettlebell), overhead press, bent-over row, farmer hold and shrug (dumbbells).
  - Suitcase side bend, kettlebell swing and hip hinge use the kettlebell. Woodchop goes from one 10 lb dumbbell to the kettlebell.
- Canon proportions: Polykleitos about 7 heads tall. Leonardo: arm span = height, shoulders = ¼ of the height, head = ⅛, foot = ⅐.
- Share a program with `#cls-<dory|david|vitru|disco>-<1-4>`.

### 🙏 Mudras
16 hand seals (Gyan, Prana, Apana, Prithvi, Shuni, Varuna, Vayu, Shunya, Surya, Heart, Vishnu, Adi, Abhaya, Anjali, Hakini, Dhyana). Each one has:
- a hand close-up that forms the seal, with element colors on the fingers
- the hand muscles that hold the seal
- breath-paced holds

The meanings shown are traditional, not medical claims.

### 🔆 Front and rear channels
Shows the Daoist microcosmic orbit on the body:
- The rear channel (Governing Vessel) rises up the spine on the inhale.
- The front channel (Conception Vessel) descends down the front on the exhale.

A meter shows whether the front body or the back body is lengthening.

### 🎸 Musician relief (guitar)
- Right-handed playing, tense vs balanced: the strumming shoulder lifts, the fretting shoulder rolls in, the head turns, and the fretting hand squeezes too hard.
- A left–right balance meter.
- 10 relief moves, including the least-pressure ladder and thumb-to-finger taps.

### Easier viewing
- The camera keeps the whole body (head to feet) in view.
- A head-and-neck side close-up opens for neck work.
- The left panel shows **Now playing**: the current move, the muscles it works and steadies, and its steps.

### ⚖ Front and back power
Trains the back line and the front line for 4 jobs:
- **Back line** (calves, hamstrings, glutes, erectors): drives you forward and holds you upright.
- **Front line** (shin, quads, hip flexors, abs): pulls the leg through, braces the trunk and brakes.

The 4 jobs:
- 🪑 sit tall
- 🧍 stand up and sit down
- 🏃 move forward with power
- ↩ move backward and brake

Each job has 4 stages: 🌱 Wake → 🌿 Control → 🔥 Strength → ⚡ Power.
- 12 new moves: seated rock, bird dog, hip hinge, hip swing, calf raise, toe lift, hollow hold, plank, knee drive, sit to stand, reverse lunge, wall drive.
- Back-line muscles have a gold edge and front-line muscles a blue edge.
- A live meter shows which line does the work.
- Share a program with `#fb-<sit|stand|fwd|back>-<1-4>`.

### 🔬 Mechanism lens
This lens applies the methods of mechanistic interpretability (the study of how neural networks work inside) to the body model:
- **Features:** the movement motifs active now (hinge, squat or sit, stride, push, pull, rotate, brace, reach, balance, drive, breath, grip).
- **Attribution graph:** gravity load at each joint → the muscles that carry it → the movement. Line thickness shows how much each muscle carries.
- **Ablation:** tap a muscle to knock it out. Grey = knocked out, orange = the muscles that must take over.
- **4 scores:**
  - 🌍 **Ease:** working with gravity
  - 🌊 **Flow:** smoothness, from dimensionless jerk
  - 💪 **Strength:** force from the muscles that should work
  - ♻ **Economy:** no wasted tension (shoulders held up, over-gripping, head forward, upper-chest breathing, antagonists fighting at low load)
- Wasted tension shows on the body as a red dashed edge.

All values come from the app's simplified body model, not from sensors.

### 🏷 Labels that do not hide the muscles
- Callouts (helpers, opposers, steadiers, channels) sit in columns beside the body, with thin leader lines.
- **Auto** (default): full labels for 5 s after a change, then small colored dots and a legend. Hover a dot to read it.
- The 🏷 button switches between **auto**, **full** and **min**.

### ↔ Small movements you can see
- Small motions (wrist, ankle, toes, neck turns and tilts, shoulder-blade lifts, small trunk turns and side bends) are drawn 1.25–1.6× bigger. Use the ↔ button for true size.
- Steps that say "shake" really shake.
- **✋ Hand close-up:** opens when a move works the hands, wrists or fingers. It shows the active hand, a picture of the finger position (open, light hold, strong squeeze, spread) and the wrist angle.
- On phones, text starts at 125%.
- **🔍 Head close-up:** opens for neck work and whenever the head nods, turns or tilts by 12° or more.
  - It zooms in on the head from the side (nods), from above (turns) or from the front (tilts), and picks the view that matches the motion happening now.
  - A yellow arrow shows where the face points, against a dashed level or forward line, with a dotted trail of the nose path.
  - It shows the angle ("nod down 12°", "turned right 32°", "tilt to the left 10°") and an ear-over-shoulder check.
