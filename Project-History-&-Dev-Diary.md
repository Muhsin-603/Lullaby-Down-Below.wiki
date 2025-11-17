# 📜 Project History: The Metamorphosis

This project began as Buglife, a survival game about a bug. Through extensive development and bug-hunting (see previous README revisions for the epic saga), a robust 2D top-down engine was forged. The project has now pivoted to Lullaby Down Below, repurposing the existing engine to tell a darker, more atmospheric story.

---

## 🐞 The Bug-Hunting Saga

### Setup Nightmares
Battled invisible files, incorrect package declarations, misplaced .java files, and IDEs that refused to acknowledge the existence of entire folders (src, res). The `.classpath` file became both our most hated enemy and our most trusted weapon.

### The Sprite Scavenger Hunt
Fought countless NullPointerExceptions and crashes caused by incorrect file paths, case-sensitive filename typos, corrupted PNG metadata (readMetadata, decodeImage), and the vengeful .classpath file rendering entire asset folders invisible.

### The Collision Conundrum
Overcame the paradox of rotated visual sprites versus static rectangular hitboxes (solved with circular collision), only to face invisible hitboxes due to size mismatches and characters trapped in "pixel-perfect prisons" by off-by-one boundary checks.

### The AI Uprising
Our spiders developed existential crises (checking their own state for WEBBED), suffered amnesia (forgetting crucial methods like getRadius), got stuck in anxiety loops (pacing back and forth), spawned inside walls, divided by zero resulting in dimensional warping (NaN/Infinity coordinates), and achieved perfect stealth (random invisibility bugs).

* **The Ghost in the Machine (The `.classpath` Haunting):** The most stubborn ghost of all. It hid in the IDE's configuration, making our `res` folder invisible to the game engine. It took multiple rituals and a manual file creation to finally evict this poltergeist. **Status: EVICTED.**

* **The Disco Spider & The Moonwalk:** Our enemies were born with a rebellious spirit, spinning in place and moonwalking in the wrong direction. We battled their inverted compasses and taught them the laws of trigonometry. **Status: Choreographed into submission.**