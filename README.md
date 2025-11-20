# Algomancer– Proof of Concept 🎮

## 🎯 Purpose
This project is a **2D educational coding strategy game** designed to teach **algorithmic thinking and programming logic** through interactive gameplay.  
Players use cards that represent code fragments (e.g., `Fireball()`, `Recover()`, `HeroHealth`, `13`) and logical structures (`if`, `for`, `while`) to control their character’s actions in battle.

The goal is to combine logic, syntax, and sequence correctly to create valid “code spells” that trigger attacks, buffs, or effects against the enemy — encouraging players to learn programming fundamentals while playing.

---

## 📜 Concept Image
![Image](https://github.com/Algomancer-Game/Algomancer-POC/blob/7d87e6a31620c7af6f1691c691ac81d558eb8f94/InGame.png)


---

## 🧩 Gameplay Overview
1. The player receives a random set of **function and parameter cards**.  
2. They drag and drop these cards into **empty code slots** within a visible code block.  
3. When “Compile” is pressed, the **Interpreter** parses and validates the code logic.  
4. If the syntax and semantics are correct, the **Game Engine** executes the logic (e.g., casts a `Fireball()` or triggers a `Recover()` action).  
5. The **Feedback System** then reports success, errors, or hints.

---

## 🧱 System Architecture

### 1. **Player Layer**
The player interacts through the **UI-based code assembly interface**:
- Drag-and-drop cards into empty slots.
- Click “Compile” to test logic.
- Observe immediate effects (success or syntax errors).

### 2. **Interpreter**
The interpreter validates and executes player logic:
- **Parser:** Deconstructs incoming code templates.
- **Slot Resolver:** Maps `[ ]` placeholders to player-inserted cards.
- **Validation:** Ensures parameters and syntax are correct.
- **Semantic Checker:** Prevents impossible or invalid operations (e.g., `HeroHealth < 0`).

### 3. **Database**
Stores reusable assets and logic:
- Command definitions, function templates, and level data.
- Converts blocks into internal representations (**ByteCode / IR**).
- Maintains an **ActionQueue** to feed the Game Engine.

### 4. **Game Engine**
Executes parsed actions and visualizes outcomes:
- **Ability Catalog:** `Fireball()`, `Recover()`, `Shield()`, `Regenerate()`, etc.
- **Turn Manager:** Orders actions and manages player/enemy turns.
- **Combat Resolver:** Calculates effects, damage, and timing.
- **SFX / Animation:** Visual and audio feedback.
- **Enemy AI:** Reacts dynamically to player logic.

### 5. **Feedback System**
Provides evaluation and learning support:
- Error messages, syntax hints, and execution logs.
- Telemetry for player actions.
- Performance evaluation (scoring, code efficiency, error rate).

---


## 🧰 Technologies Used

| Layer | Technology |
|--------|-------------|
| Game Engine | **Unity 2022.3+ (URP, 2D Core)** |
| Programming Language | **C# (.NET 4.x)** |
| UI System | **Canvas, TextMeshPro, Layout Groups** |
| Data Management | **ScriptableObjects**, future support for **SQLite / JSON DB** |
| Rendering | **Unity UI (auto-resizable panels)** |
| Version Control | **Git + GitHub** |
| Future Additions | Lua/C# hybrid scripting, custom parser, FSM AI |

---

