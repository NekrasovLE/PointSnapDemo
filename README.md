# PointSnap Demo

Interactive VR showcase project for the **PointSnap** modular snapping plugin in Unreal Engine 5.8. Built on the standard Unreal Engine **VR Template** (OpenXR).

---

## 🇬🇧 English

### Overview
This project uses the standard Unreal Engine **VR Template** (`BP_VRPawn` / OpenXR) as the base interaction framework for PointSnap. The commercial C++ plugin source is distributed separately.

### Setup
1. Purchase and install **PointSnap** via **FAB / Epic Games Launcher**, or place the plugin folder into `Plugins/PointSnap/`.
2. Open `PointSnapDemo.uproject` with **Unreal Engine 5.8**.
3. Launch in VR mode with your OpenXR-compatible headset (Meta Quest, Pico, HTC Vive, Valve Index).

### Showcase Features
The showroom level (`L_PointSnapDemo`) presents 3 interactive VR stations along a single workbench:

<table>
  <tr>
    <td width="33%" valign="top">
      <h4 align="center">01 · PIPES</h4>
      <p align="center"><sub><code>Bidirectional · Stepped · Cylinder Ghost</code></sub></p>
      <p align="center"><img src="docs/media/01-pipes.gif" alt="01 Pipes — Bidirectional Stepped Snapping" width="100%"/></p>
      Symmetric modular pipes with stepped rotation, snap audio &amp; haptics, and two-handed tension disassembly.
    </td>
    <td width="33%" valign="top">
      <h4 align="center">02 · MODULAR CAR</h4>
      <p align="center"><sub><code>Assembly Validation · Free360 Wheels</code></sub></p>
      <p align="center"><img src="docs/media/02-modular-car.gif" alt="02 Modular Car — Assembly Validation" width="100%"/></p>
      Chassis with 4 <code>Free360</code> wheels and a shared battery bay. Completing all 5 sockets fires <code>OnFullAssemblyCompleted</code> (red body, emissive headlights, chime); removing any part fires <code>OnAssemblyBroken</code>.
    </td>
    <td width="33%" valign="top">
      <h4 align="center">03 · BATTERY CHARGER</h4>
      <p align="center"><sub><code>Directional · Fixed · Multi-Ghost</code></sub></p>
      <p align="center"><img src="docs/media/03-battery-charger.gif" alt="03 Battery Charger — Multi-Ghost Dock" width="100%"/></p>
      2-slot charge/discharge dock demonstrating multi-ghost preview and shared <code>DA_SnapBattery</code> compatibility with the modular car.
    </td>
  </tr>
</table>

### VR Controls (Standard VR Template)
| Action | VR Controller |
| :--- | :--- |
| **Move / Teleport** | Left / Right Thumbsticks |
| **Grab / Lift Assembly** | `Grip` button |
| **Snap Part** | Release `Grip` within socket radius |
| **Detach Part** | Hold assembly with one hand, pull with second |

---

## 🇷🇺 Русский

### Описание
Проект построен на базе стандартного шаблона **Unreal Engine VR Template** (`BP_VRPawn` / OpenXR), который используется как базовая среда взаимодействия для плагина PointSnap. Исходный код C++ плагина поставляется отдельно.

### Установка
1. Установите **PointSnap** через **FAB / Epic Games Launcher** или скопируйте папку плагина в `Plugins/PointSnap/`.
2. Откройте `PointSnapDemo.uproject` в **Unreal Engine 5.8**.
3. Запустите в режиме VR с подключенным шлемом (Meta Quest, Pico, HTC Vive, Valve Index через OpenXR).

### Демонстрации
Уровень шоурума (`L_PointSnapDemo`) содержит 3 интерактивные VR-зоны на одном верстаке:

<table>
  <tr>
    <td width="33%" valign="top">
      <h4 align="center">01 · PIPES</h4>
      <p align="center"><sub><code>Bidirectional · Stepped · Cylinder Ghost</code></sub></p>
      <p align="center"><img src="docs/media/01-pipes.gif" alt="01 Pipes — Симметричная стыковка труб" width="100%"/></p>
      Симметричные модульные трубы с пошаговым поворотом, звуком/хаптикой и двухручной разборкой натяжением.
    </td>
    <td width="33%" valign="top">
      <h4 align="center">02 · MODULAR CAR</h4>
      <p align="center"><sub><code>Assembly Validation · Free360 Wheels</code></sub></p>
      <p align="center"><img src="docs/media/02-modular-car.gif" alt="02 Modular Car — Валидация сборки" width="100%"/></p>
      Шасси с 4 колёсами (<code>Free360</code>) и общим отсеком под батарейку. При стыковке всех 5 деталей срабатывает <code>OnFullAssemblyCompleted</code> (красный кузов, фары, аккорд); при снятии — <code>OnAssemblyBroken</code>.
    </td>
    <td width="33%" valign="top">
      <h4 align="center">03 · BATTERY CHARGER</h4>
      <p align="center"><sub><code>Directional · Fixed · Multi-Ghost</code></sub></p>
      <p align="center"><img src="docs/media/03-battery-charger.gif" alt="03 Battery Charger — Мульти-призрак док-станции" width="100%"/></p>
      Двухслотовая док-станция зарядки/разрядки с мульти-призраком и общим профилем <code>DA_SnapBattery</code>, совместимым с машинкой.
    </td>
  </tr>
</table>

### Управление в VR (Стандартный VR Template)
| Действие | Контроллер VR |
| :--- | :--- |
| **Перемещение / Телепорт** | Стики контроллеров |
| **Захват / Поднятие сборки** | Кнопка `Grip` (боковой хват) |
| **Стыковка детали** | Отпустить `Grip` в радиусе сокета |
| **Разборка** | Держать сборку одной рукой, потянуть второй |
