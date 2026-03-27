

# 🏗️ QUY TRÌNH PHÁT TRIỂN GAME RPG BẰNG PYTHON
## Theo chuẩn Software Development Life Cycle (SDLC)

---

## 📌 PHASE 1: THU THẬP & PHÂN TÍCH YÊU CẦU (Requirements Analysis)

> *"Trước khi viết 1 dòng code, phải hiểu rõ game cần gì."*

### 1.1. Yêu cầu cốt lõi của 1 game RPG

Mọi game RPG đều cần **7 yêu cầu thiết thực** sau:

| # | Yêu cầu (Requirement) | Mô tả | Người dùng mong muốn gì? |
|---|---|---|---|
| **R1** | 🧙 Tạo nhân vật | Chọn tên, chọn lớp (Warrior/Mage/Archer), mỗi lớp có chỉ số khác nhau | "Tôi muốn tạo nhân vật của riêng mình" |
| **R2** | ⚔️ Chiến đấu theo lượt | Đánh quái, dùng kỹ năng, phòng thủ, bỏ chạy — có sát thương, chí mạng, hồi máu | "Tôi muốn đánh quái vật và cảm thấy hành động có ý nghĩa" |
| **R3** | 📦 Kho đồ & Vật phẩm | Nhặt, dùng, trang bị, xếp chồng vật phẩm (potion, vũ khí, giáp) | "Tôi muốn thu thập và quản lý đồ của mình" |
| **R4** | 🛒 Cửa hàng | Mua vật phẩm bằng vàng, bán đồ không cần | "Tôi muốn mua đồ mạnh hơn để đánh boss" |
| **R5** | 🗺️ Thế giới & Di chuyển | Nhiều khu vực (làng, rừng, hang...), di chuyển giữa các vùng, khám phá | "Tôi muốn khám phá thế giới game" |
| **R6** | 📋 Nhiệm vụ (Quest) | Nhận quest, theo dõi tiến độ, hoàn thành nhận thưởng | "Tôi muốn có mục tiêu để phấn đấu" |
| **R7** | 💾 Lưu / Tải game | Lưu tiến trình ra file, tải lại khi mở game | "Tôi không muốn mất tiến trình" |

### 1.2. Yêu cầu phi chức năng

| # | Yêu cầu | Lý do |
|---|---|---|
| **NR1** | Giao diện đồ họa (GUI) | Người chơi tương tác bằng chuột, không phải gõ lệnh |
| **NR2** | Dữ liệu cấu hình tách riêng | Dễ cân bằng game (đổi chỉ số) mà không sửa logic |
| **NR3** | Code có cấu trúc rõ ràng | Dễ bảo trì, mở rộng, debug |
| **NR4** | Xử lý lỗi an toàn | Game không crash khi có lỗi bất ngờ |

---

## 📌 PHASE 2: THIẾT KẾ HỆ THỐNG (System Design)

### 2.1. Kiến trúc tổng thể

```
┌─────��───────────────────────────────────────────────────┐
│                    main.py (Entry Point)                 │
│                         ↓                               │
│              gui/app.py (GameApp - Tkinter)              │
│       ┌────────────┼────────────┐                        │
│       ↓            ↓            ↓                        │
│  gui/screens/  gui/widgets/  gui/screens/                │
│  main_menu    status_bar    combat_screen                │
│  char_create  dialog_box    inventory_screen             │
│  game_screen  tooltip       shop_screen                  │
│       │                      map_screen                  │
│       ↓                                                  │
│  ┌─────────────────────────────────────────────┐         │
│  │           BUSINESS LOGIC LAYER              │         │
│  │  systems/combat.py    systems/inventory.py  │         │
│  │  systems/shop.py      systems/quest_mgr.py  │         │
│  │  systems/world.py     systems/save_load.py  │         │
│  └─────────────────────────────────────────────┘         │
│       ↓                                                  │
│  ┌─────────────────────────────────────────────┐         │
│  │            DATA MODEL LAYER                 │         │
│  │  models/character.py  models/player.py      │         │
│  │  models/monster.py    models/item.py        │         │
│  │  models/skill.py      models/npc.py         │         │
│  │  models/quest.py                            │         │
│  └─────────────────────────────────────────────┘         │
│       ↓                                                  │
│  ┌──────────────────────────────────────┐                │
│  │        FOUNDATION LAYER              │                │
│  │  config.py    utils/helpers.py       │                │
│  │  data/*.json  utils/logger.py        │                │
│  └──────────────────────────────────────┘                │
└─────────────────────────────────────────────────────────┘
```

### 2.2. Cấu trúc thư mục dự án

```
python-rpg/
├── main.py                    ← Điểm khởi chạy
├── config.py                  ← Cấu hình toàn bộ game
├── requirements.txt           ← Thư viện cần cài
│
├── models/                    ← Lớp dữ liệu (Data Models)
│   ├── character.py           ← Nhân vật cơ bản (base class)
│   ├── player.py              ← Người chơi (kế thừa Character)
│   ├── monster.py             ← Quái vật (kế thừa Character)
│   ├── item.py                ← Vật phẩm, trang bị, thuốc
│   ├── skill.py               ← Kỹ năng chiến đấu
│   ├── npc.py                 ← NPC (thương nhân, trưởng làng...)
│   └── quest.py               ← Nhiệm vụ
│
├── systems/                   ← Logic nghiệp vụ (Business Logic)
│   ├── combat.py              ← Hệ thống chiến đấu
│   ├── inventory.py           ← Quản lý kho đồ
│   ├── shop.py                ← Hệ thống cửa hàng
│   ├── quest_manager.py       ← Quản lý nhiệm vụ
│   ├── world.py               ← Bản đồ thế giới
│   └── save_load.py           ← Lưu/tải game
│
├── gui/                       ← Giao diện (Presentation Layer)
│   ├── app.py                 ← Cửa sổ chính
│   ├── screens/               ← Các màn hình
│   └── widgets/               ← Widget tái sử dụng
│
├── data/                      ← Dữ liệu game (JSON)
│   ├── monsters.json
│   ├── items.json
│   ├── skills.json
│   ├── quests.json
│   └── world_map.json
│
├── utils/                     ← Tiện ích dùng chung
│   ├── helpers.py
│   └── logger.py
│
├── saves/                     ← File save game
└── docs/                      ← Tài liệu học
```

---

## 📌 PHASE 3: PHÁT TRIỂN TỪNG YÊU CẦU (Implementation)

> Mỗi yêu cầu bên dưới sẽ giải thích: **Vấn đề gì → Giải pháp code Python nào → Tại sao cần như vậy**

---

### ⭐ R0: NỀN TẢNG — CẤU HÌNH & TIỆN ÍCH

#### ❓ Vấn đề cần giải quyết
> "Nếu tôi muốn đổi máu cơ bản từ 100 → 150, tôi phải tìm và sửa ở bao nhiêu file?"

Nếu rải rác giá trị `100` khắp code → phải sửa hàng chục chỗ → dễ bỏ sót → bug.

#### ✅ Giải pháp: Tập trung cấu hình vào 1 file `config.py`

```python name=config.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/config.py#L75-L88
BASE_HP: int = 100                # Máu cơ bản
BASE_MP: int = 50                 # Mana cơ bản
BASE_ATTACK: int = 10             # Tấn công cơ bản
BASE_DEFENSE: int = 5             # Phòng thủ cơ bản
BASE_SPEED: int = 10              # Tốc độ cơ bản

MAX_LEVEL: int = 50               # Cấp tối đa
XP_MULTIPLIER: float = 1.5       # Hệ số tăng XP mỗi cấp
BASE_XP_REQUIRED: int = 100      # XP cần cho level 2

HP_PER_LEVEL: int = 15            # Máu tăng mỗi cấp
MP_PER_LEVEL: int = 8             # Mana tăng mỗi cấp
ATTACK_PER_LEVEL: int = 3         # Tấn công tăng mỗi cấp
DEFENSE_PER_LEVEL: int = 2        # Phòng thủ tăng mỗi cấp
```

#### 🧠 Kiến thức Python học được

| Khái niệm | Code ví dụ | Giải quyết vấn đề gì |
|---|---|---|
| **Hằng số (UPPER_CASE)** | `BASE_HP: int = 100` | 1 nơi thay đổi → ảnh hưởng toàn bộ game |
| **Type hints** | `BASE_HP: int = 100` | Đọc code biết ngay kiểu dữ liệu |
| **dict** | `COLORS = {"red": "#FF4444"}` | Tra cứu giá trị theo key, O(1) |
| **Nested dict** | `CLASS_BONUSES["warrior"]["hp_bonus"]` | Lưu dữ liệu phân cấp (lớp → chỉ số) |
| **tuple** | `FONT_TITLE = ("Arial", 28, "bold")` | Dữ liệu cố định, không đổi |
| **list** | `AREA_NAMES = ["Village", ...]` | Danh sách có thứ tự, truy cập bằng index |

---

### ⭐ R1: TẠO NHÂN VẬT

#### ❓ Vấn đề cần giải quyết
> "Làm sao tạo ra nhiều nhân vật khác nhau (người chơi, quái vật, NPC) mà không copy code?"

Tất cả nhân vật đều có HP, MP, Attack, Defense → cần **bản thiết kế chung**.

#### ✅ Giải pháp: Class + Kế thừa (Inheritance)

**Bước 1: Tạo bản thiết kế chung → `Character` (base class)**

```python name=models/character.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/models/character.py#L22-L77
class Character:
    """Lớp cơ bản cho TẤT CẢ nhân vật trong game."""

    def __init__(self, name: str, hp: int, mp: int,
                 attack: int, defense: int, speed: int) -> None:
        self._name: str = name
        self._max_hp: int = hp
        self._current_hp: int = hp        # Bắt đầu với đầy máu
        self._max_mp: int = mp
        self._current_mp: int = mp
        self._attack: int = attack
        self._defense: int = defense
        self._speed: int = speed
        self._status_effects: list[dict] = []
```

> 🧠 **Vấn đề:** Nếu ai cũng truy cập trực tiếp `hero._current_hp = -999` → HP âm → game crash.
>
> **Giải pháp:** Dùng **@property + setter** để kiểm soát:

```python name=models/character.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/models/character.py#L103-L114
    @current_hp.setter
    def current_hp(self, value: int) -> None:
        # clamp: đảm bảo HP luôn trong khoảng [0, max_hp]
        self._current_hp = clamp(value, 0, self._max_hp)
```

→ Bây giờ `hero.current_hp = -999` sẽ tự động thành `0`. **An toàn!**

**Bước 2: Player kế thừa Character → thêm level, XP, gold, inventory**

```python name=models/player.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/models/player.py#L46-L132
class Player(Character):
    """Player KẾ THỪA Character → có tất cả HP, MP, Attack + thêm level, xp, gold..."""

    def __init__(self, name: str, player_class: PlayerClass, **kwargs) -> None:
        # Lấy chỉ số thưởng theo lớp nhân vật
        bonuses = CLASS_BONUSES.get(player_class.value, {})
        hp = BASE_HP + bonuses.get("hp_bonus", 0)
        # ...

        # Gọi constructor cha (Character)
        super().__init__(name=name, hp=hp, mp=mp, attack=attack,
                         defense=defense, speed=speed)

        # Thuộc tính riêng của Player
        self._player_class: PlayerClass = player_class
        self._level: int = kwargs.get("level", 1)
        self._xp: int = kwargs.get("xp", 0)
        self._gold: int = kwargs.get("gold", STARTING_GOLD)
        self._inventory: list[Item] = []
        self._skills: list[Skill] = []
```

#### 🧠 Kiến thức Python học được

| Khái niệm | Giải quyết vấn đề gì |
|---|---|
| **class + `__init__`** | Bản thiết kế → tạo ra nhiều object giống nhau |
| **self** | Mỗi object có dữ liệu riêng (hero.hp ≠ enemy.hp) |
| **@property / setter** | Kiểm soát đọc/ghi → ngăn giá trị không hợp lệ |
| **Inheritance (kế thừa)** | Tái sử dụng code: Player có sẵn mọi thứ của Character |
| **super().__init__()** | Gọi constructor cha → khởi tạo phần Character |
| **Enum** | `PlayerClass.WARRIOR` — an toàn hơn string "warrior" |
| **`**kwargs`** | Tham số linh hoạt cho các trường hợp khác nhau (load game) |
| **`__str__` / `__repr__`** | `print(hero)` → "Aiden (HP: 130/130)" thay vì `<object at 0x...>` |

---

### ⭐ R2: CHIẾN ĐẤU THEO LƯỢT

#### ❓ Vấn đề cần giải quyết
> "Chiến đấu có nhiều trạng thái (lượt ai, thắng, thua, bỏ chạy). Làm sao quản lý?"

Nếu dùng biến boolean (`is_player_turn`, `is_victory`, `is_defeat`...) → rối loạn khi có nhiều trạng thái.

#### ✅ Giải pháp: State Machine bằng Enum

```python name=systems/combat.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/systems/combat.py#L25-L42
class CombatState(Enum):
    """Trạng thái chiến đấu."""
    NOT_STARTED = "not_started"
    PLAYER_TURN = "player_turn"
    ENEMY_TURN = "enemy_turn"
    VICTORY = "victory"
    DEFEAT = "defeat"
    FLED = "fled"

class CombatAction(Enum):
    """Hành động trong chiến đấu."""
    ATTACK = "attack"
    SKILL = "skill"
    ITEM = "item"
    DEFEND = "defend"
    FLEE = "flee"
```

> 🧠 **Vấn đề:** Sau khi tấn công, ai đi tiếp? Khi nào kết thúc?
>
> **Giải pháp:** Method `_advance_turn()` — **bộ não** điều khiển luồng chiến đấu:

```python name=systems/combat.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/systems/combat.py#L374-L405
    def _advance_turn(self) -> None:
        """Chuyển lượt và kiểm tra kết thúc."""
        # Kiểm tra ai chết
        if not self._monster.is_alive:
            self._state = CombatState.VICTORY
            return
        if not self._player.is_alive:
            self._state = CombatState.DEFEAT
            return

        # Chuyển lượt
        if self._state == CombatState.PLAYER_TURN:
            effects_log = self._player.update_status_effects()
            self._state = CombatState.ENEMY_TURN
        elif self._state == CombatState.ENEMY_TURN:
            effects_log = self._monster.update_status_effects()
            self._state = CombatState.PLAYER_TURN
            self._turn_count += 1
```

> **Luồng chiến đấu hoàn ch��nh:**
> ```
> start_combat() → PLAYER_TURN → player_attack() → _advance_turn()
>     ↓                                                    ↓
>     ↓                                              ENEMY_TURN
>     ↓                                                    ↓
>     ↓                                              enemy_turn()
>     ↓                                                    ↓
>     ↓                                              _advance_turn()
>     ↓                                                    ↓
>     ↓                                         ┌── Monster chết? → VICTORY
>     ↓                                         ├── Player chết?  → DEFEAT
>     ↓                                         └── Còn sống?     → PLAYER_TURN (lặp lại)
> ```

#### 🧠 Kiến thức Python học được

| Khái niệm | Giải quyết vấn đề gì |
|---|---|
| **Enum (State Machine)** | Quản lý trạng thái rõ ràng, không lẫn lộn |
| **random.random()** | Tính xác suất (chí mạng 15%, bỏ chạy 40%) |
| **Strategy Pattern** | Quái vật AI: chọn hành động dựa trên HP còn lại |
| **CombatResult class** | Gom kết quả (damage, crit, messages) vào 1 object |
| **early return** | `if not alive: return` — thoát sớm, code sạch hơn |

---

### ⭐ R3: KHO ĐỒ & VẬT PHẨM

#### ❓ Vấn đề cần giải quyết
> "Kho đồ cần: thêm/xóa/tìm/lọc/sắp xếp vật phẩm. Và muốn dùng tự nhiên: `len(inventory)`, `for item in inventory`"

#### ✅ Giải pháp: Magic Methods + List Comprehension

```python name=systems/inventory.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/systems/inventory.py#L72-L112
    def __len__(self) -> int:
        """len(inventory) → số vật phẩm"""
        return len(self._items)

    def __iter__(self):
        """for item in inventory: → duyệt từng vật phẩm"""
        return iter(self._items)

    def __contains__(self, item: Item) -> bool:
        """sword in inventory → kiểm tra có chứa không"""
        return item in self._items

    def __getitem__(self, index: int) -> Item:
        """inventory[0] → lấy vật phẩm đầu tiên"""
        return self._items[index]
```

> 🧠 **Vấn đề:** Tìm tất cả vũ khí, hoặc sắp xếp theo độ hiếm?
>
> **Giải pháp:** List comprehension + lambda:

```python name=systems/inventory.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/systems/inventory.py#L194-L274
    def get_by_type(self, item_type: ItemType) -> list[Item]:
        """Lọc vật phẩm theo loại"""
        return [item for item in self._items if item.item_type == item_type]

    def sort(self, method: SortMethod, reverse: bool = False) -> None:
        """Sắp xếp kho đồ"""
        sort_keys = {
            SortMethod.BY_NAME:   lambda item: item.name.lower(),
            SortMethod.BY_RARITY: lambda item: item.rarity.value,
            SortMethod.BY_PRICE:  lambda item: item.buy_price,
        }
        key_func = sort_keys.get(method)
        if key_func:
            self._items.sort(key=key_func, reverse=reverse)
```

#### 🧠 Kiến thức Python học được

| Khái niệm | Giải quyết vấn đề gì |
|---|---|
| **Magic methods** (`__len__`, `__iter__`, `__contains__`, `__getitem__`) | Dùng inventory như list Python gốc |
| **List comprehension** | `[x for x in list if condition]` — lọc 1 dòng, thay 5 dòng for+if+append |
| **lambda** | `lambda item: item.name` — hàm 1 dòng cho sort key |
| **isinstance()** | `isinstance(item, Equipment)` — phân loại object theo class |
| **Generator expression** | `sum(x.price for x in items)` — tính tổng không tạo list tạm |

---

### ⭐ R4: CỬA HÀNG (MUA / BÁN)

#### ❓ Vấn đề cần giải quyết
> "Khi mua hàng, nhiều thứ có thể sai: không đủ tiền, kho đầy, item không tồn tại. Làm sao xử lý an toàn?"

#### ✅ Giải pháp: Custom Exceptions + try/except

```python name=systems/shop.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/systems/shop.py#L29-L63
class ShopError(Exception):
    """Exception cơ bản cho cửa hàng."""
    pass

class InsufficientGoldError(ShopError):
    """Không đủ vàng."""
    def __init__(self, item_name: str, price: int, current_gold: int) -> None:
        self.item_name = item_name
        self.price = price
        self.current_gold = current_gold
        super().__init__(f"Not enough gold! Price: {price}, You have: {current_gold}")

class InventoryFullError(ShopError):
    """Kho đồ đầy."""
    pass
```

```python name=systems/shop.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/systems/shop.py#L115-L213
    def buy_item(self, player: Player, item_index: int) -> dict:
        try:
            # Kiểm tra đủ tiền
            if player.gold < price:
                raise InsufficientGoldError(item.name, price, player.gold)
            # Kiểm tra kho
            if player.is_inventory_full:
                raise InventoryFullError()

            # Thực hiện giao dịch
            player.spend_gold(price)
            player.add_item(bought_item)
            return {"success": True, "message": f"Bought {item.name}!"}

        except InsufficientGoldError as e:
            return {"success": False, "message": str(e), "error_type": "insufficient_gold"}
        except InventoryFullError as e:
            return {"success": False, "message": str(e), "error_type": "inventory_full"}
        except Exception as e:
            return {"success": False, "message": f"Unexpected: {e}"}
```

#### 🧠 Kiến thức Python học được

| Khái niệm | Giải quyết vấn đề gì |
|---|---|
| **Custom Exceptions** | Lỗi có ý nghĩa: `InsufficientGoldError` rõ hơn `ValueError` |
| **try / except** | Bắt lỗi → game không crash, trả thông báo thân thiện |
| **raise** | Ném lỗi có chủ đích khi điều kiện sai |
| **Exception hierarchy** | `ShopError → InsufficientGoldError` — bắt chung hoặc bắt riêng |
| **Transaction pattern** | Nếu add_item thất bại → hoàn tiền (rollback) |

---

### ⭐ R5: THẾ GIỚI & DI CHUYỂN

#### ❓ Vấn đề cần giải quyết
> "Bản đồ có 8 khu vực, kết nối với nhau. Làm sao biểu diễn?"

#### ✅ Giải pháp: Graph (Đồ thị) + Adjacency List

```
Village ──── Dark Forest ──┬── Crystal Cave ──── Ancient Temple ──── Shadow Realm
                           └── Haunted Ruins ──┬── Frozen Wasteland ──── Dragon Peak
                                               └──────────────────────── Dragon Peak
```

```python name=systems/world.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/systems/world.py#L128-L155
class WorldMap:
    """Bản đồ dạng đồ thị (graph)."""

    def __init__(self) -> None:
        self._areas: dict[str, Area] = {}                # Nodes
        self._connections: dict[str, set[str]] = {}      # Edges (adjacency list)
        self._discovered_areas: set[str] = set()         # Đã khám phá
        self._current_area_id: str = ""

    def connect_areas(self, area_id_1: str, area_id_2: str) -> None:
        """Kết nối 2 chiều."""
        self._connections[area_id_1].add(area_id_2)
        self._connections[area_id_2].add(area_id_1)

    def travel_to(self, area_id: str) -> tuple[bool, str]:
        """Di chuyển → đánh dấu khám phá."""
        is_new = area_id not in self._discovered_areas
        self._discovered_areas.add(area_id)
        # ...
```

#### 🧠 Kiến thức Python học được

| Khái niệm | Giải quyết vấn đề gì |
|---|---|
| **Graph (Đồ thị)** | Biểu diễn khu vực + kết nối — cấu trúc dữ liệu kinh điển |
| **set** | `_discovered_areas: set[str]` — không trùng, kiểm tra `in` nhanh O(1) |
| **Adjacency list** | `dict[str, set[str]]` — lưu các kết nối liền kề |
| **Tuple unpacking** | `min_lv, max_lv = level_range` — tách tuple thành biến |
| **Factory function** | `create_default_world()` — hàm tạo sẵn bản đồ mặc định |

---

### ⭐ R6: NHIỆM VỤ (QUEST)

#### ❓ Vấn đề cần giải quyết
> "Khi người chơi giết quái, tất cả quest liên quan phải tự cập nhật. Và GUI phải hiện thông báo."

#### ✅ Giải pháp: Observer Pattern + Callback

```python name=systems/quest_manager.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/systems/quest_manager.py#L29-L70
class QuestManager:
    def __init__(self) -> None:
        self._quests: dict[str, Quest] = {}
        # Observer: danh sách callback
        self._on_quest_complete_callbacks: list[Callable[[Quest], None]] = []

    def on_quest_complete(self, callback: Callable[[Quest], None]) -> None:
        """Đăng ký: gọi hàm này khi quest hoàn thành."""
        self._on_quest_complete_callbacks.append(callback)

    def _notify_complete(self, quest: Quest) -> None:
        """Khi quest xong → gọi TẤT CẢ hàm đã đăng ký."""
        for callback in self._on_quest_complete_callbacks:
            callback(quest)
```

#### 🧠 Kiến thức Python học được

| Khái niệm | Giải quyết vấn đề gì |
|---|---|
| **Observer Pattern** | QuestManager không cần biết GUI → tách biệt module |
| **Callable** | `Callable[[Quest], None]` — type hint cho hàm callback |
| **Dict comprehension** | `{status: count for status in QuestStatus}` — đếm quest theo trạng thái |
| **`@classmethod` (from_dict)** | Load quest từ dữ liệu đã save |

---

### ⭐ R7: LƯU / TẢI GAME

#### ❓ Vấn đề cần giải quyết
> "Lưu toàn bộ trạng thái game (player, vị trí, quest) ra file. File bị hỏng thì sao?"

#### ✅ Giải pháp: JSON + Context Manager + pathlib

```python name=systems/save_load.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/systems/save_load.py#L109-L158
    def save_game(self, save_name: str, game_data: dict) -> tuple[bool, str]:
        filepath = self._save_dir / f"{save_name}.json"
        save_data = {
            "save_name": save_name,
            "save_time": datetime.now().isoformat(),
            "game_data": game_data,
        }
        # Context manager: tự đóng file khi xong
        with open(filepath, "w", encoding="utf-8") as f:
            json.dump(save_data, f, indent=2, ensure_ascii=False)

    def load_game(self, save_name: str) -> dict:
        filepath = self._save_dir / f"{save_name}.json"
        if not filepath.exists():
            raise SaveFileNotFoundError(f"Save not found: {filepath}")
        try:
            with open(filepath, "r", encoding="utf-8") as f:
                save_data = json.load(f)
            return save_data["game_data"]
        except json.JSONDecodeError:
            raise CorruptedSaveError("Save file corrupted!")
```

#### 🧠 Kiến thức Python học được

| Khái niệm | Giải quyết vấn đề gì |
|---|---|
| **`with open()` (Context Manager)** | Tự đóng file — kể cả khi crash |
| **json.dump / json.load** | Python dict ↔ JSON file |
| **pathlib.Path** | `Path("saves") / "game.json"` — path an toàn cross-platform |
| **Path.glob("*.json")** | Tìm tất cả file save |
| **Custom exceptions** | `SaveFileNotFoundError`, `CorruptedSaveError` — lỗi rõ ràng |

---

## 📌 PHASE 4: TÍCH HỢP GUI (Integration)

#### ❓ Vấn đề cần giải quyết
> "Kết nối tất cả systems lại với nhau thông qua giao diện đồ họa."

#### ✅ Giải pháp: `GameApp` (Tkinter) — bộ điều phối trung tâm

```python name=gui/app.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/gui/app.py#L33-L91
class GameApp(tk.Tk):
    """GameApp LÀ 1 cửa sổ Tkinter — quản lý toàn bộ screens và game state."""

    def __init__(self) -> None:
        super().__init__()
        self.title(GAME_TITLE)
        self.geometry(f"{WINDOW_WIDTH}x{WINDOW_HEIGHT}")

        # Game state — kết nối TẤT CẢ systems
        self._player: Optional[Player] = None
        self._world: Optional[WorldMap] = None
        self._shop: Optional[ShopSystem] = None
        self._quest_manager: Optional[QuestManager] = None

        # Screen management — 7 màn hình
        self._screens: dict[str, tk.Frame] = {}
        self._create_screens()
        self.show_screen("main_menu")
```

```python name=gui/app.py url=https://github.com/minnhi09/python-rpg/blob/9980633b2fb5486a415a9b2ec57cb916cd5d0d37/gui/app.py#L144-L167
    def show_screen(self, screen_name: str) -> None:
        """Chuyển đổi screen: ẩn cũ → hiện mới."""
        if self._current_screen:
            self._screens[self._current_screen].pack_forget()  # Ẩn
        screen = self._screens.get(screen_name)
        screen.pack(fill=tk.BOTH, expand=True)                # Hiện
        self._current_screen = screen_name
        if hasattr(screen, "refresh"):
            screen.refresh()
```

---

## 📌 PHASE 5: KIỂM THỬ (Testing)

| Test gì | Cách test |
|---|---|
| Character nhận sát thương | `hero.take_damage(50)` → HP giảm đúng, không âm |
| Level up | `player.gain_xp(999)` → level tăng, chỉ số tăng |
| Mua không đủ tiền | `shop.buy_item(player, 0)` → trả `success: False` |
| Save/Load | Save → load → so sánh dữ liệu |
| Kho đồ đầy | Thêm 31 item → item thứ 31 bị từ chối |

---

## 📌 TỔNG KẾT: BẢNG MAPPING YÊU CẦU → CODE → KIẾN THỨC

| Yêu cầu game | File code | Kiến thức Python chính |
|---|---|---|
| **R0: Cấu hình** | `config.py`, `utils/helpers.py` | Biến, dict, list, tuple, type hints, hàm, import |
| **R1: Tạo nhân vật** | `models/character.py`, `models/player.py` | Class, `__init__`, self, @property, kế thừa, Enum, `super()` |
| **R2: Chiến đấu** | `systems/combat.py` | State Machine (Enum), random, Strategy Pattern, complex if/elif |
| **R3: Kho đồ** | `systems/inventory.py`, `models/item.py` | Magic methods, list comprehension, lambda, isinstance, generator |
| **R4: Cửa hàng** | `systems/shop.py` | Custom Exceptions, try/except/raise, Transaction Pattern |
| **R5: Thế giới** | `systems/world.py` | Graph, set, adjacency list, tuple unpacking, Factory function |
| **R6: Nhiệm vụ** | `systems/quest_manager.py` | Observer Pattern, Callable, dict comprehension, @classmethod |
| **R7: Lưu/Tải** | `systems/save_load.py` | File I/O, JSON, Context Manager (`with`), pathlib |
| **GUI** | `gui/app.py`, `gui/screens/*` | Tkinter, Frame switching, event handling, mainloop |

---

## 📌 THỨ TỰ PHÁT TRIỂN KHUYẾN NGHỊ

```
Sprint 1 (Tuần 1-2):  config.py → helpers.py → character.py → player.py
                       "Nền tảng: biến, hàm, class cơ bản"

Sprint 2 (Tuần 3-4):  monster.py → item.py → skill.py
                       "Kế thừa, Enum, @dataclass, ABC"

Sprint 3 (Tuần 5-6):  combat.py → inventory.py → shop.py
                       "Systems: state machine, list comprehension, exceptions"

Sprint 4 (Tuần 7-8):  world.py → quest_manager.py → save_load.py
                       "Nâng cao: graph, observer, file I/O, JSON"

Sprint 5 (Tuần 9-10): gui/* → main.py → tích hợp toàn bộ
                       "GUI Tkinter, ghép nối, hoàn thiện"
```

Mỗi sprint kết thúc bằng 1 **bản demo chạy được** — đúng tinh thần Agile! 🚀

Bạn muốn mình đi sâu vào sprint nào, hoặc giải thích chi tiết bất kỳ file/concept nào không?
