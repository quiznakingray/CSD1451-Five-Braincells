# Just Two Guys (CSD1451)

**Just Two Guys** is a 2D action-puzzle platformer built in C++ using DigiPen's **Alpha Engine**. Players control two distinct characters to navigate tricky platforming parkour, solve environmental puzzles, and defeat enemies and mini-bosses.

## ✨ Key Features & Gameplay
* **2 Playable Characters:** Switch between or coordinate two characters to overcome obstacles.
* **Tricky Puzzles:** Interact with the environment (such as `[F] Pull` mechanics and fading platforms) to progress.
* **Platforming & Parkour:** Navigate hazards, spikes, and precision jumps.
* **Combat & Mini-Bosses:** Battle enemy robots and boss encounters using shields and attacks.

## Technical Standards & Architecture
* Developed in C++ using a custom team engine (Alpha Engine).
* Strictly follows coding conventions: PascalCase for functions and classes, camelCase for variables, SCREAMING_SNAKE_CASE for enums, and snake_case for file names.

## 🛠️ How to Build & Run
1. **Prerequisites:** Windows OS with **Visual Studio** (C++ desktop development workload) installed.
2. **Clone the repository:**
   ```bash
   git clone https://github.com/quiznakingray/CSD1451-Five-Braincells.git
   ```
3. **Open the Solution:** Open the Visual Studio solution/project file inside the repository folder (`Project1`).
4. **Configure Build:** Set the build configuration to **Debug** or **Release** and the platform to **x64**.
5. **Build & Run:** Press `Ctrl + Shift + B` to build the project, then press `F5` to launch the game.

## 💡 What We Learned
* **Component-Based Game Architecture:** Built custom C++ systems on top of Alpha Engine, including sprite animation (`AnimatorComponent`), tilemap collision, particle effects, and level state management (`BossLevel`).
* **Effective Version Control:** Established strict naming conventions (`PascalCase` for classes/functions, `camelCase` for variables, `SCREAMING_SNAKE_CASE` for enums) and Git workflows to prevent merge conflicts across a 5-person team.
* **Clear Team Communication:** Coordinated level design, UI menus, and gameplay mechanics across milestones.

## 👥 Team: Five Braincells
* **Qi Jun**
* **Zi Jun** *(Particle systems, Main/Pause/End menus)*
* **Xin Yi**
* **Nadyrah**
* **Phui Mun**
