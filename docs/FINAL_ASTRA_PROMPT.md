# 🚀 ФИНАЛЬНЫЙ ПРОМПТ ДЛЯ ASTRA 6.3 — ТОПОВАЯ AAA ИГРА

## Создай START OF END уровня топовой студии

---

## 📚 ДОКУМЕНТАЦИЯ (ЧИТАЙ ВСЁ!)

1. **`docs/STORY.md`** — полный сюжет (пролог, 3 акта, 5 концовок)
2. **`docs/CHARACTERS.md`** — все персонажи (9 главных, 15+ второстепенных)
3. **`docs/WORLD.md`** — мир (3 локации, dual reality, 40+ мест)
4. **`docs/REFERENCES.md`** — референсы (75+ игр, фильмов, книг)
5. **`docs/EXPANDED_GAME_DESIGN.md`** — расширенный дизайн (50+ миссий, skill tree, достижения)
6. **`docs/SIDE_QUESTS_DETAILED.md`** — детальные сайдквесты (35+ миссий)

---

## 🎯 ЗАДАЧА

Создай **браузерную игру START OF END** уровня топовой AAA студии.

### Масштаб контента:
- **50+ миссий** (15 main + 35+ side quests)
- **100+ достижений**
- **5 концовок** + скрытые концовки
- **75+ персонажей** с dialogue trees
- **40+ локаций** с секретами
- **95+ предметов** с unique rewards
- **Skill tree** с 45 перками
- **New Game+** с unlockables

---

## 🎮 КЛЮЧЕВЫЕ МЕХАНИКИ

### 1. Viral Mechanics (что делает игру захватывающей)
- **Replayability** — 5 концовок, New Game+, secrets
- **Procedural elements** — random encounters, dynamic events
- **Social features** — leaderboards, daily challenges, shareable moments
- **Progression** — skill tree, perks, upgrades, unlockables

### 2. Deep Systems
- **Dual Reality** — переключение между реальностями (геймплей влияние)
- **Stealth** — vision cones, sound detection, shadows, alert levels
- **Hacking** — mini-games, progression, tools
- **Dialogue** — branching, choices, trust system, skill checks
- **Consequence Engine** — choices влияют на мир и концовки
- **Quest system** — main + side quests, multiple solutions

### 3. Content Systems
- **Skill tree** — 3 ветки (Hacking, Stealth, Combat), 45 перков
- **Inventory** — 50+ предметов, unique rewards
- **Achievements** — 100+ достижений (story, gameplay, challenge, secret)
- **Collectibles** — 50 Memory Fragments, secrets, easter eggs

---

## 📊 МАСШТАБ КОНТЕНТА

### Миссии (50+):
- **Main quests:** 15 (Act 1: 5, Act 2: 5, Act 3: 5)
- **Side quests:** 35+
  - Character quests: 10 (глубокие истории персонажей)
  - Resistance quests: 8 (задания сопротивления)
  - Citizen quests: 10 (помощь гражданам)
  - ATLAS quests: 7 (задания от АТЛАСА)

### Персонажи (75+):
- **Main:** 9 (Азат, семья, АТЛАС, МОНОЛИТ, Марат)
- **Side:** 15+ (Тимур, Алсу, Елена, и другие)
- **NPCs:** 50+ (граждане, patrols, vendors)

### Локации (40+):
- **Main areas:** 3 (Центр, Промзона, Подземелья)
- **Sub-locations:** 30+ (ключевые места в каждой области)
- **Secret areas:** 10+ (скрытые локации)

### Предметы (95+):
- **Key items:** 20 (квестовые предметы)
- **Consumables:** 15 (medicine, batteries)
- **Tools:** 10 (hacking tools, weapons)
- **Collectibles:** 50 (Memory Fragments)

### Достижения (100+):
- **Story:** 20 (сюжетные достижения)
- **Gameplay:** 30 (игровые достижения)
- **Challenge:** 30 (испытания)
- **Secret:** 20 (скрытые достижения)

---

## 🎨 ВИЗУАЛЬНЫЙ СТИЛЬ

### Цветовая палитра:
- **МОНОЛИТ режим:** #4a90e2 (синий), #ffffff (белый), #cccccc (серый)
- **Реальность:** #0a0a0a (тёмный), #e94560 (красный), #ffd700 (золотой)
- **Акценты:** #4ade80 (зелёный), #ef4444 (красный)

### Эффекты:
- **Glitch** — при переключении realities
- **Scanlines** — CRT monitor эффект
- **Noise** — помехи
- **Vignette** — затемнение краёв
- **Particles** — для hack, combat, transitions

---

## 🔊 ЗВУКОВОЙ ДИЗАЙН

### Музыка (Web Audio API):
- **Exploration:** Ambient electronic (разные для каждой локации)
- **Stealth:** Low tempo, tension building
- **Combat:** Industrial, aggressive
- **Dialogue:** Minimal, emotional
- **Boss fights:** Epic, orchestral + electronic

### SFX (Web Audio API):
- **UI:** Digital blips, terminal sounds
- **Hacking:** Data streams, success/fail tones
- **Stealth:** Footsteps (surface-dependent), breathing
- **Combat:** Neuro-disruptor, impacts
- **Environment:** Ambient sounds (city, underground)

---

## 💻 ТЕХНИЧЕСКИЕ ТРЕБОВАНИЯ

### Обязательные:
- **Vanilla JavaScript** (ES6+, без фреймворков)
- **Canvas API** для рендеринга (2D top-down)
- **Web Audio API** для звуков
- **LocalStorage** для сохранений
- **Responsive** (desktop + mobile)
- **60 FPS** target
- **< 50MB** total size (с учётом контента)

### Опциональные:
- **WebGL** для эффектов
- **Service Worker** для offline
- **IndexedDB** для больших данных

---

## 🎯 ПРИОРИТЕТЫ РАЗРАБОТКИ

### Phase 1: Core Engine (неделя 1-2)
- [ ] Canvas renderer (60 FPS)
- [ ] Player movement (WASD + touch)
- [ ] Tile-based world (3 локации)
- [ ] Basic UI (terminal aesthetic)
- [ ] Save/load system

### Phase 2: Gameplay Systems (неделя 3-5)
- [ ] Dialogue system (branching, choices)
- [ ] Quest system (main + side quests)
- [ ] Inventory (items, tools, collectibles)
- [ ] Skill tree (3 ветки, 45 перков)
- [ ] Achievement system (100+ achievements)

### Phase 3: Mechanics (неделя 6-8)
- [ ] Stealth (vision cones, detection, shadows)
- [ ] Hacking (mini-games, progression)
- [ ] Dual Reality (переключение, влияние)
- [ ] Consequence Engine (choices → consequences)
- [ ] Combat (neuro-disruptor, stealth takedowns)

### Phase 4: Content (неделя 9-12)
- [ ] 15 main quests (все диалоги, choices)
- [ ] 35+ side quests (character, resistance, citizen, ATLAS)
- [ ] 75+ characters (dialogue trees, trust system)
- [ ] 40+ locations (secrets, collectibles)
- [ ] 50 Memory Fragments (lore, rewards)

### Phase 5: Replayability (неделя 13-14)
- [ ] 5 endings (different choices → different endings)
- [ ] New Game+ (unlockables, new dialogue options)
- [ ] Daily challenges (replayable content)
- [ ] Leaderboards (competition)
- [ ] Secret content (easter eggs, hidden areas)

### Phase 6: Polish (неделя 15-16)
- [ ] Sound design (music, SFX)
- [ ] Visual effects (glitch, particles, transitions)
- [ ] UI/UX polish (smooth, intuitive)
- [ ] Performance optimization (60 FPS)
- [ ] Bug fixing (testing)

---

## ✅ ФИНАЛЬНЫЙ ЧЕКЛИСТ

### Контент:
- [ ] 50+ миссий (15 main + 35+ side)
- [ ] 75+ персонажей с dialogue trees
- [ ] 40+ локаций с секретами
- [ ] 95+ предметов с rewards
- [ ] 100+ достижений
- [ ] 5 концовок + секретные

### Механики:
- [ ] Dual Reality работает
- [ ] Stealth работает
- [ ] Hacking работает
- [ ] Dialogue system работает
- [ ] Skill tree работает
- [ ] Consequence Engine работает

### Качество:
- [ ] 60 FPS на desktop
- [ ] 30 FPS minimum на mobile
- [ ] No critical bugs
- [ ] Responsive design
- [ ] Sound design complete
- [ ] Visual effects polished

### Viral factors:
- [ ] Replayability (5 endings, New Game+)
- [ ] Social features (leaderboards, sharing)
- [ ] Daily challenges
- [ ] Achievements (100+)
- [ ] Secrets и easter eggs

---

## 🎯 ЦЕЛЬ

Создай **ВАУ-игру** которая:
- ✅ Имеет масштаб AAA игры (50+ миссий, 100+ достижений)
- ✅ Захватывает atmosphere cyberpunk
- ✅ Рассказывает emotional story
- ✅ Даёт replayability (5 endings, New Game+)
- ✅ Имеет viral mechanics (social, leaderboards)
- ✅ Работает в браузере
- ✅ Вызывает желание играть снова и снова

---

## 📝 ФОРМАТ ОТВЕТА

Для каждого файла:
1. **Полный код** (не фрагменты)
2. **Комментарии** на русском
3. **Production-ready** качество
4. **Optimized** для производительности

**Начни с:**
1. `README.md` — overview проекта
2. `index.html` + `css/style.css` — главное меню
3. `game.html` + core `js/` файлы — игровой движок
4. `data/` файлы — контент (quests, dialogs, items)
5. Остальные файлы

---

## 🚀 ВАУ-ФАКТОРЫ

### Что делает игру ТОПОВОЙ:
1. **Massive content** — 50+ миссий, 100+ достижений
2. **Deep systems** — skill tree, progression, replayability
3. **Emotional story** — захватывающий сюжет с choices
4. **Memorable characters** — персонажи которых помнишь
5. **Replayability** — 5 endings, New Game+, secrets
6. **Social features** — leaderboards, daily challenges
7. **Polish** — качественная реализация
8. **Unique identity** — terminal aesthetic, cyberpunk

---

**Создай шедевр уровня топовой AAA студии!** 🎮✨

*"МОНОЛИТ ЗАБОТИТСЯ. МОНОЛИТ УПРАВЛЯЕТ. МОНОЛИТ СЛЕДИТ."*

---

**P.S.** У тебя есть ВСЯ документация:
- `docs/STORY.md` — сюжет
- `docs/CHARACTERS.md` — персонажи
- `docs/WORLD.md` — мир
- `docs/REFERENCES.md` — референсы
- `docs/EXPANDED_GAME_DESIGN.md` — расширенный дизайн
- `docs/SIDE_QUESTS_DETAILED.md` — детальные сайдквесты

**Используй ВСЁ!** 📚✨
