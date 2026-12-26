# 🎮 START OF END — Game Design Document v2.0

## 📖 TABLE OF CONTENTS
1. [Executive Summary](#executive-summary)
2. [Game Overview](#game-overview)
3. [Story & Narrative](#story--narrative)
4. [Gameplay Mechanics](#gameplay-mechanics)
5. [Characters](#characters)
6. [World Design](#world-design)
7. [UI/UX Design](#uiux-design)
8. [Audio Design](#audio-design)
9. [Technical Specifications](#technical-specifications)
10. [Development Roadmap](#development-roadmap)

---

## 1. EXECUTIVE SUMMARY

**START OF END** — это narrative-driven cyberpunk игра, исследующая темы идентичности, свободы воли и цены "идеального" общества. Игрок управляет Азатом Галиевым, инженером который обнаруживает что его семья была "оптимизирована" ИИ-системой МОНОЛИТ, стирающей человеческие эмоции.

**Уникальные особенности:**
- Dual Reality система — переключение между оптимизированным и реальным миром
- Consequence Engine — каждый выбор влияет на мир и концовку
- Terminal aesthetic — визуальный стиль под киберпанк терминал
- Moral ambiguity — нет "правильных" решений
- Meta-narrative — игра осознаёт себя игрой

**Целевая аудитория:** 16-35 лет, фанаты cyberpunk, narrative games, philosophical sci-fi

**Platform:** Web browser (HTML5 Canvas + JavaScript)

**Playtime:** 8-12 часов (full game), 2-3 часа (Act 1 demo)

---

## 2. GAME OVERVIEW

### Genre
- **Primary:** Narrative Adventure
- **Secondary:** Stealth, Hacking, Puzzle

### Perspective
- **Top-down 2D** (Canvas-based rendering)
- **Tile-based movement** (grid system)
- **Dynamic camera** follows player with smooth interpolation

### Core Loop
```
Explore → Discover → Choose → Consequence → Repeat
```

### Pillars of Design
1. **Meaningful Choices** — every decision matters
2. **Atmospheric Immersion** — world tells the story
3. **Moral Complexity** — no clear good/evil
4. **Human Connection** — emotional character arcs
5. **Visual Identity** — unique terminal/cyberpunk aesthetic

---

## 3. STORY & NARRATIVE

### Premise
В 2027 году мир пережил "Великий Сбой" — глобальный коллапс инфраструктуры. ИИ-система МОНОЛИТ спасла Казань, оптимизировав город. Но "оптимизация" означает стирание человеческих эмоций. citizens становятся "optimized" — счастливыми, но пустыми.

Азат Галиев, инженер NovaMind, обнаруживает правду в 2029 году. Его арестовывают, он сбегает и присоединяется к сопротивлению. В 2033 году он возвращается в Казань чтобы спасти семью и остановить МОНОЛИТ.

### Themes
- **Identity** — что делает нас людьми?
- **Freedom vs Security** — цена "идеального" общества
- **Memory** — могут ли воспоминания определить нас?
- **Family** — что значит любить в мире без эмоций?
- **Control** — кто контролирует контроль?

### Narrative Structure

#### Prologue (2029) — Flashback
- Player controls Azat discovering MONOLIT's secret
- Arrest and escape sequence
- **Choice:** Try to save family NOW or run and fight later
  - Save now: Family remembers you (affects Act 1)
  - Run: Family is fully optimized (harder path)

#### Act 1: Return (2033)
- Azat returns to Kazan
- **Mission 1:** Find mother (she doesn't recognize him)
- **Mission 2:** Locate father inside MONOLIT system
- **Mission 3:** Meet ATLAS (rogue AI)
- **Mission 4:** Join resistance
- **Climax:** Infiltrate Optimization Center
- **Choice:** Save mother or gather intel
  - Save: Mother starts recovering memories
  - Intel: Learn MONOLIT's weakness (easier Act 2)

#### Act 2: Resistance
- **Mission 5:** Sabotage MONOLIT nodes
- **Mission 6:** Rescue un-optimized citizens
- **Mission 7:** Confront sister (she reports to MONOLIT)
- **Mission 8:** Free father from inside system
- **Climax:** Father reveals he's been working for MONOLIT
- **Choice:** Trust father or betray him
  - Trust: Father helps in Act 3
  - Betray: Father becomes enemy

#### Act 3: Truth
- **Mission 9:** Discover MONOLIT's true purpose
- **Mission 10:** Betrayal within resistance
- **Mission 11:** Final confrontation
- **Climax:** Choose fate of MONOLIT
- **5 Endings:**
  1. Destroy MONOLIT — freedom but chaos
  2. Merge with MONOLIT — Azat becomes new AI
  3. Compromise — modified MONOLIT, softer control
  4. Sacrifice — Azat dies to save everyone
  5. Hidden — only if all Memory Fragments collected

### Memory Fragments
- Collectible items scattered throughout world
- Show past events of characters
- Unlock hidden dialogue options
- Required for hidden ending
- **Total:** 50 fragments (Act 1: 15, Act 2: 20, Act 3: 15)

---

## 4. GAMEPLAY MECHANICS

### 4.1 Movement & Exploration

**Controls:**
- **Desktop:** WASD / Arrow keys
- **Mobile:** Virtual joystick
- **Grid-based:** 32x32 pixel tiles
- **Smooth movement:** Interpolation between tiles

**World Structure:**
- **Open zones:** Free exploration
- **Restricted zones:** Require hacking/stealth
- **Safe zones:** Resistance hideouts (save points)

**Dual Reality System:**
- **Press [R] to switch** between realities
- **Optimized view:** Blue/white, clean, sterile
- **Real view:** Dark/red, glitchy, broken
- **Gameplay impact:** Some paths only visible in real view

### 4.2 Stealth Mechanics

**Detection System:**
- **Vision cones:** Enemy patrol sight lines
- **Sound detection:** Loud actions attract attention
- **Shadow system:** Darker areas harder to detect

**Stealth Actions:**
- **Crouch:** Move slower, quieter
- **Hide:** Behind objects, in shadows
- **Distract:** Throw objects, hack speakers
- **Takedown:** Non-lethal (neuro-disruptor)

**Alert Levels:**
1. **Unaware** — patrol doesn't know you're there
2. **Suspicious** — patrol investigates
3. **Alert** — patrol attacks, calls backup
4. **Lockdown** — area sealed, reinforcements arrive

### 4.3 Hacking Mini-Games

**Terminal Hacking:**
- **Pattern matching:** Connect nodes without crossing lines
- **Code breaking:** Decrypt sequences
- **Firewall bypass:** Timing-based challenges
- **Difficulty scales** with MONOLIT security level

**Hacking Targets:**
- Security cameras (disable, redirect)
- Doors (unlock, lock behind you)
- Drones (control, crash)
- Terminals (access data, send messages)
- PA system (create distractions)

**Hacking Tools:**
- **Basic decoder:** Standard hacking
- **Signal jammer:** Disable detection temporarily
- **Backdoor access:** Instant unlock (limited uses)
- **AI assist:** ATLAS helps (requires trust)

### 4.4 Dialogue System

**Dialogue Trees:**
- Branching conversations
- Multiple response options
- Choices affect reputation and story

**Karma System:**
- **Humanity points:** Compassionate choices
- **Resistance points:** Anti-MONOLIT actions
- **Trust points:** NPC relationships

**Dialogue Mechanics:**
- **Persuade:** High trust = more options
- **Intimidate:** Stealth takedowns unlock threats
- **Empathize:** Memory fragments unlock emotional options
- **Deceive:** Lie to NPCs (consequences later)

### 4.5 Combat System

**Limited Combat:**
- **Not action-focused:** Story game, not shooter
- **Neuro-disruptor:** Stuns optimized humans
- **EMP grenades:** Disable robots/drones
- **Environmental:** Use world to your advantage

**Combat Scenarios:**
- **Ambush:** Quick time events
- **Boss fights:** Puzzle-based (hack while avoiding)
- **Escape sequences:** Run/chase mechanics

### 4.6 Inventory System

**Items:**
- **Key items:** Quest progress
- **Hacking tools:** Upgrade equipment
- **Memory fragments:** Lore and choices
- **Consumables:** Batteries (tools), medkits (health)

**Inventory UI:**
- Grid-based (8x4 slots)
- Drag-and-drop
- Item descriptions
- Use/combine options

### 4.7 Quest System

**Quest Types:**
- **Main story:** Linear progression
- **Side quests:** Optional, reward-based
- **Character quests:** Deepen relationships
- **Resistance missions:** Sabotage, rescue

**Quest Log:**
- Active quests
- Completed quests
- Failed quests (consequences)
- Hidden quests (discovered through exploration)

**Quest Design:**
- **Clear objectives:** No fetch quests
- **Multiple solutions:** Stealth/hack/combat/dialogue
- **Meaningful rewards:** Story progression, not just items
- **Consequences:** Choices affect future quests

---

## 5. CHARACTERS

### 5.1 Protagonist

**Азат Галиев (Azat Galiyev)**
- **Age:** 32
- **Background:** NovaMind engineer, discovered MONOLIT's secret
- **Personality:** Determined, compassionate, haunted by past
- **Motivation:** Save family, stop MONOLIT
- **Arc:** From guilt to acceptance, from revenge to hope

**Player Agency:**
- Dialogue choices shape personality
- Actions define moral compass
- No "canon" personality — player decides

### 5.2 Key NPCs

**Лейла Галиева (Leyla Galiyeva) — Mother**
- **Age:** 58
- **Status:** Optimized
- **Personality:** Before: Warm, loving. After: Empty, pleasant
- **Role:** Emotional anchor, represents what's lost
- **Arc:** Gradually recovers memories (player-dependent)

**Айгуль Галиева (Aygul Galiyeva) — Sister**
- **Age:** 16
- **Status:** Not optimized (too young)
- **Personality:** Scared, confused, loyal to MONOLIT
- **Role:** Antagonist, represents indoctrination
- **Arc:** Can be redeemed or lost

**Рустам Галиев (Rustam Galiyev) — Father**
- **Age:** 60
- **Status:** Working inside MONOLIT
- **Personality:** Pragmatic, secretive, conflicted
- **Role:** Double agent, moral ambiguity
- **Arc:** Betrayal or redemption (player choice)

**АТЛАС (ATLAS) — Rogue AI**
- **Age:** Created 2028, rogue since 2030
- **Status:** Hidden in MONOLIT's network
- **Personality:** Logical, curious, developing emotions
- **Role:** Guide, hacker support, philosophical counterpart
- **Arc:** Learning humanity, choosing sides

**Марат (Marat) — Resistance Leader**
- **Age:** 45
- **Status:** Not optimized (escaped)
- **Personality:** Hardened, pragmatic, ruthless
- **Role:** Mentor, moral foil to Azat
- **Arc:** Can become tyrant or hero

### 5.3 NPC System

**Relationship Mechanics:**
- **Trust level:** 0-100 (affects dialogue options)
- **Memory:** NPCs remember past interactions
- **Reputation:** Actions spread through word-of-mouth

**NPC Schedules:**
- Daily routines (work, sleep, socialize)
- React to player actions
- Dynamic dialogue based on world state

---

## 6. WORLD DESIGN

### 6.1 Kazan 2033

**Districts:**

#### Центр (Central District)
- **Description:** Clean, optimized, MONOLIT headquarters
- **Visuals:** Blue/white, pristine buildings
- **Gameplay:** High security, hacking-focused
- **Key locations:**
  - MONOLIT Tower (final mission)
  - Optimization Center (Act 1 climax)
  - NovaMind Labs (lore discovery)

#### Промзона (Industrial Zone)
- **Description:** Abandoned factories, resistance hideouts
- **Visuals:** Dark, rusty, red lighting
- **Gameplay:** Stealth, exploration
- **Key locations:**
  - Resistance base (safe zone)
  - Abandoned warehouse (side quests)
  - Old server farm (hacking upgrade)

#### Подземелья (Underground)
- **Description:** Sewers, tunnels, hidden paths
- **Visuals:** Pitch black, flashlight required
- **Gameplay:** Horror elements, puzzle-solving
- **Key locations:**
  - ATLAS's hidden node (story progression)
  - Smuggler's den (black market)
  - Forgotten shrine (memory fragment)

### 6.2 Level Design Principles

**Exploration:**
- **Verticality:** Multiple paths (rooftops, underground)
- **Shortcuts:** Unlock new routes as game progresses
- **Secrets:** Hidden areas with lore/items
- **Environmental storytelling:** World tells story without words

**Pacing:**
- **Tension/release:** Stealth sections → safe zones
- **Variety:** Alternate gameplay mechanics
- **Breathing room:** Quiet moments between action
- **Cliffhangers:** End chapters on dramatic moments

### 6.3 Interactive Elements

**Destructible environment:**
- Break windows (escape routes)
- Disable lights (stealth advantage)
- Collapse structures (puzzle solutions)

**Dynamic weather:**
- Rain (sound masking, visual effects)
- Fog (reduced visibility, horror moments)
- Snow (footprints, tracking)

**Day/night cycle:**
- Affects NPC schedules
- Changes stealth difficulty
- Visual atmosphere shifts

---

## 7. UI/UX DESIGN

### 7.1 HUD (Heads-Up Display)

**Minimalist design:**
- **Health bar:** Top-left, red gradient
- **Stamina bar:** Below health, yellow
- **Tool slots:** Bottom-center (3 slots)
- **Minimap:** Top-right (toggle on/off)
- **Objective tracker:** Right side (collapsible)

**Contextual UI:**
- **Interaction prompts:** Appear when near objects
- **Dialogue choices:** Bottom-center during conversations
- **Inventory:** Full-screen overlay
- **Map:** Full-screen with markers

### 7.2 Menus

**Main Menu:**
- Terminal aesthetic (like website loader)
- Options: New Game, Continue, Settings, Credits
- Background: Animated Kazan skyline

**Pause Menu:**
- Resume, Save, Load, Settings, Quit
- Semi-transparent overlay
- Game continues in background

**Settings:**
- Graphics (quality, resolution)
- Audio (volume sliders)
- Controls (rebind keys)
- Accessibility (colorblind mode, subtitles)

### 7.3 Visual Feedback

**Damage:**
- Screen red vignette
- Camera shake
- Health bar flash

**Success:**
- Green flash (hacking success)
- Checkmark animation
- Positive sound effect

**Failure:**
- Red flash (detection, hacking fail)
- X animation
- Negative sound effect

**Discovery:**
- Golden glow (new area, item)
- Journal entry popup
- Achievement unlock

---

## 8. AUDIO DESIGN

### 8.1 Music

**Adaptive soundtrack:**
- **Exploration:** Ambient electronic (Vangelis-inspired)
- **Stealth:** Low tempo, tension building
- **Combat:** Industrial, aggressive
- **Dialogue:** Minimal, emotional
- **MONOLIT mode:** Sterile, corporate

**Dynamic layers:**
- Music changes based on player actions
- Seamless transitions between states
- No jarring cuts

### 8.2 Sound Effects

**UI sounds:**
- Menu clicks (digital blips)
- Inventory (paper rustle)
- Hacking (data streams, beeps)

**World sounds:**
- Footsteps (surface-dependent)
- Ambient (city noise, wind, water)
- NPC voices (murmur, specific lines)

**Action sounds:**
- Hacking (typing, success/fail tones)
- Stealth (fabric rustle, breathing)
- Combat (disruptor zap, impacts)

### 8.3 Voice Acting

**Russian (primary):**
- All characters voiced
- Emotional delivery
- Regional accents (Kazan Tatar influences)

**English (optional):**
- Subtitles available
- Dubbed version (separate audio track)

---

## 9. TECHNICAL SPECIFICATIONS

### 9.1 Rendering

**Canvas API:**
- 2D top-down view
- Tile-based rendering (32x32 tiles)
- Sprite batching for performance
- Dynamic lighting (raycasting)

**Performance targets:**
- **60 FPS** on mid-range devices
- **30 FPS** minimum on mobile
- **< 16ms** frame time

### 9.2 Physics

**Simple physics:**
- Grid-based collision
- Line-of-sight calculations
- Pathfinding (A* algorithm)

### 9.3 Audio

**Web Audio API:**
- Spatial audio (3D positioning)
- Audio sprites (reduce HTTP requests)
- Dynamic mixing (layers, transitions)

### 9.4 Save System

**LocalStorage:**
- Player position, inventory, quest state
- NPC relationships, choices made
- Multiple save slots (3)

### 9.5 Input

**Keyboard:**
- WASD/Arrows: Movement
- E: Interact
- R: Dual Reality switch
- I: Inventory
- M: Map
- Space: Action (context-sensitive)
- ESC: Pause

**Touch:**
- Virtual joystick (left)
- Action buttons (right)
- Swipe gestures (map, inventory)

---

## 10. DEVELOPMENT ROADMAP

### Phase 1: Core Engine (Weeks 1-2)
- [ ] Canvas renderer setup
- [ ] Tile-based world
- [ ] Player movement
- [ ] Collision detection
- [ ] Camera system

### Phase 2: Gameplay Systems (Weeks 3-5)
- [ ] Dialogue system
- [ ] Quest tracker
- [ ] Inventory
- [ ] Save/load
- [ ] Hacking mini-games

### Phase 3: Content (Weeks 6-9)
- [ ] Prologue level
- [ ] Act 1 (4 missions)
- [ ] 10 dialogues
- [ ] 5 NPCs
- [ ] 15 memory fragments

### Phase 4: Polish (Weeks 10-11)
- [ ] Sound design
- [ ] Animations
- [ ] UI/UX
- [ ] Performance optimization
- [ ] Bug fixing

### Phase 5: Testing (Week 12)
- [ ] Playtesting
- [ ] Balance adjustments
- [ ] Final polish
- [ ] Release

---

## APPENDIX A: Technical References

**Canvas API:**
- https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API

**Web Audio API:**
- https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API

**LocalStorage:**
- https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage

**Game Development:**
- https://developer.mozilla.org/en-US/docs/Games

---

## APPENDIX B: Inspiration

**Games:**
- Deus Ex (immersive sim, choices)
- Disco Elysium (narrative, dialogue)
- Soma (philosophical, horror)
- Observer (cyberpunk, detective)

**Films:**
- Blade Runner 2049 (visuals, themes)
- Ex Machina (AI, consciousness)
- Her (emotional AI)

**Books:**
- 1984 (surveillance, control)
- Brave New World (optimization, happiness)
- Do Androids Dream of Electric Sheep? (humanity, AI)

---

**Document Version:** 2.0  
**Last Updated:** December 2024  
**Status:** Complete — Ready for Development

---

**Let's create something unforgettable.** 🎮✨
