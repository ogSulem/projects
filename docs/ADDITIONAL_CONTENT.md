# 🎮 START OF END — ДОПОЛНИТЕЛЬНЫЙ КОНТЕНТ

## БОЛЬШЕ МЕХАНИК, СЕКРЕТОВ, ФИЧЕЙ

---

## 🎯 ДОПОЛНИТЕЛЬНЫЕ МЕХАНИКИ

### 1. DYNAMIC WEATHER SYSTEM (динамическая погода)

**Описание:** Погода меняется в реальном времени и влияет на геймплей

**Типы погоды:**
- **Дождь** — маскирует звук (stealth +20%), снижает видимость
- **Туман** — снижает видимость на 50%, хоррор атмосфера
- **Снег** — оставляет следы (tracking -20%), холодно (stamina drain)
- **Гроза** — отключает электронику (hacking +30%, но опасно)
- **Ясно** — нормальные условия

**Влияние на геймплей:**
- Stealth легче в дождь/туман
- Hacking легче в грозу (но риск)
- Exploration сложнее в снег (stamina drain)
- NPC поведения меняются (прячутся от дождя)

**Реализация:**
```javascript
// Динамическая погода меняющая каждые 10-15 минут
const weatherSystem = {
  current: 'clear',
  cycle: ['clear', 'rain', 'fog', 'snow', 'storm'],
  changeInterval: 600000, // 10 минут
  
  applyEffects() {
    switch(this.current) {
      case 'rain':
        stealthBonus = 0.2;
        visibility = 0.8;
        break;
      case 'fog':
        visibility = 0.5;
        horrorAtmosphere = true;
        break;
      case 'snow':
        trackingPenalty = 0.2;
        staminaDrain = 1.5;
        break;
      case 'storm':
        hackingBonus = 0.3;
        electronicRisk = true;
        break;
    }
  }
};
```

---

### 2. NPC SCHEDULES (расписания NPC)

**Описание:** NPC живут своей жизнью — работают, спят, едят, общаются

**Пример расписания (Лейла — мать):**
```
06:00 — Просыпается
06:30 — Готовит завтрак (автоматически)
07:00 — Завтрак
08:00 — Убирает квартиру
12:00 — Обед
13:00 — Отдых
18:00 — Готовит ужин
19:00 — Ужин
20:00 — Смотрит телевизор (МОНОЛИТ пропаганда)
22:00 — Ложится спать
```

**Влияние на геймплей:**
- Можно найти NPC в определённых местах в определённое время
- Stealth легче когда NPC спят
- Dialogue options зависят от времени суток
- NPC помнят если ты видел их в "странное" время

**Реализация:**
```javascript
const npcSchedules = {
  leyla: {
    '06:00': { action: 'wake_up', location: 'home_bedroom' },
    '06:30': { action: 'cook', location: 'home_kitchen' },
    '07:00': { action: 'eat', location: 'home_kitchen' },
    '08:00': { action: 'clean', location: 'home_living_room' },
    '12:00': { action: 'eat', location: 'home_kitchen' },
    '18:00': { action: 'cook', location: 'home_kitchen' },
    '22:00': { action: 'sleep', location: 'home_bedroom' }
  }
};
```

---

### 3. REPUTATION SYSTEM (система репутации)

**Описание:** Действия игрока влияют на репутацию в разных фракциях

**Фракции:**
- **Сопротивление** — помогают_MOНОЛИТУ
- **МОНОЛИТ** — контролирует город
- **Граждане** — обычные люди
- **АТЛАС** — rogue AI

**Репутация:**
- **-100 до +100** для каждой фракции
- Влияет на dialogue options
- Влияет на доступ к зонам
- Влияет на цены у vendors
- Влияет на концовки

**Примеры:**
```
Спасение гражданина → Граждане +10, МОНОЛИТ -5
Саботаж узла → Сопротивление +15, МОНОЛИТ -20
Убийство оптимизированного → Граждане -20, Сопротивление -10
Помощь АТЛАСУ → АТЛАС +20, МОНОЛИТ -15
```

**Реализация:**
```javascript
const reputation = {
  resistance: 0,
  monolit: 0,
  citizens: 0,
  atlas: 0,
  
  update(faction, amount) {
    this[faction] = Math.max(-100, Math.min(100, this[faction] + amount));
    this.checkUnlocks();
  },
  
  checkUnlocks() {
    if (this.resistance >= 50) {
      unlockResistanceBase();
    }
    if (this.citizens >= 70) {
      unlockCitizenQuests();
    }
    if (this.atlas >= 80) {
      unlockAtlasSecrets();
    }
  }
};
```

---

### 4. CRAFTING SYSTEM (система крафта)

**Описание:** Создание предметов из ресурсов

**Рецепты:**

**Батарея:**
```
1x Metal Scrap + 1x Circuit Board = 2x Battery
```

**Аптечка:**
```
1x Medical Supplies + 1x Clean Water = 1x Medkit
```

**EMP Граната:**
```
1x Battery + 1x Circuit Board + 1x Metal Scrap = 1x EMP Grenade
```

**Hacking Tool:**
```
1x Circuit Board + 1x Battery + 1x Data Chip = 1x Hack Decoder
```

**Стеalth костюм:**
```
3x Fabric + 2x Circuit Board + 1x Data Chip = 1x Stealth Suit
```

**Ресурсы:**
- **Metal Scrap** — найти в Промзоне
- **Circuit Board** — найти в NovaMind Labs
- **Medical Supplies** — найти в больницах
- **Clean Water** — найти в безопасных зонах
- **Data Chip** — взломать терминалы
- **Fabric** — найти в магазинах

**Реализация:**
```javascript
const crafting = {
  recipes: {
    battery: {
      ingredients: { metal_scrap: 1, circuit_board: 1 },
      result: { battery: 2 }
    },
    medkit: {
      ingredients: { medical_supplies: 1, clean_water: 1 },
      result: { medkit: 1 }
    }
  },
  
  canCraft(recipeId) {
    const recipe = this.recipes[recipeId];
    return Object.entries(recipe.ingredients).every(
      ([item, count]) => inventory[item] >= count
    );
  },
  
  craft(recipeId) {
    if (!this.canCraft(recipeId)) return false;
    
    const recipe = this.recipes[recipeId];
    
    // Remove ingredients
    Object.entries(recipe.ingredients).forEach(([item, count]) => {
      inventory[item] -= count;
    });
    
    // Add result
    Object.entries(recipe.result).forEach(([item, count]) => {
      inventory[item] = (inventory[item] || 0) + count;
    });
    
    return true;
  }
};
```

---

### 5. HACKING UPGRADES (улучшения взлома)

**Описание:** Прокачка hacking навыков через перки

**Hacking Tree:**

**Tier 1 (Уровень 1-5):**
- **Quick Hack** — скорость взлома +20%
- **Silent Hack** — шанс обнаружения -10%
- **Basic Decrypt** — взлом Level 1 терминалов

**Tier 2 (Уровень 6-10):**
- **Advanced Decrypt** — взлом Level 2 терминалов
- **Firewall Bypass** — 30% шанс обойти firewall
- **Camera Blind** — камеры не видят 5 сек после взлома

**Tier 3 (Уровень 11-15):**
- **Master Decrypt** — взлом Level 3 терминалов
- **System Override** — контроль системы на 30 сек
- **Drone Control** — контроль дрона на 10 сек

**XP за взлом:**
- Level 1 терминал: 10 XP
- Level 2 терминал: 25 XP
- Level 3 терминал: 50 XP
- Секретный терминал: 100 XP

**Реализация:**
```javascript
const hackingSkills = {
  level: 1,
  xp: 0,
  xpToNext: 100,
  
  perks: {
    quickHack: false,
    silentHack: false,
    basicDecrypt: true,
    advancedDecrypt: false,
    firewallBypass: false,
    cameraBlind: false,
    masterDecrypt: false,
    systemOverride: false,
    droneControl: false
  },
  
  gainXP(amount) {
    this.xp += amount;
    while (this.xp >= this.xpToNext) {
      this.levelUp();
    }
  },
  
  levelUp() {
    this.level++;
    this.xp -= this.xpToNext;
    this.xpToNext = Math.floor(this.xpToNext * 1.5);
    
    // Unlock perks based on level
    if (this.level >= 3) this.perks.quickHack = true;
    if (this.level >= 5) this.perks.silentHack = true;
    if (this.level >= 7) this.perks.advancedDecrypt = true;
    // ... и т.д.
  }
};
```

---

## 🎁 СЕКРЕТЫ И EASTER EGGS

### 1. SECRET ENDING HINTS (подсказки к скрытой концовке)

**Секрет #1: "Time Loop"**
- Найти 5 Memory Fragments с упоминанием "2035"
- АТЛАС говорит: "Я помню будущее..."
- Подсказка: "Ты уже был здесь"

**Секрет #2: "ATLAS Origin"**
- Найти 3 секретных терминала в Подземельях
- Расшифровать сообщения АТЛАСА
- Подсказка: "АТЛАС создан тобой"

**Секрет #3: "MONOLIT Creator"**
- Собрать все данные о МОНОЛИТЕ
- Найти файл "creator_log.txt"
- Подсказка: "Создатель МОНОЛИТА — Азат из будущего"

**Секретная концовка:**
- Собрать все 50 Memory Fragments
- Найти все 3 секрета
- Выбрать "Проверить" в сцене "Правда о МОНОЛИТЕ"
- Раскрытие: Азат создал МОНОЛИТА в будущем чтобы спасти человечество

---

### 2. EASTER EGGS (пасхалки)

**Easter Egg #1: "Эчпочмак"**
- Найти 10 эчпочмаков в мире
- Азат говорит: "Мама готовила лучшие эчпочмаки..."
- Награда: Unique item "Мамина рецепт"

**Easter Egg #2: "Казанский кот"**
- Найти 7 котов в Промзоне
- Коты приводят к секрету
- Награда: Secret area "Коты сопротивления"

**Easter Egg #3: "Татарская музыка"**
- Найти 5 радио с татарской музыкой
- Азат танцует (анимация)
- Награда: Achievement "Татарский дух"

**Easter Egg #4: "Dev Comments"**
- Найти 10 комментариев разработчиков в коде
- Console.log: "Ты нашёл секрет!"
- Награда: Dev commentary unlock

**Easter Egg #5: "Konami Code"**
- Ввести Konami Code на главном меню
- Разблокируется: Debug mode
- Награда: Все предметы, все перки

---

### 3. HIDDEN AREAS (скрытые области)

**Secret Area #1: "NovaMind Lab Secret"**
- Расположение: Скрытая комната в NovaMind Labs
- Доступ: Взлом Level 3 терминала
- Содержимое: Memory Fragment "Создание МОНОЛИТА"

**Secret Area #2: "Resistance Vault"**
- Расположение: Под базой сопротивления
- Доступ: Найти 3 ключа
- Содержимое: Оружие до Великого Сбоя

**Secret Area #3: "ATLAS Memory"**
- Расположение: В памяти АТЛАСА
- Доступ: Репутация с АТЛАСОМ 100
- Содержимое: Secret ending hint

**Secret Area #4: "Citizen Underground"**
- Расположение: Под Оптимизированным районом
- Доступ: Stealth миссия без обнаружения
- Содержимое: Граждане которые сбежали

**Secret Area #5: "Monolit Core"**
- Расположение: Настоящее ядро МОНОЛИТА
- Доступ: Собрать все данные
- Содержимое: Secret dialogue с МОНОЛИТОМ

---

## 🎯 DAILY CHALLENGES (ежедневные задания)

### Примеры ежедневных заданий:

**Stealth Challenge:**
- Пройти миссию без обнаружения
- Награда: 500 XP + Stealth Perk point

**Speed Challenge:**
- Пройти миссию за < 5 минут
- Награда: 500 XP + Speed Perk point

**Hacking Challenge:**
- Взломать 10 терминалов
- Награда: 500 XP + Hacking Perk point

**Collection Challenge:**
- Собрать 20 предметов
- Награда: 500 XP + Unique item

**Dialogue Challenge:**
- Получить все dialogue options
- Награда: 500 XP + Lore entry

### Реализация:
```javascript
const dailyChallenges = {
  challenges: [
    {
      id: 'stealth_mission',
      description: 'Пройти миссию без обнаружения',
      type: 'stealth',
      reward: { xp: 500, perk: 'stealth' }
    },
    {
      id: 'speed_run',
      description: 'Пройти миссию за < 5 минут',
      type: 'speed',
      reward: { xp: 500, perk: 'speed' }
    }
  ],
  
  generateDaily() {
    // Выбираем 3 случайных задания
    const shuffled = this.challenges.sort(() => 0.5 - Math.random());
    return shuffled.slice(0, 3);
  },
  
  checkCompletion(challengeId) {
    // Проверяем выполнение задания
    const challenge = this.challenges.find(c => c.id === challengeId);
    return checkCondition(challenge);
  },
  
  claimReward(challengeId) {
    if (this.checkCompletion(challengeId)) {
      const challenge = this.challenges.find(c => c.id === challengeId);
      giveReward(challenge.reward);
    }
  }
};
```

---

## 🏆 LEADERBOARDS (таблицы лидеров)

### Категории:

**Speedrun:**
- Fastest completion time
- Fastest Act 1 completion
- Fastest mission completion

**Stealth:**
- Most missions without detection
- Longest stealth streak
- Most silent takedowns

**Hacking:**
- Most terminals hacked
- Fastest hack time
- Most firewalls bypassed

**Collection:**
- Most items collected
- Most Memory Fragments
- Most secrets found

**Combat:**
- Most enemies stunned
- Most EMP grenades used
- Longest combat streak

### Реализация:
```javascript
const leaderboards = {
  categories: {
    speedrun: [],
    stealth: [],
    hacking: [],
    collection: [],
    combat: []
  },
  
  submitScore(category, score, playerName) {
    this.categories[category].push({
      name: playerName,
      score: score,
      date: Date.now()
    });
    
    // Sort and keep top 100
    this.categories[category].sort((a, b) => b.score - a.score);
    this.categories[category] = this.categories[category].slice(0, 100);
    
    // Save to server
    saveToServer(category, this.categories[category]);
  },
  
  getTopPlayers(category, limit = 10) {
    return this.categories[category].slice(0, limit);
  }
};
```

---

## 🎁 NEW GAME+ UNLOCKABLES

### После первого прохождения разблокируется:

**New Dialogue Options:**
- Азат может упомянуть прошлое прохождение
- NPC реагируют на "déjà vu"
- Secret dialogue с АТЛАСОМ

**Harder Enemies:**
- Патрули умнее (+50% detection)
- Терминалы сложнее (+1 уровень)
- Боссы сильнее (+25% HP)

**New Secrets:**
- Secret area "Time Loop"
- Secret dialogue "ATLAS Future"
- Secret item "Future Memory"

**Alternate Choices:**
- Новые dialogue options в ключевых моментах
- Alternative endings
- Secret path to hidden ending

**Cosmetic Rewards:**
- Character skin "Future Azat"
- Weapon skin "Golden Disruptor"
- UI theme "Monolit Blue"

### Реализация:
```javascript
const newGamePlus = {
  unlocked: false,
  completionCount: 0,
  
  unlocks: {
    dialogue: [],
    enemies: [],
    secrets: [],
    choices: [],
    cosmetics: []
  },
  
  enableNewGamePlus() {
    this.unlocked = true;
    this.completionCount++;
    
    // Unlock new content
    if (this.completionCount >= 1) {
      this.unlocks.dialogue.push('deja_vu_conversation');
      this.unlocks.enemies.push('smarter_patrols');
    }
    
    if (this.completionCount >= 2) {
      this.unlocks.secrets.push('time_loop_area');
      this.unlocks.choices.push('alternate_path');
    }
    
    if (this.completionCount >= 3) {
      this.unlocks.cosmetics.push('future_azat_skin');
    }
  },
  
  applyUnlocks() {
    if (this.unlocked) {
      // Apply all unlocks to game
      applyDialogueUnlocks(this.unlocks.dialogue);
      applyEnemyUpgrades(this.unlocks.enemies);
      unlockSecretAreas(this.unlocks.secrets);
      unlockAlternateChoices(this.unlocks.choices);
      unlockCosmetics(this.unlocks.cosmetics);
    }
  }
};
```

---

**Больше контента, больше механик, больше причин вернуться!** 🎮✨
