# 🎮 ОБНОВЛЁННЫЙ ПРОМПТ ДЛЯ ASTRA 6.3 — START OF END (С СУЩЕСТВУЮЩИМИ АССЕТАМИ)

---

## ⚠️ ВАЖНО: У НАС УЖЕ ЕСТЬ АССЕТЫ!

Перед генерацией игры, **изучи существующие ассеты** в папке `assets/`:

### 📸 Изображения (40 файлов)
**Персонажи:**
- `azat_character.png` — Азат Галиев (протагонист)
- `alsu_character.png` — Алсу (персонаж)
- `elena_mother.png` — Елена (мать)
- `atlas_robot.png` — АТЛАС (робот/ИИ)

**Локации:**
- `kazan_2033_keyart.png` — Казань 2033 (главный арт)
- `location_kremlin_2033.png` — Кремль 2033
- `location_underground_base.png` — Подпольная база
- `gallery_monolit_tower.png` — Башня МОНОЛИТА
- `gallery_optimization_center.png` — Центр оптимизации
- `gallery_resistance_hideout.png` — Убежище сопротивления
- `gallery_digital_flow.png` — Цифровой поток

**Документы (Dossier):**
- `dossier_azat_passport.png` — Паспорт Азата
- `dossier_alsu_passport.png` — Паспорт Алсу
- `dossier_elena_passport.png` — Паспорт Елены
- `dossier_timur_passport.png` — Паспорт Тимура
- `dossier_atlas_cctv.png` — CCTV АТЛАСА
- `dossier_lyaysan_cctv.png` — CCTV Ляйсан

**Сцены:**
- `atlas_sacrifice.png` — Жертва АТЛАСА
- `emotional_moment.png` — Эмоциональный момент
- `teaser_frame1_kazan.png` — Кадр 1: Казань
- `teaser_frame2_hijack.png` — Кадр 2: Перехват
- `teaser_frame3_tracking.png` — Кадр 3: Отслеживание
- `teaser_frame4_kazan_map.png` — Карта Казани

**Timeline:**
- `timeline_2027_collapse.png` — Великий Сбой 2027

**Другое:**
- `digital_flow.png` — Цифровой поток
- `favicon_echpochmak.png` — Фавикон (эчпочмак)

### 🔊 Аудио (24 файла)
**Broadcast (тизер):**
- `broadcast_v2_intro.mp3` — Вступление (МОНОЛИТ новости)
- `broadcast_v2_hijack.mp3` — Перехват (Азат)
- `broadcast_v2_track.mp3` — Отслеживание (МОНОЛИТ)
- `broadcast_v3_intro.mp3` — v3 вступление
- `broadcast_v3_hijack.mp3` — v3 перехват
- `broadcast_v3_track.mp3` — v3 отслеживание

**Персонажи:**
- `azat_quote_azatlyk.mp3` — Азат: "Азатлык!"
- `azat_interrupt.mp3` — Азат прерывает
- `azat_interrupt_v2.mp3` — Азат прерывает v2
- `atlas_quote.mp3` — Цитата АТЛАСА

**Другое:**
- `monolit_propaganda.mp3` — Пропаганда МОНОЛИТА
- `scene_mother_forgets.mp3` — Мать забывает
- `scene_father_fights.mp3` — Отец борется

**Механики:**
- `mechanic_memory.mp3` — Система памяти
- `mechanic_dual_reality.mp3` — Двойная реальность

---

## 🎯 ЗАДАЧА ДЛЯ ASTRA 6.3

Создай игру **START OF END** используя **СУЩЕСТВУЮЩИЕ АССЕТЫ** из папки `assets/`.

### Приоритеты:
1. **Используй существующие изображения** как спрайты и фоны
2. **Используй существующее аудио** как музыку и SFX
3. **Не генерируй новые ассеты** — работай с тем что есть
4. **Адаптируй код** под готовые изображения

---

## 📁 СТРУКТУРА ПРОЕКТА (С УЧЁТОМ АССЕТОВ)

```
start-of-end/
├── index.html              # Главное меню
├── game.html               # Игровой экран
├── css/
│   └── style.css          # Стили
├── js/
│   ├── engine.js          # Движок
│   ├── player.js          # Игрок
│   ├── world.js           # Мир
│   ├── npc.js             # NPC
│   ├── dialogue.js        # Диалоги
│   ├── hacking.js         # Взлом
│   ├── stealth.js         # Stealth
│   ├── inventory.js       # Инвентарь
│   ├── quest.js           # Квесты
│   ├── save.js            # Сохранения
│   ├── audio.js           # Звук (использует MP3 из assets/)
│   └── input.js           # Управление
├── data/
│   ├── dialogs.json       # Диалоги
│   ├── quests.json        # Квесты
│   ├── items.json         # Предметы
│   └── levels.json        # Уровни
├── assets/                 # ⚠️ УЖЕ СУЩЕСТВУЕТ!
│   ├── *.png              # 40 изображений (ИСПОЛЬЗУЙ ИХ!)
│   └── *.mp3              # 24 аудио файла (ИСПОЛЬЗУЙ ИХ!)
└── README.md
```

---

## 🎨 ИСПОЛЬЗОВАНИЕ СУЩЕСТВУЮЩИХ АССЕТОВ

### Для персонажей (NPC sprites):
```javascript
// Азат (игрок)
const azatSprite = new Image();
azatSprite.src = 'assets/azat_character.png';

// Алсу (NPC)
const alsuSprite = new Image();
alsuSprite.src = 'assets/alsu_character.png';

// Елена (мать)
const elenaSprite = new Image();
elenaSprite.src = 'assets/elena_mother.png';

// АТЛАС (робот)
const atlasSprite = new Image();
atlasSprite.src = 'assets/atlas_robot.png';
```

### Для локаций (backgrounds):
```javascript
// Казань 2033 (главный фон)
const kazanBg = new Image();
kazanBg.src = 'assets/kazan_2033_keyart.png';

// Кремль 2033
const kremlinBg = new Image();
kremlinBg.src = 'assets/location_kremlin_2033.png';

// Подпольная база
const undergroundBg = new Image();
undergroundBg.src = 'assets/location_underground_base.png';

// Башня МОНОЛИТА
const monolitTowerBg = new Image();
monolitTowerBg.src = 'assets/gallery_monolit_tower.png';
```

### для аудио:
```javascript
// Фоновая музыка
const bgMusic = new Audio('assets/broadcast_v2_intro.mp3');

// Звуки персонажей
const azatVoice = new Audio('assets/azat_quote_azatlyk.mp3');
const atlasVoice = new Audio('assets/atlas_quote.mp3');

// SFX
const memorySound = new Audio('assets/mechanic_memory.mp3');
const dualRealitySound = new Audio('assets/mechanic_dual_reality.mp3');
```

### Для UI (документы, паспорта):
```javascript
// Паспорт Азата (в инвентаре)
const azatPassport = new Image();
azatPassport.src = 'assets/dossier_azat_passport.png';

// CCTV кадры (в квестах)
const atlasCCTV = new Image();
atlasCCTV.src = 'assets/dossier_atlas_cctv.png';
```

---

## 🎮 МЕХАНИКИ С ИСПОЛЬЗОВАНИЕМ АССЕТОВ

### Dual Reality System:
```javascript
// Оптимизированный мир (синий)
const optimizedWorld = new Image();
optimizedWorld.src = 'assets/gallery_digital_flow.png';

// Реальный мир (тёмный)
const realWorld = new Image();
realWorld.src = 'assets/kazan_2033_keyart.png';

// Переключение с glitch эффектом
function switchReality() {
    // Используем teaser frames для glitch эффекта
    const glitchFrames = [
        'assets/teaser_frame1_kazan.png',
        'assets/teaser_frame2_hijack.png',
        'assets/teaser_frame3_tracking.png'
    ];
    // ... анимация переключения
}
```

### Квестовые сцены:
```javascript
// Сцена: Мать забывает
const motherForgetsScene = new Image();
motherForgetsScene.src = 'assets/scene_mother_forgets.png';

// Сцена: Отец борется
const fatherFightsScene = new Image();
fatherFightsScene.src = 'assets/scene_father_fights.png';

// Сцена: Жертва АТЛАСА
const atlasSacrificeScene = new Image();
atlasSacrificeScene.src = 'assets/atlas_sacrifice.png';
```

### Timeline события:
```javascript
// Великий Сбой 2027
const collapseEvent = new Image();
collapseEvent.src = 'assets/timeline_2027_collapse.png';
```

---

## 🔊 АУДИО СИСТЕМА

### Фоновая музыка (из MP3):
```javascript
const audioSystem = {
    bgm: {
        intro: new Audio('assets/broadcast_v2_intro.mp3'),
        hijack: new Audio('assets/broadcast_v2_hijack.mp3'),
        track: new Audio('assets/broadcast_v2_track.mp3')
    },
    voices: {
        azat: new Audio('assets/azat_quote_azatlyk.mp3'),
        atlas: new Audio('assets/atlas_quote.mp3')
    },
    sfx: {
        memory: new Audio('assets/mechanic_memory.mp3'),
        dualReality: new Audio('assets/mechanic_dual_reality.mp3')
    }
};
```

### Динамическая музыка:
```javascript
// Меняем музыку в зависимости от ситуации
function updateMusic(gameState) {
    if (gameState === 'stealth') {
        playAudio('assets/broadcast_v2_track.mp3');
    } else if (gameState === 'combat') {
        playAudio('assets/broadcast_v2_hijack.mp3');
    } else {
        playAudio('assets/broadcast_v2_intro.mp3');
    }
}
```

---

## ✅ ЧЕКЛИСТ ИСПОЛЬЗОВАНИЯ АССЕТОВ

### Изображения (40 файлов):
- [ ] Все персонажи загружены как спрайты
- [ ] Все локации использованы как фоны
- [ ] Все документы (dossier) в инвентаре
- [ ] Все сцены (scene) в катсценах
- [ ] Все timeline арты в хронологии
- [ ] Teaser frames для glitch эффектов

### Аудио (24 файла):
- [ ] Все broadcast MP3 как фоновая музыка
- [ ] Все voice MP3 для диалогов
- [ ] Все SFX MP3 для механик
- [ ] Динамическое переключение музыки

---

## 🎯 ПРИОРИТЕТЫ

### Priority 1: Используй ВСЕ существующие ассеты
- Не генерируй новые изображения
- Не генерируй новые звуки
- Работай с тем что есть

### Priority 2: Адаптируй код под ассеты
- Размеры изображений → размеры спрайтов
- Длительность аудио → тайминги
- Стили изображений → визуальный стиль игры

### Priority 3: Создай игру вокруг ассетов
- Персонажи из PNG → NPC в игре
- Локации из PNG → уровни
- Аудио из MP3 → саундтрек

---

## 🚀 ФОРМАТ ОТВЕТА

Для каждого файла:
1. **Полный код** (не фрагменты)
2. **Используй существующие ассеты** из `assets/`
3. **Комментарии** на русском
4. **Ссылки на ассеты** в коде

**Начни с:**
1. `README.md` — список всех используемых ассетов
2. `js/audio.js` — система загрузки MP3
3. `js/world.js` — загрузка фонов из PNG
4. `js/npc.js` — спрайты персонажей из PNG
5. Остальные файлы

---

## ⚠️ ВАЖНО

**НЕ СОЗДАВАЙ НОВЫЕ АССЕТЫ!**

У нас уже есть:
- 40 изображений (PNG)
- 24 аудио файла (MP3)

**Используй их все!**

Если чего-то не хватает — используй placeholder (цветные квадраты) но НЕ генерируй новые ассеты.

---

**Удачи, Astra! Создай игру используя готовые ассеты!** 🎮✨
