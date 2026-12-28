# 🚀 ФИНАЛЬНЫЙ МЕГА-ПРОМПТ ДЛЯ ASTRA 6.3 — START OF END

## ⚠️ ВАЖНО: У НАС ЕСТЬ ВСЁ!

Перед началом работы, **изучи ВСЕ файлы проекта**:

---

## 📦 ЧТО У НАС ЕСТЬ

### 📁 Структура проекта
```
projects/
├── assets/                          # 40 PNG + 24 MP3
│   ├── azat_character.png          # Персонажи
│   ├── kazan_2033_keyart.png       # Локации
│   ├── dossier_azat_passport.png   # Документы
│   ├── broadcast_v2_intro.mp3      # Аудио
│   └── ... (ещё 60+ файлов)
│
├── projects/project-2-start-of-end/ # 28 MD файлов, 41MB документации
│   ├── STORY.md                     # ПОЛНЫЙ СЮЖЕТ
│   ├── CHARACTERS.md                # Персонажи
│   ├── CHARACTERS_FULL.md           # Полные персонажи (детально)
│   ├── WORLD.md                     # Мир и локации
│   ├── MECHANICS.md                 # Основные механики
│   ├── MECHANICS_UNIQUE.md          # Уникальные механики
│   ├── EMOTIONAL_SCENES.md          # Эмоциональные сцены
│   ├── EFFECTS_ANIMATIONS.md        # Эффекты и анимации
│   ├── SOUND_DESIGN.md              # Звуковой дизайн
│   ├── PREHISTORY.md                # Предыстория (2025-2033)
│   ├── PITCH_DECK.md                # Pitch deck для презентации
│   ├── GAME_DESIGN_DOCUMENT.md      # Полный GDD
│   ├── IMMERSIVE_SIM.md             # Immersive sim элементы
│   ├── LANGUAGE_CULTURE.md          # Язык и культура (татарский)
│   ├── ORWELL_1984.md               # Вдохновение 1984
│   ├── ROBOTS_HUMANITY.md           # Философия роботов
│   ├── ROBOT_PHILOSOPHY.md          # Философия ИИ
│   ├── SECURITY_LEGAL.md            # Юридическая безопасность
│   ├── SOUND_REFERENCES.md          # Референсы звуков
│   ├── REFERENCES.md                # Общие референсы
│   ├── ART_ASSETS.md                # Описание артов
│   ├── CONCEPT.md                   # Концепт
│   ├── MARKETING_PLAN.md            # Маркетинг план
│   └── ... (ещё 5+ файлов)
│
├── index.html                       # Основной сайт (122KB)
├── GAME_DESIGN_DOCUMENT.md          # GDD (короткая версия)
├── ASTRA_PROMPT_WITH_ASSETS.md      # Промпт с ассетами
└── ... (другие MD файлы)
```

---

## 🎯 ЗАДАЧА ДЛЯ ASTRA 6.3

Создай **полноценную браузерную игру START OF END** используя:

### 1. ВСЕ СУЩЕСТВУЮЩИЕ АССЕТЫ
- **40 PNG изображений** → спрайты, фоны, UI
- **24 MP3 аудио** → музыка, голоса, SFX
- **Не генерируй новые ассеты!**

### 2. ВСЮ ДОКУМЕНТАЦИЮ
- **28 MD файлов** → сюжет, персонажи, механики
- **Читай и используй** информацию из документов
- **Следуй лору** из STORY.md, WORLD.md, PREHISTORY.md

### 3. СУЩЕСТВУЮЩИЙ САЙТ
- **index.html** → визуальный стиль (terminal aesthetic)
- **Используй тот же стиль** для игры

---

## 📚 ЧТО ИЗУЧИТЬ ПЕРЕД НАЧАЛОМ

### Приоритет 1: Сюжет и персонажи
1. **`projects/project-2-start-of-end/STORY.md`** — полный сюжет
2. **`projects/project-2-start-of-end/CHARACTERS_FULL.md`** — все персонажи
3. **`projects/project-2-start-of-end/PREHISTORY.md`** — предыстория (2025-2033)

### Приоритет 2: Механики
4. **`projects/project-2-start-of-end/MECHANICS.md`** — основные механики
5. **`projects/project-2-start-of-end/MECHANICS_UNIQUE.md`** — уникальные механики
6. **`projects/project-2-start-of-end/EMOTIONAL_SCENES.md`** — эмоциональные сцены

### Приоритет 3: Мир и атмосфера
7. **`projects/project-2-start-of-end/WORLD.md`** — мир и локации
8. **`projects/project-2-start-of-end/SOUND_DESIGN.md`** — звуковой дизайн
9. **`projects/project-2-start-of-end/EFFECTS_ANIMATIONS.md`** — эффекты

### Приоритет 4: Визуальный стиль
10. **`projects/project-2-start-of-end/ART_ASSETS.md`** — описание артов
11. **`index.html`** — визуальный стиль сайта

---

## 🎮 ЧТО СОЗДАТЬ

### Структура игры
```
start-of-end-game/
├── index.html              # Главное меню (terminal aesthetic)
├── game.html               # Игровой экран
├── css/
│   └── style.css          # Стили (как на сайте)
├── js/
│   ├── engine.js          # Canvas движок
│   ├── player.js          # Игрок (Азат)
│   ├── world.js           # Мир (3 локации)
│   ├── npc.js             # NPC (используй PNG из assets/)
│   ├── dialogue.js        # Диалоги (из STORY.md)
│   ├── hacking.js         # Мини-игры взлома
│   ├── stealth.js         # Stealth механики
│   ├── inventory.js       # Инвентарь (используй dossier PNG)
│   ├── quest.js           # Квесты (из STORY.md)
│   ├── save.js            # Сохранения
│   ├── audio.js           # Звук (используй MP3 из assets/)
│   └── input.js           # Управление
├── data/
│   ├── dialogs.json       # Диалоги (из CHARACTERS_FULL.md)
│   ├── quests.json        # Квесты (из STORY.md)
│   ├── items.json         # Предметы (из MECHANICS.md)
│   └── levels.json        # Уровни (из WORLD.md)
└── assets/                # ⚠️ УЖЕ СУЩЕСТВУЕТ (скопируй)
    ├── *.png              # 40 изображений
    └── *.mp3              # 24 аудио файла
```

---

## 🎯 ПРИОРИТЕТЫ РАЗРАБОТКИ

### Phase 1: Core (неделя 1)
- [ ] Canvas renderer работает
- [ ] Игрок двигается (WASD)
- [ ] 3 локации загружаются (используй PNG из assets/)
- [ ] Базовый UI (terminal aesthetic)

### Phase 2: Gameplay (неделя 2-3)
- [ ] Диалоги работают (из STORY.md)
- [ ] Квесты отслеживаются (5 миссий Act 1)
- [ ] Инвентарь (используй dossier PNG)
- [ ] Сохранения (LocalStorage)

### Phase 3: Mechanics (неделя 4-5)
- [ ] Stealth (патрули, detection)
- [ ] Hacking (мини-игры)
- [ ] Dual Reality (переключение)
- [ ] Consequence Engine (choices)

### Phase 4: Audio & Polish (неделя 6)
- [ ] Звук (используй MP3 из assets/)
- [ ] Эффекты (из EFFECTS_ANIMATIONS.md)
- [ ] UI/UX polish
- [ ] Testing

---

## 📋 ОБЯЗАТЕЛЬНЫЕ ЭЛЕМЕНТЫ

### Из STORY.md (сюжет):
- [ ] Пролог 2029 (флешбэк)
- [ ] Act 1: 5 миссий в 2033
- [ ] 5 концовок (или минимум 2 для Act 1)
- [ ] Все ключевые события из сюжета

### Из CHARACTERS_FULL.md (персонажи):
- [ ] Азат (игрок) — `assets/azat_character.png`
- [ ] Лейла (мать) — `assets/elena_mother.png`
- [ ] Айгуль (сестра)
- [ ] Рустам (отец)
- [ ] АТЛАС — `assets/atlas_robot.png`
- [ ] Марат (лидер сопротивления)

### Из WORLD.md (локации):
- [ ] Центральный район — `assets/location_kremlin_2033.png`
- [ ] Промзона — `assets/gallery_resistance_hideout.png`
- [ ] Подземелья — `assets/location_underground_base.png`

### Из MECHANICS.md (механики):
- [ ] Dual Reality (переключение)
- [ ] Consequence Engine (choices)
- [ ] Stealth (патрули)
- [ ] Hacking (мини-игры)
- [ ] Memory Fragments (сбор)

### Из SOUND_DESIGN.md (аудио):
- [ ] Фоновая музыка — `assets/broadcast_v2_*.mp3`
- [ ] Голоса — `assets/azat_quote_*.mp3`, `assets/atlas_quote.mp3`
- [ ] SFX — `assets/mechanic_*.mp3`

---

## 💻 ТЕХНИЧЕСКИЕ ТРЕБОВАНИЯ

### Обязательные:
- **Vanilla JavaScript** (ES6+, без фреймворков)
- **Canvas API** для рендеринга
- **Web Audio API** для звуков
- **LocalStorage** для сохранений
- **Responsive** (desktop + mobile)
- **60 FPS** target
- **< 10MB** total size (не считая assets)

### Опциональные:
- WebGL для эффектов
- Service Worker для offline
- PWA возможности

---

## 🎨 ВИЗУАЛЬНЫЙ СТИЛЬ

**Следуй стилю из `index.html`:**
- Terminal aesthetic
- Цвета: #4a90e2 (синий), #e94560 (красный), #ffd700 (золотой)
- Шрифты: Orbitron (заголовки), JetBrains Mono (текст)
- Glitch эффекты
- Минималистичный UI

---

## ✅ ФИНАЛЬНЫЙ ЧЕКЛИСТ

### Игра работает:
- [ ] Запускается без ошибок
- [ ] 60 FPS на desktop
- [ ] Mobile-friendly
- [ ] Все 5 миссий Act 1 проходятся

### Контент:
- [ ] Все персонажи из PNG
- [ ] Все локации из PNG
- [ ] Все звуки из MP3
- [ ] Сюжет из STORY.md
- [ ] Диалоги из CHARACTERS_FULL.md

### Механики:
- [ ] Dual Reality работает
- [ ] Choices имеют последствия
- [ ] Stealth работает
- [ ] Hacking работает
- [ ] Сохранения работают

### Полировка:
- [ ] Effects из EFFECTS_ANIMATIONS.md
- [ ] Sound из SOUND_DESIGN.md
- [ ] UI в terminal aesthetic
- [ ] Нет багов

---

## 🚀 ФОРМАТ ОТВЕТА

Для каждого файла:
1. **Полный код** (не фрагменты)
2. **Используй существующие ассеты** из `assets/`
3. **Следуй документации** из MD файлов
4. **Комментарии** на русском

**Начни с:**
1. Чтения всех MD файлов (особенно STORY.md, CHARACTERS_FULL.md)
2. Создания `README.md` со списком используемых файлов
3. Создания `js/audio.js` (загрузка MP3)
4. Создания `js/world.js` (загрузка PNG)
5. Создания остальных файлов

---

## ⚠️ КРИТИЧЕСКИ ВАЖНО

1. **ЧИТАЙ ДОКУМЕНТАЦИЮ** — все ответы в MD файлах
2. **ИСПОЛЬЗУЙ АССЕТЫ** — не генерируй новые
3. **СЛЕДУЙ СТИЛЮ** — terminal aesthetic из index.html
4. **СОБЛЮДАЙ ЛОР** — из STORY.md, WORLD.md, PREHISTORY.md
5. **ТЕСТИРУЙ** — после каждой итерации

---

## 🎯 ЦЕЛЬ

Создать **ВАУ-игру** которая:
- ✅ Использует все 40 PNG + 24 MP3
- ✅ Следует сюжету из STORY.md
- ✅ Включает всех персонажей из CHARACTERS_FULL.md
- ✅ Реализует механики из MECHANICS.md
- ✅ Работает в браузере
- ✅ Вызывает эмоции (из EMOTIONAL_SCENES.md)

---

**Удачи, Astra! У тебя есть ВСЁ для создания шедевра!** 🎮✨

*"МОНОЛИТ ЗАБОТИТСЯ. МОНОЛИТ УПРАВЛЯЕТ. МОНОЛИТ СЛЕДИТ."*

---

**P.S.** Если нужны дополнительные детали — читай MD файлы. Все ответы там!
