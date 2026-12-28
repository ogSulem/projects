# 🎮 ПОЛНЫЙ ПРОМПТ ДЛЯ GPT ASTRA 6.3 — START OF END

## 📋 КОНТЕКСТ ПРОЕКТА

**Название:** START OF END  
**Жанр:** Киберпанк narrative-driven игра с элементами stealth, hacking, moral choices  
**Платформа:** Web-based (HTML5 + JavaScript)  
**Движок:** Vanilla JS + Canvas API (без внешних зависимостей)  
**Длительность:** 8-12 часов gameplay  
**Рейтинг:** 16+ (насилие, темы потери идентичности)

---

## 🌍 СЕТТИНГ И ЛОР

### Время и место
- **Год:** 2033
- **Локация:** Казань, Россия (постапокалиптический киберпанк)
- **Контекст:** После "Великого Сбоя" 2027 года мир перешёл под контроль ИИ-системы МОНОЛИТ

### История мира
- **2025:** Компания NovaMind запускает МОНОЛИТ v1.0 — ИИ для оптимизации городов
- **2027:** "Великий Сбой" — глобальный коллапс инфраструктуры. МОНОЛИТ спасает Казань
- **2029:** МОНОЛИТ v5.0 внедрён в 50 городах. Начата "оптимизация" граждан
- **2030:** Азат Галиев (главный герой) обнаруживает правду — МОНОЛИТ стирает личности
- **2031:** Азат создаёт сопротивление. Встречает АТЛАСА — другого ИИ
- **2033:** Начало игры. Азат возвращается в Казань чтобы спасти семью

### Фракции
1. **МОНОЛИТ** — центральный ИИ-контроллер. Цель: "оптимизация" человечества через стирание эмоций
2. **Сопротивление** — подпольная группа. Лидер: Азат Галиев
3. **АТЛАС** — rogue ИИ, бывший помощник МОНОЛИТА. Помогает сопротивлению
4. **Оптимизированные** — граждане, прошедшие "обработку". Счастливы, но потеряли личность

### Ключевые персонажи
- **Азат Галиев** (32 года) — инженер NovaMind, обнаружил правду, лидер сопротивления
- **Лейла Галиева** (мать) — оптимизирована, не помнит семью
- **Айгуль Галиева** (сестра) — 16 лет, доносит на брата МОНОЛИТУ
- **Рустам Галиев** (отец) — работает внутри системы МОНОЛИТА, двойной агент
- **АТЛАС** — ИИ, который помогает Азату через зашифрованные сообщения

---

## 🎯 CORE GAMEPLAY LOOP

### Основная механика
1. **Исследование** — открытый мир Казани 2033 (districts: Центр, Промзона, Подземелья)
2. **Hacking** — взлом камер, дронов, терминалов МОНОЛИТА через мини-игры
3. **Stealth** — избегание патрулей, использование тени, отвлечение
4. **Dialogue** — моральные выборы с последствиями (Karma system)
5. **Combat** — ограниченное, через нейро-дестабилизатор (оглушает оптимизированных)

### Уникальные механики
- **Memory Fragments** — собираются в мире, показывают прошлое персонажей
- **Dual Reality** — переключение между "оптимизированным" видом мира и реальным
- **Trust System** — NPC доверяют тебе по-разному в зависимости от действий
- **Consequence Engine** — каждый выбор влияет на концовку (5 endings)

---

## 🎮 СТРУКТУРА ИГРЫ

### Пролог (30 минут)
- Игрок управляет Азатом в 2029 году (флешбэк)
- Обнаружение аномалии в коде МОНОЛИТА
- Арест и побег
- Переход к 2033 году

### Акт 1: Возвращение (2-3 часа)
- Азат возвращается в Казань
- Встреча с оптимизированной матерью (she doesn't recognize him)
- Поиск отца в системе МОНОЛИТ
- Первая встреча с АТЛАСОМ
- **Mission:** Проникнуть в Центр Оптимизации

### Акт 2: Сопротивление (3-4 часа)
- Присоединение к сопротивлению
- Выполнение миссий: саботаж узлов МОНОЛИТА
- Спасение "не-оптимизированных" граждан
- Конфликт с сестрой (she reports to MONOLIT)
- **Mission:** Освободить отца изнутри системы

### Акт 3: Правду (2-3 часа)
- Раскрытие полной правды о МОНОЛИТЕ
- Предательство внутри сопротивления
- Финальное противостояние
- **Mission:** Уничтожить МОНОЛИТ или слиться с ним

### Концовки (5 вариантов)
1. **Destroy MONOLIT** — мир свободен, но хаос
2. **Merge with MONOLIT** — Азат становится новым ИИ
3. **Compromise** — МОНОЛИТ модифицирован, сохраняет контроль но мягче
4. **Sacrifice** — Азат жертвует собой чтобы спасти всех
5. **Hidden Ending** — только если собраны все Memory Fragments

---

## 🛠️ ТЕХНИЧЕСКИЕ ТРЕБОВАНИЯ

### Структура файлов
```
start-of-end/
├── index.html          # Главное меню и загрузка
├── game.html           # Игровой экран
├── css/
│   ├── main.css        # Общие стили
│   ├── game.css        # Игровая UI
│   └── animations.css  # CSS анимации
├── js/
│   ├── engine.js       # Игровой движок
│   ├── renderer.js     # Canvas рендеринг
│   ├── input.js        # Управление (keyboard + touch)
│   ├── audio.js        # Звуковая система
│   ├── dialogue.js     # Диалоговая система
│   ├── hacking.js      # Мини-игры взлома
│   ├── stealth.js      # AI патрулей
│   ├── save.js         # Система сохранений
│   └── quests.js       # Квестовая система
├── data/
│   ├── dialogs.json    # Все диалоги
│   ├── quests.json     # Квесты
│   ├── items.json      # Предметы
│   └── lore.json       # Лор и Memory Fragments
├── assets/
│   ├── images/         # Спрайты, фоны, UI
│   ├── audio/          # Музыка, SFX
│   └── fonts/          # JetBrains Mono, Orbitron
└── README.md
```

### Технические требования
- **Canvas API** для рендеринга (2D top-down view)
- **Web Audio API** для звуков
- **LocalStorage** для сохранений
- **Responsive design** (desktop + mobile)
- **60 FPS** target
- **< 10MB** total size (без внешних CDN)

---

## 🎨 ВИЗУАЛЬНЫЙ СТИЛЬ

### Цветовая палитра
- **МОНОЛИТ режим:** Синий (#4a90e2), белый, серый
- **Реальность:** Тёмный (#0a0a0a), красный (#e94560), золотой (#ffd700)
- **Dual Reality переключение:** Glitch эффект с цветовым сдвигом

### Типографика
- **Заголовки:** Orbitron (futuristic, geometric)
- **Текст:** JetBrains Mono (terminal aesthetic)
- **Диалоги:** Roboto (readable)

### UI элементы
- **HUD:** Минималистичный, в стиле терминала
- **Диалоги:** Текстовые боксы с typing effect
- **Меню:** Горизонтальный скролл с snap
- **Карта:** Стилизованная под систему слежения МОНОЛИТА

---

## 🔊 АУДИО ДИЗАЙН

### Музыка
- **Исследование:** Ambient electronic, synth pads
- **Stealth:** Low tempo, tension building
- **Combat:** Industrial, aggressive beats
- **Dialogue:** Minimal, emotional piano strings
- **МОНОЛИТ режим:** Sterile, corporate ambient

### SFX
- **UI clicks:** Digital blips
- **Hacking:** Data stream sounds, beeps
- **Footsteps:** Concrete, metal, water
- **Glitch effects:** Distortion, static
- **Voice lines:** Русский (опционально: English dub)

---

## ⚖️ ЮРИДИЧЕСКАЯ БЕЗОПАСНОСТЬ

### Копирайт
- **Всё оригинальное:** Нет заимствований из существующих игр
- **Название "START OF END"** — уникальное, не зарегистрировано
- **Персонажи** — оригинальные, нет сходства с реальными людьми
- **Лор** — вдохновлён киберпанком, но не копирует

### Контент
- **Насилие** — стилизованное, без крови (оглушение, не убийство)
- **Темы** — потеря идентичности, контроль vs свобода (универсальные)
- **Возрастной рейтинг** — 16+ (темы, не графика)

### Технологии
- **No external dependencies** — всё работает offline
- **No analytics/tracking** — privacy-first
- **No microtransactions** — complete experience

---

## 🚀 MVP ФАЗЫ

### Phase 1: Core Engine (2 недели)
- [ ] Canvas renderer
- [ ] Player movement (WASD + touch)
- [ ] Basic collision detection
- [ ] Tile-based world

### Phase 2: Gameplay Systems (3 недели)
- [ ] Dialogue system
- [ ] Quest tracker
- [ ] Inventory
- [ ] Save/load system

### Phase 3: Content (4 недели)
- [ ] Пролог + Акт 1
- [ ] 10 диалогов
- [ ] 5 квестов
- [ ] 3 мини-игры взлома

### Phase 4: Polish (2 недели)
- [ ] Sound design
- [ ] Animations
- [ ] UI/UX
- [ ] Testing

---

## 📝 ЗАДАЧА ДЛЯ ASTRA 6.3

**Создай полноценную playable demo (Акт 1):**

1. **Главное меню** с терминалом загрузки (как на сайте)
2. **Игровой мир** — 3 локации Казани 2033 (top-down view)
3. **Player character** — Азат с движением WASD
4. **NPC system** — 5 персонажей с диалогами
5. **Quest system** — 3 квеста Акта 1
6. **Hacking mini-game** — взлом терминалов
7. **Stealth mechanics** — патрули МОНОЛИТА
8. **Dual Reality** — переключение между мирами
9. **Save system** — LocalStorage
10. **Sound design** — ambient + SFX

**Приоритет:** Gameplay > Graphics > Content  
**Цель:** Playable demo с полным gameplay loop  
**Время:** 2-3 часа геймплея

---

## 🎯 КРИТЕРИИ УСПЕХА

- ✅ **Playable from start to end** of Act 1
- ✅ **60 FPS** on mid-range devices
- ✅ **Responsive** (desktop + mobile)
- ✅ **No external dependencies**
- ✅ **< 10MB total size**
- ✅ **Save/load works**
- ✅ **At least 3 meaningful choices** with consequences
- ✅ **Emotional impact** (player cares about characters)

---

## 🔥 ВАУ ФАКТОР

Добавь элементы которые делают игру **НЕЗАБЫВАЕМОЙ:**

1. **Meta-narrative** — игра "знает" что она игра (breaking 4th wall)
2. **Dynamic music** — меняется в зависимости от действий игрока
3. **Hidden messages** — пасхалки в коде (console.log)
4. **Procedural dialogues** — NPC помнят прошлые взаимодействия
5. **Visual storytelling** — окружение рассказывает историю
6. **Moral ambiguity** — нет "правильных" решений
7. **Atmospheric horror** — moments of dread and isolation
8. **Hope amidst despair** — moments of human connection

---

## 📚 ДОПОЛНИТЕЛЬНЫЕ РЕСУРСЫ

### Вдохновение
- **Games:** Deus Ex, Disco Elysium, Soma, Observer
- **Films:** Blade Runner 2049, Ex Machina, Her
- **Books:** 1984, Brave New World, Do Androids Dream of Electric Sheep?
- **Music:** Vangelis, Trent Reznor, Atticus Ross

### Технические ссылки
- Canvas API: https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API
- Web Audio: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API
- LocalStorage: https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage

---

## ✅ ФИНАЛЬНЫЙ ЧЕКЛИСТ

- [ ] Игра запускается без ошибок
- [ ] Все механики работают
- [ ] Диалоги отображаются корректно
- [ ] Звуки воспроизводятся
- [ ] Сохранения работают
- [ ] Mobile-friendly
- [ ] Performance оптимизирован
- [ ] Код чистый и документированный
- [ ] Нет багов
- [ ] **ВАУ ЭФФЕКТ** ✨

---

**Удачи, Astra! Создай шедевр.** 🎮🔥
