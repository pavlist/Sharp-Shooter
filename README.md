# Sharp Shooter — First-Person Shooter

## 🧩 Summary
Sharp Shooter is a compact first-person shooter focused on tight weapon feel, readable combat feedback, and clean project structure. Fight hovering robots and turrets, collect ammo and weapons, and survive waves while iterating quickly on gunplay.

- Session length: 3–8 minutes per run  
- Platforms: PC (URP), mobile-ready layout  
- Focus: responsive shooting, modular weapons, clear code

## ✨ Features
- Modular weapon system with ScriptableObjects (damage, fire rate, recoil, ammo)
- Hitscan and projectile weapons (pistol, machine gun, sniper)
- Enemies and spawners (robots, turrets, spawn gates) with health and VFX
- Pickups (ammo, weapon unlocks) and HUD readouts (ammo, health)
- Camera and VFX “juice”: muzzle flash, impact FX, screen vignette, crosshair
- URP setup, TextMesh Pro UI, Input System actions

## 🎮 Controls
- Move — WASD  
- Aim — Mouse
- Focus - RMB
- Fire — LMB  
- Sprint — Left Shift  

## 🛠 Tech Highlights
- Unity 6.2 LTS, URP, TextMesh Pro, Input System (`.inputactions`)
- Weapon configuration via ScriptableObjects and lightweight state components
- Separation of concerns: `Scripts/Player`, `Scripts/Enemies`, `Scripts/Pickups`
- Prefab workflow: `Prefabs/Weapons`, `Prefabs/VFX`, `Prefabs/Enemies`, `Prefabs/Pickups`
- Physics and layers tuned for reliable raycasts and collisions
- Wave loop in `GameManager` for quick balancing

## ▶️ How to Run
1. Clone the repo.  
2. Open in Unity (6.2 preferred).  
3. Open scene: `Assets/Scenes/Main.unity`.  
4. Press Play.

## 📸 Screenshots
<img width="1069" height="602" alt="Sharp Shooter" src="https://github.com/user-attachments/assets/b71fc833-bb82-40f9-a4f6-16e6953e35a5" />

## 🧭 Roadmap
- Enemy variety and ranged AI behaviors
- Recoil/spread curves and ADS tuning
- Object pooling for projectiles and impact FX
- Difficulty ramp and wave modifiers
