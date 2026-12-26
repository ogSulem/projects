# ✅ ЧЕКЛИСТ ДЛЯ ASTRA 6.3 — START OF END

## 🎯 ГЛАВНАЯ ЦЕЛЬ
Создать **playable demo Act 1** (2-3 часа геймплея) которая работает в браузере.

---

## 📦 ОБЯЗАТЕЛЬНЫЕ ФАЙЛЫ

### Core (100% must have)
- [ ] `index.html` — главное меню с терминалом загрузки
- [ ] `game.html` — игровой экран
- [ ] `css/style.css` — все стили (terminal aesthetic)
- [ ] `js/engine.js` — Canvas рендеринг, game loop
- [ ] `js/player.js` — движение игрока, статы
- [ ] `js/world.js` — тайловая карта, 3 локации
- [ ] `js/input.js` — keyboard + touch управление
- [ ] `README.md` — документация

### Gameplay Systems (100% must have)
- [ ] `js/dialogue.js` — диалоговая система с choices
- [ ] `js/quest.js` — квестовая система (5 миссий)
- [ ] `js/inventory.js` — инвентарь (items, tools)
- [ ] `js/save.js` — LocalStorage сохранения
- [ ] `js/hacking.js` — мини-игры взлома
- [ ] `js/stealth.js` — патрули, detection

### Content (100% must have)
- [ ] `data/dialogs.json` — минимум 10 диалогов
- [ ] `data/quests.json` — 5 миссий Act 1
- [ ] `data/items.json` — минимум 15 предметов
- [ ] `data/levels.json` — 3 локации (Центр, Промзона, Подземелья)

### Audio (80% must have)
- [ ] `js/audio.js` — Web Audio API система
- [ ] Генерация ambient music
- [ ] UI sounds (clicks, blips)
- [ ] SFX (hacking, footsteps)

---

## 🎮 ОБЯЗАТЕЛЬНЫЕ МЕХАНИКИ

### Движение и мир
- [ ] Top-down 2D вид (Canvas)
- [ ] Tile-based (32x32 тайлы)
- [ ] WASD + стрелки движение
- [ ] Smooth camera follow
- [ ] Collision detection
- [ ] 3 playable локации

### Диалоги
- [ ] Ветвящиеся диалоги
- [ ] Минимум 2 варианта ответа
- [ ] Typing effect для текста
- [ ] Choices влияют на сюжет
- [ ] Minimum 10 диалогов

### Stealth
- [ ] Патрули с vision cones
- [ ] Detection по зрению
- [ ] Alert levels (3 уровня)
- [ ] Shadows/укрытия
- [ ] Takedown (non-lethal)

### Hacking
- [ ] Мини-игра: pattern matching
- [ ] Мини-игра: code breaking
- [ ] 3 уровня сложности
- [ ] Hack камеры, двери, терминалы
- [ ] Progression (tools upgrade)

### Dual Reality
- [ ] Переключение (R key)
- [ ] 2 визуальных режима (синий/красный)
- [ ] Glitch эффект при переключении
- [ ] Разные пути в каждой реальности

### Квесты
- [ ] 5 миссий Act 1
- [ ] Multiple solutions
- [ ] Quest log UI
- [ ] Objectives tracking
- [ ] Consequences for choices

### Инвентарь
- [ ] Grid-based (8x4)
- [ ] Drag & drop
- [ ] Use items
- [ ] Combine items (опционально)
- [ ] Key items для квестов

### Сохранения
- [ ] LocalStorage
- [ ] 3 слота
- [ ] Save/Load UI
- [ ] Автосохранение

---

## 🎨 ОБЯЗАТЕЛЬНЫЙ КОНТЕНТ

### Персонажи (NPC)
- [ ] **Азат** — протагонист (player)
- [ ] **Лейла** — мать (оптимизирована)
- [ ] **Айгуль** — сестра (16 лет)
- [ ] **Рустам** — отец (двойной агент)
- [ ] **АТЛАС** — rogue AI
- [ ] **Марат** — лидер сопротивления

### Миссии (5 штук)
- [ ] **Миссия 1:** Найти мать (dialogue + choice)
- [ ] **Миссия 2:** Найти АТЛАСА (stealth + dialogue)
- [ ] **Миссия 3:** Присоединиться к сопротивлению (hacking)
- [ ] **Миссия 4:** Проникнуть в Центр (stealth + hacking)
- [ ] **Миссия 5:** Финальный выбор (consequence)

### Локации (3 штуки)
- [ ] **Центральный район** — clean, blue/white, MONOLIT HQ
- [ ] **Промзона** — dark, red, resistance base
- [ ] **Подземелья** — pitch black, ATLAS node

### Предметы (минимум 15)
- [ ] 3 hacking tools (basic, advanced, master)
- [ ] 2 weapons (disruptor, EMP)
- [ ] 3 consumables (battery, medkit, food)
- [ ] 5 memory fragments (lore)
- [ ] 2 key items (MONOLIT data, resistance badge)

---

## 💻 ТЕХНИЧЕСКИЕ ТРЕБОВАНИЯ

### Производительность
- [ ] 60 FPS на desktop
- [ ] 30 FPS minimum на mobile
- [ ] < 16ms frame time
- [ ] No memory leaks

### Совместимость
- [ ] Chrome 90+
- [ ] Firefox 88+
- [ ] Safari 14+
- [ ] Mobile responsive

### Код
- [ ] Чистый vanilla JavaScript (ES6+)
- [ ] No external dependencies
- [ ] Комментарии на русском
- [ ] Модульная структура
- [ ] Error handling

### Размер
- [ ] < 10MB total
- [ ] Все assets inline или local
- [ ] No CDN dependencies

---

## 🎯 ВАУ-ЭЛЕМЕНТЫ (что делает игру незабываемой)

### Atmosphere
- [ ] Terminal aesthetic (как на сайте)
- [ ] Glitch эффекты
- [ ] Typing effect для диалогов
- [ ] Dynamic lighting
- [ ] Particle effects (опционально)

### Narrative
- [ ] Meta-narrative (игра "знает" что она игра)
- [ ] Console.log messages (пасхалки)
- [ ] Environmental storytelling
- [ ] Emotional moments
- [ ] Moral ambiguity

### Gameplay
- [ ] Choices have consequences
- [ ] Multiple solutions to problems
- [ ] Hidden secrets
- [ ] Dynamic music (меняется от действий)
- [ ] NPC memory (помнят прошлые взаимодействия)

---

## ✅ ФИНАЛЬНАЯ ПРОВЕРКА

### Игра запускается
- [ ] Открывается без ошибок
- [ ] Главное меню работает
- [ ] Терминал загрузки показывается
- [ ] Новая игра начинается

### Gameplay работает
- [ ] Движение плавное
- [ ] Диалоги отображаются
- [ ] Квесты отслеживаются
- [ ] Инвентарь открывается
- [ ] Сохранения работают

### Все 5 миссий проходятся
- [ ] Миссия 1: Найти мать ✅
- [ ] Миссия 2: Найти АТЛАСА ✅
- [ ] Миссия 3: Присоединиться к сопротивлению ✅
- [ ] Миссия 4: Проникнуть в Центр ✅
- [ ] Миссия 5: Финальный выбор ✅

### Choices имеют последствия
- [ ] Минимум 3 значимых выбора
- [ ] Каждый выбор влияет на сюжет
- [ ] Разные концовки (минимум 2)

### Mobile-friendly
- [ ] Touch controls работают
- [ ] UI адаптивный
- [ ] Performance OK на mobile

### Code quality
- [ ] Нет console errors
- [ ] Нет memory leaks
- [ ] Код чистый
- [ ] Документация полная

---

## 🚀 ПРИОРИТЕТЫ

### Priority 1 (CRITICAL — без этого игра не работает)
1. Canvas renderer работает
2. Игрок двигается
3. Диалоги работают
4. Квесты отслеживаются
5. Сохранения работают

### Priority 2 (IMPORTANT — gameplay неполный без этого)
6. Stealth механики
7. Hacking мини-игры
8. Dual Reality переключение
9. Инвентарь
10. Audio система

### Priority 3 (NICE TO HAVE — делает игру лучше)
11. Dynamic music
12. Particle effects
13. Hidden secrets
14. NPC memory
15. Meta-narrative элементы

---

## 📝 ФОРМАТ ОТВЕТА

Для каждого файла:
1. **Полный код** (не фрагменты)
2. **Комментарии** на русском
3. **Тестирование** — убедиться что работает

Начни с:
1. `README.md`
2. `index.html` + `css/style.css`
3. `game.html` + core `js/` файлы
4. `data/` файлы
5. Остальные `js/` файлы

---

## ⏱️ ОЦЕНКА ВРЕМЕНИ

- **Core Engine:** 2 недели
- **Gameplay Systems:** 3 недели
- **Content:** 4 недели
- **Polish:** 2 недели
- **Testing:** 1 неделя

**Total:** 12 недель (3 месяца)

---

## 🎯 КРИТЕРИИ УСПЕХА

Игра считается **завершённой** если:
- ✅ Playable от начала до конца Act 1
- ✅ Все 5 миссий проходятся
- ✅ Минимум 3 choice с последствиями
- ✅ 60 FPS на desktop
- ✅ Mobile-friendly
- ✅ No critical bugs
- ✅ Emotional impact (player cares)

---

## 🔥 ФИНАЛЬНАЯ ЦЕЛЬ

Создать **ВАУ-игру** которая:
- Захватывает атмосферу cyberpunk
- Даёт игроку значимые выборы
- Заставляет сопереживать персонажам
- Вызывает желание играть дальше
- Работает в браузере без установки

---

**Удачи, Astra! Создай шедевр.** 🎮✨

*"МОНОЛИТ ЗАБОТИТСЯ. МОНОЛИТ УПРАВЛЯЕТ. МОНОЛИТ СЛЕДИТ."*
