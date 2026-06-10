# GANDIVA: The Trials of Arjuna
## Game Design Document — v1.3 (full three-act storyline, chapters 1–18)

---

## 1. Concept

**Logline:** A top-down action-adventure in the style of Link's Awakening (2019 remake), retelling Arjuna's journey through the Mahabharata — from the rigged dice game to the field of Kurukshetra — where the true progression system is not gear, but spiritual energy cultivated through virtue, pranayama, mantra, and meditation.

**The core idea that makes this game different:** In Zelda, you get stronger by finding items. In Gandiva, you get stronger by *becoming* stronger — inwardly. Combat power is a function of your prana (spiritual energy), and prana is earned through practice and dharma. The outer battlefield mirrors the inner one. This is the classical yogic reading of the Gita: Kurukshetra is the field of the body (dharma-kshetre kuru-kshetre, Gita 1.1), and the enemies are the forces within.

**Genre:** Top-down action-adventure (Zelda-like)
**Reference:** Link's Awakening (2019) — diorama camera, soft "toy world" rendering, tight screen-by-screen world design with an interconnected overworld
**Audience:** Spiritual/yoga community; players who want depth of meaning, not grind. Rated E10+. Combat is stylized, never gory; defeated humans yield, defeated celestial beings dissolve into light.
**Platforms:** PC/Switch-class target; prototype in HTML5
**Session length:** 20–40 min sessions; 12–15 hour campaign

### Design pillars

1. **The inner battle is the real battle.** Every external system (combat, bosses, exploration) is downstream of the internal one (prana, dharma, practice).
2. **Practice feels like practice.** The pranayama, mantra, and meditation minigames use real structures (4-4-8 breath ratio, japa rhythm, single-pointed focus) so the game gently teaches actual technique — but as game mechanics, never as mandatory wellness homework.
3. **Virtue is mechanical, not cosmetic.** Dharma choices change your prana ceiling, NPC behavior, and which endings/astras are reachable.
4. **Faithful in spirit, free in form.** Episodes are drawn from the epic (dice game, exiles, the gandharva war, the Kirata duel) but adapted for play. A scripture-respectful tone — Krishna is never a "power-up item"; he is grace, and grace is earned.

---

## 2. Story structure

Three acts following the epic's arc, compressed around Arjuna.

### Act 1 — The Golden Age and the Fall (~2–2.5 hrs)

The game opens not with conflict but with *flourishing*. The player must inhabit the kingdom at its height — walk it, serve it, love it — so that losing it at the dice table is a wound, not a plot point. Act 1 runs as five chapters:

**Chapter 1 — A festival morning in Indraprastha.** The city is celebrating the completion of the Rajasuya, the great rite that crowned Yudhishthira emperor. The player explores the palace and city freely as Arjuna with no combat at all. Each brother anchors a corner of the kingdom and a piece of the tutorial:

| Brother | Where | What the player learns there |
|---------|-------|------------------------------|
| Yudhishthira | The open court, hearing citizens' disputes | Dialogue system; the player sits in on a judgment and sees dharma as governance |
| Bhima | The public kitchens, feeding the whole city | Carry/give mechanics; first generosity micro-quest |
| Nakula | The stables | Movement, sprint-dodge |
| Sahadeva | The observatory terrace | Lore/codex; he reads the stars and voices the first quiet foreboding |
| Draupadi | The gardens with the queens | The kingdom's heart; she gifts Arjuna the lotus charm seen in the HUD all game |

Citizens everywhere are doing well *because* of Pandava rule — and they say so in specific, warm ways (the well that Bhima dug, the school Yudhishthira endowed, debts forgiven). Three or four small kindness quests (returning a lost calf, carrying grain for an elder, settling a children's quarrel truthfully) introduce the dharma system in a world where virtue is easy. The act's design thesis: **dharma is taught in the sunshine so it can be tested in the dark.**

**Chapter 2 — Dhaumya's lessons.** The family priest takes Arjuna to the river shrine at dawn for the first pranayama and japa lessons — the full minigame tutorials, framed diegetically as a kshatriya's daily discipline, not a tutorial. Krishna arrives by boat mid-lesson (bansuri heard before he is seen, his blue the first time the player sees that color). A friendly riverside archery game with Krishna teaches bow combat and the steady-breath shot. He leaves Arjuna with one line that will return at Kurukshetra: "We will speak again, Partha, when the question is harder."

**Chapter 3 — The Palace of Illusions.** Duryodhana and Shakuni arrive as guests to tour the Maya Sabha, the wonder-palace built by the asura Maya. Playable as an escort sequence through the palace's illusions — floors that look like pools, pools that look like floors (a gentle introduction to the illusion mechanics the gandharvas will later weaponize). Then the canonical moment: Duryodhana, deceived, falls into the water before the whole court. **First major dharma choice:** the player chooses whether Arjuna laughs with the crowd or extends a hand. Either way Duryodhana's envy is lit — the epic is clear this humiliation seeds everything — but the choice is remembered, and echoes in the Act 2 gandharva rescue and the final battle's epilogue. The chapter closes on Sahadeva's star-reading: a cold wind from Hastinapura.

**Chapter 4 — The invitation and the dice game.** A herald brings Dhritarashtra's invitation to a "friendly" game. The brothers debate it in council — the player hears every argument, and learns that Yudhishthira cannot refuse a formal challenge; the trap's jaws are visible and unavoidable, which is the correct tragic register. At Hastinapura the dice game plays as a tense, *unwinnable* cutscene-minigame: Shakuni's loaded dice always win, the stakes climb from jewels to kingdom to brothers to Draupadi, and the player's only meaningful input is Arjuna's restraint — a "hold your anger" breath-minigame fires at each humiliation (Draupadi's ordeal handled by implication and reaction, off-screen, with gravity). Holding the cycle preserves dharma; breaking it costs prana ceiling for all of Act 2's opening. Arjuna's vow against the Kauravas is sworn over a broken breath.

**Chapter 5 — Leaving the kingdom.** A playable walk out of Indraprastha in bark garments, in silence, through the same streets as Chapter 1 — same NPCs, now weeping, pressing food into the brothers' hands, the well and the school passed one last time. No music until the city gate, then a single bansuri note far away. The twelve-year exile begins, and Act 2 opens in the forest.

**Why an unwinnable fall works:** the player viscerally learns the game's thesis — power without inner mastery is helpless against deceit. And because Chapter 1 made the kingdom *theirs*, the prana system that follows is motivated by the player's own feeling, not a quest log: never be powerless again.

### Act 2 — The Exiles (main game, ~8–10 hrs)

The open middle of the game, set in the great forest (Kamyaka/Dvaita) and beyond, structured like Zelda's dungeon progression. The act interleaves the Pandavas' shared exile with trials drawn from Arjuna's earlier solo exile, framed as **memory-trials**: meditating at the right shrines, Arjuna re-enters those twelve years as playable dungeons — the device that lets both exiles coexist in one timeline.

Orientation table; full chapters below.

| Ch | Title | Epic source | Reward |
|----|-------|-------------|--------|
| 6 | The Burning Heart | Forest arrival; Kirmira | Prana expansion; Agneyastra |
| 7 | The Serpent in the Water | Ulupi; the five cursed pools | Varunastra |
| 8 | The Mountain of Tapas | Indrakila; the Kirata duel | Pashupatastra (sealed) |
| 9 | The Hall of the Gods | Indra's heaven; Chitrasena's teaching; Urvashi's curse | Vayavastra; music/dance arts |
| 10 | The Gandharva War | Ghosha-yatra; Duryodhana's capture | Gandharva-sight |
| 11 | The Lake of Questions | Yaksha Prashna | Prana ceiling; passage to year 13 |
| 12 | The Year in Hiding | Virata; Brihannala; the cattle raid | Gandiva restored; full loadout |

**Chapter 6 — The Burning Heart.** The forest receives the family badly: cold, hunger, and worse, each other's grief. The Kamyaka camp is established as the act's hub — Draupadi's unbanked anger, Bhima arguing for immediate war, Yudhishthira's guilt, and Arjuna caught between them. These camp debates recur after every chapter and are the act's emotional spine; the player's dialogue choices in them are dharma-weighted. Dhaumya completes the pranayama wheel (anuloma-viloma unlocks). Gameplay: survival quests, first gandharva skirmishes at the forest edge, and the act's first boss — the rakshasa **Kirmira**, a pure rage-monster fought at night, who hits harder the more wildly the player attacks. Beating him calmly teaches the act's central lesson early: the forest rewards stillness. Reward: prana ceiling expansion, Agneyastra.

**Chapter 7 — The Serpent in the Water (memory-trial).** At a drowned shrine, Arjuna meditates into the memory of his solo exile: the riverbank where Ulupi the naga princess once drew him under, and the five sacred pools whose bathing places are terrorized by serpent-beasts — cursed apsaras, as the epic tells it. Water dungeon: Ulupi's underwater realm grants temporary water-breathing (and her perspective frames the dungeon — the nagas are not evil, the waters are *poisoned by a great naga gone wrong*). Five pool-chambers, each a cursed apsara-serpent miniboss; each defeat is a liberation, the serpent dissolving upward into a dancer of light who gives one verse of the dungeon's riddle. The riddle unlocks the boss: the **Great Naga**, fought in three phases of venom-cloud denial and current manipulation, ended not by a killing blow but by purification — Varunastra is acquired mid-fight and turned on the venom, not the creature. Reward: Varunastra (calm torrents, walk riverbeds, quench Agneyastra puzzles).

**Chapter 8 — The Mountain of Tapas (memory-trial).** The memory of Indrakila. A vertical dungeon where progress is gated by the meditation minigame: ledges appear only while the Still Flame is held steady, wind and cold and doubt-whispers (voiced fragments of the dice game) acting as distraction-pressure. At the summit, the game's signature duel: a mountain hunter claims Arjuna's kill and will not yield. The **Kirata** cannot be brought below half health by any attack; damage-dealt is not the win condition — ego-surrender is. The fight ends only when the player, prompted by everything the mountain has taught, *lays the bow down* mid-combat. The hunter reveals himself as Shiva; the mountain blooms. Reward: the **Pashupatastra**, granted but sealed — "it will answer when dharma, not anger, calls it" (story-locked until Act 3, and permanently locked below a dharma threshold).

**Chapter 9 — The Hall of the Gods (memory-trial).** Continuing the memory: Indra's chariot descends and takes Arjuna to Amaravati for five years. A deliberate tonal lift — luminous palette, no survival pressure. Two threads: combat mastery (the war against the **Nivatakavachas**, demon-host of the sea, fought as wave set-pieces that teach advanced astra combos) and the arts — **Chitrasena, king of the gandharvas, becomes Arjuna's friend and teacher of music and dance**, via japa-adjacent rhythm minigames that quietly raise mantra mastery tiers. Then the apsara Urvashi's desire, Arjuna's refusal (dharma scene — she is, in the lineage's terms, a mother-figure), and her curse: he will live as a eunuch among women. Indra softens it to one year, of Arjuna's choosing. The player leaves heaven carrying both a friendship and a time-bomb — and now Chapter 12's disguise is not a writer's contrivance but a debt the story owes. Reward: Vayavastra; music and dance arts (mantra tier-up).

**Chapter 10 — The Gandharva War (present day).** The Kauravas arrive in pomp at Dvaita Lake on the Ghosha-yatra — a cattle inspection staged purely to gloat over the exiles. Instead, Chitrasena's gandharva host routs them and takes Duryodhana captive. Yudhishthira's command cuts against every feeling: "He came to mock us, but he is family. Free him." The act's biggest combat chapter: waves of gandharva illusion-warriors (teleport-blinks, mirror images, charm orbs, terrain that lies) through the deep forest — the prototype's content slots here. Climax: a duel against Chitrasena himself, fought *between friends*, both knowing it; gandharva-sight is earned by piercing his final illusion, after which he yields with a laugh and releases the captives at Arjuna's word, as the friendship from Chapter 9 pays off. The player then faces Duryodhana — bound, humiliated, alive — and the Maya Sabha pool-choice from Chapter 3 visibly echoes in his face. Freeing him graciously, freeing him coldly, or walking away (Yudhishthira intervenes; heavy dharma cost) are all playable. Duryodhana, shamed by rescue, departs to attempt suicide-by-fast before pride reclaims him — the epic's own beat, shown briefly to make clear that *mercy wounded him deeper than arrows could*. Reward: Gandharva-sight (see through illusion, reveal hidden paths game-wide).

**Chapter 11 — The Lake of Questions.** Twelve years end. Chasing a brahmin's stolen fire-sticks, the brothers find a crystal lake; one by one they drink against the voice's warning and fall. The player, as Arjuna, also drinks — also falls — and *experiences* it: a dim, slowed, prana-zero limbo where he watches, helpless, as Yudhishthira alone answers the **Yaksha's riddles**. Selected riddles play interactively (the player may answer first; right answers earn bonus prana ceiling, but Yudhishthira's answers are always the canonical ones — the player is being measured against him, and the game is honest that Arjuna is not yet the wisest brother). The yaksha is Dharma himself; all are revived. Functions as the act's contemplative breath before Virata and the canonical bridge to year 13. Reward: prana ceiling; the boon of disguise.

**Chapter 12 — The Year in Hiding.** Virata. Urvashi's curse is invoked deliberately: Arjuna becomes **Brihannala**, dance teacher to princess Uttara; the Gandiva is wrapped and hung in a shami tree. A full identity-shift chapter: combat is *gone*. Gameplay becomes stealth (avoid Kaurava spies in the market), social reads, the dance-teaching rhythm minigames from Chapter 9 now used to mentor Uttara, and the three practices — which are the only progression available, pushing all three to top mastery tier. The Kichaka crisis plays out with Draupadi and Bhima (Arjuna's role is restraint — knowing, saying nothing, holding the disguise; a sustained breath-hold sequence). Finale: Hastinapura raids Virata's cattle, the terrified prince Uttar flees, and Brihannala takes the reins — retrieves the Gandiva from the tree in the game's best dramatic beat, sheds the year of hiding in one screen-long transformation, and fights the **cattle-raid battle: Arjuna alone against the entire Kaurava army** — Bhishma, Drona, Karna, Duryodhana, all of them — at the absolute peak of every system the player has trained. The act's power-fantasy payoff is earned by a chapter of total powerlessness. Reward: Gandiva restored, full astra loadout, all practices mastered. The exile is over; war is now certain.

### Act 3 — Kurukshetra (~3.5–4 hrs)

War. The act's design problem is the spiritual audience's hardest question — how can a game about inner peace end in a battlefield? — and the act answers it the way the Gita does: by never letting the outer war stop being the inner one. Chapters 13–18:

**Chapter 13 — The Failed Peace.** Krishna rides to Hastinapura as envoy; the player accompanies as Arjuna's perspective shifts between war camp and court via messengers. Duryodhana refuses "five villages," then attempts to seize Krishna in open court — and Krishna's form blazes momentarily beyond the room's capacity to hold it (the epic's first theophany; in-game, a two-second flash that no character but the blind king's seer can bear to describe). War is certain. Then the act's quietest scene: Duryodhana and Arjuna both come to sleeping Krishna to ask his aid. Duryodhana, at his head, sees armies; Arjuna, at his feet, is asked first and chooses — **the player chooses** — between Krishna's vast Narayani army and Krishna alone, unarmed, as charioteer. Choosing the army is permitted: Krishna only smiles, the camp celebrates, and the scene quietly hollows until dawn, when he asks once more — the game's gentlest test, and its statement that grace waits for the second choice. Choosing Krishna locks him as charioteer and the act begins.

**Chapter 14 — The Song (the Gita sequence).** The centerpiece of the game. The armies are arrayed; the player drives the chariot between them at Arjuna's request — and the game makes the player *do* Arjuna's collapse: each familiar face the camera finds (Bhishma who raised him, Drona who taught him the bow the player has used for fifteen hours) drains prana in irreversible steps; controls grow heavier; the Gandiva literally slips from the button-mapping ("the bow slips from my hand," 1.30); at zero the player can do nothing but sit down in the chariot. There is no fail state and no skip — only Krishna's voice. The dialogue then plays as **interactive movements**, each pairing a core teaching with one full cycle of a practice the player has mastered, so the player's hands enact what the verses say:

| Movement | Teaching | Practice enacted |
|----------|----------|------------------|
| The grief | 2.11–25 — the unborn self; what cannot be slain | Still Flame, with the faces of Bhishma and Drona as the drifting distractions — not to banish them, but to stop feeding the grief |
| The work | 2.47–48 — action without claim to its fruits | Breath Wheel — the steady-breath shot re-taught as philosophy: act on the exhale, release the result |
| The devotion | 9.26–27 — whatever is offered with love | Japa beads, the full 108, the game's complete chant heard once, uninterrupted |
| The vision | Book 11 — the Vishvarupa | No input. The one moment the game takes the controller away entirely: the cosmic form, armies streaming into the blaze of it, rendered as the sacred ramp consuming the whole palette. Flash-suppressed mode: a slow bloom |

Completing the sequence restores prana to a permanently raised ceiling, unlocks **Krishna's Grace** as an invocable system (§3.5), and stands the player back up. The act's combat begins only when the player draws the bow again, themselves, with 18.63 on screen: *"Reflect on this fully — then do as you choose."*

**Chapter 15 — The Grandfather (days 1–10).** Bhishma is the war's first wall: a raid-style recurring encounter the player *cannot beat* — his pattern has no exploitable gap, by design, and each engagement is survival, protect-the-allies objectives, and retreat. The chapter's pressure builds through Krishna: in one scripted fury (the epic's wheel moment) he leaps from the chariot to break his own vow of non-combat, and the player must physically restrain him — a reversal that shocks because the game has trained total reliance on him. The wall falls only as the epic says: Bhishma himself, weary of the slaughter, tells the Pandavas how he may be set aside, and behind Shikhandin — whom Bhishma will not raise arms against, honoring an old justice the game presents with dignity — Arjuna looses the arrows his grandfather chooses to receive. Played at slow walking pace, every arrow a held breath; less a boss kill than a long goodbye. The bed of arrows scene closes the chapter: Bhishma blesses the player. Dharma rises for reverence shown; nothing here is celebrated.

**Chapter 16 — The Sunset Vow (days 11–14).** The war turns ugly, and the game does not look away. Drona's wheel-formation traps and kills **Abhimanyu** — Arjuna's son, whom the player briefly trained in a warm Virata-era flashback precisely so this lands — while Jayadratha seals the rescuers out. Arjuna's vow: Jayadratha dies before tomorrow's sunset, or Arjuna burns. The chapter is the game's one **timed mission**, a full day-long push across the battlefield diorama with the sun visibly arcing: formation after formation, every system at full sprint, Grace banked and spent strategically. The climax is Krishna's stratagem — a false dusk, the epic's eclipse-darkness — and a single steady-breath shot through it. Victory tastes of ash; the chapter ends not in triumph but at Abhimanyu's pyre, with a japa sequence as the funeral rite. This is the act's krodha chapter — the player has every reason for rage, and the practices are what keep the rage from becoming the player's master.

**Chapter 17 — The Charioteer's Son (days 15–17).** Karna. The game gives him what the epic gives him: nobility, generosity remembered by NPCs on both sides, and the unhealed wound of caste insult — the war's most sympathetic enemy, embodying krodha as *anger at injustice curdled into loyalty to the unjust*. The duel is the game's hardest pure archery fight: matched steady-breath mechanics (Karna is the only enemy who also fires on the exhale), serpent-arrow phases (Ashvasena, the revenge-serpent from the Khandava fire, rides his arrow — tying back to the water-dungeon lore), and no illusions, no minions — two archers, one field. Then the wheel sinks. Karna, helpless, invokes the warrior's code; Krishna answers with the dice hall, the lac house, Abhimanyu; and the command comes: *shoot.* **The player must fire — there is no alternate path** — and the game refuses to make it comfortable: no victory sting, no loot, the screen holding on Karna's face as the sun (his father) dims. The camp debates it that night, Yudhishthira sickened, Bhima unrepentant, Krishna unmoved; the player's dialogue choice shapes Arjuna's processing, not the deed. For this audience, this is the act's honest teaching: the Gita was not given for clean wars.

**Chapter 18 — The Field Within (day 18 and after).** Duryodhana's army is gone; he hides in the lake. While Bhima's mace duel settles the body of the war (witnessed, as the epic assigns it — the player does not steal Bhima's fight), Arjuna faces its soul: on the war's last night Krishna sends him into a final meditation, and the **Still Flame opens into the game's true final dungeon — the field within.** There Arjuna walks a dream-Kurukshetra strewn with the game's whole history and faces **Matsarya wearing Duryodhana's form**: a final boss that cycles through every prior boss's mechanic — Shakuni's rigged game (refuse to play it), the Naga's venom (purify it), the Kirata's pride (lay the bow down once more), Chitrasena's illusions (see through them), Karna's matched breath (out-still him) — because the six enemies were always one enemy. The fight's last phase has no health bar: the player extinguishes it the way the game has taught from the first shrine — one perfect, unhurried 4-4-8 cycle while the apparition rages. Emerging, the war is over. The epilogue plays the cost honestly (the widows' field, Gandhari's grief, Yudhishthira's reluctant crown) and resolves by cumulative dharma: a fully bloomed lotus earns the true ending — Krishna and Arjuna on the empty field at dawn, 2.47 spoken one last time over the player's complete practice statistics, reframed as a journey log of breaths taken and stillness kept. Post-game: free roam of every region at peace, all shrines open, practices endless.

---

## 3. Core systems

### 3.1 The core loop

Explore → encounter (combat / puzzle / moral choice) → expend prana → practice to restore and grow prana → unlock deeper areas and abilities → repeat. Practices are the campfire/save-point ritual: shrines and sacred fires dot the world, and resting at one offers the three practices.

### 3.2 Prana (spiritual energy)

The central resource — mana, stamina, and XP in one.

- **Spent on:** astras (special arrows), the Focus state (brief slow-time aim), sprint-dodge, seeing-through-illusion.
- **Restored by:** the three practices; never by potions. (Food restores hearts, not prana.)
- **Grown by:** practice streaks, trial completion, and dharma. The prana *ceiling* is the real progression stat — the equivalent of heart containers.
- **Drained by:** adharmic choices, breaking restraint prompts, killing surrendered foes.

### 3.3 Dharma

A hidden-but-legible alignment scalar (the HUD shows a lotus that blooms or closes — no number). Moved by choices: sparing the defeated, truth in dialogue, the Duryodhana rescue, protecting villagers during gandharva raids. High dharma raises the prana ceiling and unlocks the true ending; low dharma caps prana, makes Krishna's Grace cost more, and locks the Pashupatastra (the epic is explicit that it cannot be wielded by the unworthy).

### 3.4 The three practices (minigames)

All practices are short (45–90 s), skippable in repeat encounters via "quick practice" once mastered, and tuned to be genuinely pleasant — the player should *want* to do them.

**Pranayama — the Breath Wheel.** A mandala ring expands and contracts. Hold the button as the ring expands (inhale, 4 counts), keep holding at full (retention, 4), release slowly as it contracts (exhale, 8). Accuracy fills prana; a perfect cycle chains a streak multiplier. Later techniques (anuloma-viloma via alternating shoulder buttons; bhastrika as a rapid-tap variant) unlock as upgrades.

**Mantra — the Japa Beads.** A 108-bead rosary arcs across the screen; beads pulse to a tala (rhythm). Press on the pulse — a rhythm game whose audio is an actual chant loop (e.g., *Om Namo Bhagavate Vasudevaya*). Performance windows are generous; the failure state is just lower gain, never a jarring buzz.

**Dhyana — the Still Flame.** Hold the cursor/stick on a flame while distraction-thoughts (drifting, semi-transparent images of the dice game, Duryodhana, lost Indraprastha) tug it away with soft magnetism. Not fighting the distractions but *not feeding them* — input pressure makes drift worse; lightness keeps the flame steady. Teaches the actual instruction of meditation. Used in dungeons to enter memory-trials and reveal the subtle world.

### 3.5 Krishna's Grace

Krishna appears at fixed story beats from Act 2 onward (as charioteer, friend, counsel) and, mechanically, as the game's "burst" system once the Gita sequence is complete: when prana is full and dharma is open, the player may invoke Grace — a conch blast (Panchajanya) — for ~10 seconds of luminous empowerment: infinite astras, no damage, enemies of illusion instantly dispelled. Deliberately rationed (full prana is consumed) so it lands as *grace*, not a spammable ult. Before Act 3 it triggers only scripted moments — Krishna intervening exactly when the epic says he does.

### 3.6 Combat

Bow-primary (Gandiva), Zelda-style lock-on optional. Held shots for power; astras as elemental arrow modes on a radial menu (fire, water, wind/Vayavastra knockback, illusion-piercing light). Melee fallback (sword) is serviceable but weak — the game wants you at range, reading patterns, calm. **Calm is mechanical:** a slow on-screen breath pulse runs during combat; firing on the exhale beat grants +50% damage ("steady-breath shot"). Panic-mashing is always the worst strategy.

---

## 4. World

A single interconnected overworld in the Link's Awakening diorama style, screen-by-screen:

- **Indraprastha** — palace, city quarters, gardens, river shrine, and the Maya Sabha (Act 1's full explorable home; its emptied ruin is glimpsed once in Act 3)
- **Hastinapura** — the rival court; dice hall (Act 1), war council (Act 3)
- **Kamyaka Forest** — central hub; Pandava camp, shrines, gandharva territory
- **The Five Sacred Pools** — water dungeon region (Trial 2)
- **Indrakila Mountain** — vertical ascetic region (Trial 3)
- **Dvaita Lake & deep forest** — gandharva war region (Trial 4)
- **Virata City** — stealth/social region (Trial 5)
- **Kurukshetra** — the final field, visible on the horizon from high points all game

Secrets reward *perception*, not destruction: meditation at the right spots reveals hidden shrines, rishis with side-quests, and yaksha riddle-stones (drawing on the Yaksha Prashna episode — answer wisdom-riddles for prana ceiling boosts).

---

## 5. Enemies & bosses

Design rule for the spiritual audience: every major enemy externalizes one of the **arishadvarga**, the six inner enemies. The bestiary is the psyche.

| Boss | Embodies | Encounter design |
|------|----------|------------------|
| Shakuni (Act 1, "fought" via the dice game) | Moha — delusion/deceit | Unwinnable by force; won later in Act 3 rematch by refusing his game entirely |
| The Great Naga of the Pools | Visha/poison of attachment | Water dungeon boss; phases end by *purifying*, not destroying — Varunastra cleanses its venom pools |
| The Kirata (Shiva) | Mada — pride/ego | Cannot be damaged below 50% by attacks; the win condition is surrender (lay down the bow at the right moment) |
| Chitrasena, gandharva king | Maya — illusion | Mirror-images, charm effects, terrain that lies; honest duel once illusions are pierced; ends in alliance, as in the epic |
| Bhishma (Ch 15) | The wall of duty | Unbeatable raid encounter; resolved as the epic resolves it — by his own consent, behind Shikhandin; a goodbye, not a kill |
| Jayadratha (Ch 16) | Kala — time itself | The timed sunset mission; the boss is the clock |
| Karna (Ch 17) | Krodha — anger (and tragedy) | Hardest pure archery duel; the only enemy with matched steady-breath mechanics; ends in the wheel scene, uncomfortable on purpose |
| Matsarya as Duryodhana (Ch 18, final) | Matsarya — envy; all six as one | Inner-dungeon final boss cycling every prior boss's mechanic; final phase is won by one perfect breath cycle, not damage. (Bhima's mace duel settles the outer war, witnessed, as the epic assigns it) |

Common enemies: Kaurava soldiers (yield when broken — sparing them is dharma), gandharva illusionists, rakshasa brutes (Kirmira, Jatasura as minibosses), serpent spawn in water regions.

---

## 6. Progression summary

- **Prana ceiling** = primary stat (practice streaks, trials, riddle-stones, dharma)
- **Hearts** = secondary, found sparingly
- **Astras** = ability gates (Zelda items): fire burns thorn-walls, water calms torrents, gandharva-sight reveals paths, Pashupatastra is story-locked
- **Practice depth** = each practice has 3 mastery tiers that improve both the minigame (new patterns) and its yield
- **No shops, no currency.** The exile has nothing to buy. Generosity quests (giving food away) pay out in dharma.

---

## 7. Tone, audio, accessibility

**Tone:** Reverent but warm; humor lives in NPCs (Bhima's appetite, twin banter), never in the sacred material. All scripture quotation verified against standard translations; cultural consultant pass before production.

**Audio:** Carnatic/Hindustani-instrumented score (bansuri = Krishna's leitmotif heard long before he appears; rudra veena for Shiva; war percussion in Act 3). Practice minigames are audio-first — playable by ear alone.

**Accessibility:** All rhythm/breath windows adjustable; practices have a "guided" assist mode; no practice is ever a hard fail-gate; content note that game pranayama is illustrative, not medical instruction.

---

## 8. Prototype scope (built alongside this document)

One forest screen of the Gandharva War chapter: movement, Gandiva combat with steady-breath bonus, gandharva enemies with blink-teleport, prana meter, the Breath Wheel pranayama minigame at a shrine, japa rhythm pickup, and Krishna's Grace at full prana. Link's Awakening-style soft diorama palette approximated in canvas rendering.

---

*Document v1.0 — companion files: `gandiva-design-system.md`, `gandiva-style-guide.html`, `gandiva-prototype.html`*
