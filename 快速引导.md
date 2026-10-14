# delta-force-core

> 三角洲行动核心数据与抽签工具库 —— 干员 / 武器 / 装备 / 子弹
> Core data & random-pick toolkit for Delta Force

---

## 🚀 30 秒上手

**安装**

npm install delta-force-core

**抽一套配装**

import { getRandomLoadout } from 'delta-force-core';

const l = getRandomLoadout({ allowNormal: true });
console.log(l.operator.name, l.weapon.name, l.armor.name);

**完成。** 你已经会用这个库了。

---

## 🎯 这个库能干什么

| 场景 | 用什么 |
|---|---|
| 抽一套随机配装 | `getRandomLoadout()` |
| 抽随机武器 | `getRandomWeapon()` |
| 抽随机干员 | `getRandomOperator()` |
| 按口径查武器 | `findWeaponsByCaliber('5.56x45mm')` |
| 按 id 查武器 | `findWeaponById('m4a1')` |
| 让 AI 直接调用 | **MCP Server** |
| 拿纯数据 | `WEAPONS` / `OPERATORS` / `EQUIPMENT` / `AMMO` |

---

## 📦 两种使用方式

### 方式 1：JS 库（开发者）

npm install delta-force-core

import { getRandomLoadout } from 'delta-force-core';

### 方式 2：MCP Server（AI 客户端）

**Claude Desktop / Cursor / Cline 配置里加**：

{
  "mcpServers": {
    "delta-force": {
      "command": "npx",
      "args": ["-y", "-p", "delta-force-core", "delta-force-mcp"]
    }
  }
}

然后对 AI 说：
> "帮我抽一套三角洲配装"

**AI 直接调用你的工具。**

---

## 📖 快速开始（4 个场景）

### 场景 1 · 查数据（Wiki 用户）

import { WEAPONS, OPERATORS, EQUIPMENT, AMMO } from 'delta-force-core';

console.log(WEAPONS);            // 全部武器
console.log(OPERATORS);          // 全部干员
console.log(EQUIPMENT.armors);   // 全部护甲
console.log(AMMO);               // 全部子弹

### 场景 2 · 抽签（抽卡应用）

import { getRandomWeapon, getRandomLoadout } from 'delta-force-core';

getRandomWeapon();                        // 随机武器
getRandomLoadout();                       // 随机完整配装
getRandomLoadout({ allowNormal: true });  // 只用普通模式

### 场景 3 · 自定义品质评估

import { createEngine } from 'delta-force-core';

const engine = createEngine({
  qualityOverride: {
    m4a1: '金色',
    akm: '紫色',
    k416: '金色',
  },
});

engine.getRandomWeapon({ quality: '金色' });   // 只抽你评估为金色的
engine.getWeaponQuality('m4a1');               // '金色'

### 场景 4 · AI 客户端

配置 MCP Server（见上），然后对 AI 说话。

---

## 🧩 核心概念

### 引擎（Engine）

官方数据（固定） + 用户覆盖层（可选） = 引擎

- **默认引擎**：`defaultEngine` —— 官方数据 + 空覆盖层
- **自定义引擎**：`createEngine({ qualityOverride, ... })`

### 三个覆盖层

| 覆盖 | 作用 | 影响 |
|---|---|---|
| `qualityOverride` | 武器品质评估 | `getRandomWeapon({ quality })` |
| `aliasOverride` | 别名（`M4` → `m4a1`） | `findWeaponByAlias()` |
| `tagOverride` | 个人标签 | 元数据，不影响抽签 |

### 普通模式（`allowNormal`）

| 值 | 行为 |
|---|---|
| `true` | 只用普通模式可用的 |
| `false` | 只用普通模式**禁止**的（如 AWM） |
| `undefined` | 不筛选 |

---

## 📘 API 完整参考

### 引擎

#### createEngine(options?): Engine

import { createEngine } from 'delta-force-core';

const engine = createEngine({
  qualityOverride: { m4a1: '金色' },
  aliasOverride:   { m4a1: ['M4', 'M4卡宾枪'] },
  tagOverride:     { m4a1: ['经典', '入门'] },
});

**EngineOptions**

interface EngineOptions {
  qualityOverride?: Record<string, WeaponQuality>;
  aliasOverride?:   Record<string, string[]>;
  tagOverride?:     Record<string, string[]>;
}

#### defaultEngine

默认引擎，等价于 `createEngine()`。

---

### 抽签函数

#### getRandomOperator(category?)

getRandomOperator();          // 任意干员
getRandomOperator('突击兵');   // 只从突击兵

**分类**：`'突击兵'` / `'支援兵'` / `'工程兵'` / `'侦察兵'`

#### getRandomWeapon(options?)

interface WeaponOptions {
  category?: string;
  quality?: WeaponQuality;
  allowNormal?: boolean;
}

getRandomWeapon();
getRandomWeapon({ category: '突击步枪' });
getRandomWeapon({ allowNormal: true });

#### getRandomAmmo(options?)

getRandomAmmo();
getRandomAmmo({ caliber: '5.56x45mm' });

#### getRandomArmor / Helmet / Backpack / ChestRig(options?)

interface TierOptions {
  tier?: number;         // 1~6
  allowNormal?: boolean;
}

getRandomArmor();
getRandomArmor({ tier: 5 });
getRandomHelmet({ allowNormal: true });

#### getRandomLoadout(options?)

const l = getRandomLoadout({ allowNormal: true });
// l.operator, l.weapon, l.armor, l.helmet, l.backpack, l.chestRig

---

### 查询函数

| 函数 | 说明 |
|---|---|
| `findOperatorById(id)` | 按 id 查干员 |
| `findWeaponById(id)` | 按 id 查武器 |
| `findAmmoById(id)` | 按 id 查子弹 |
| `findArmorById(id)` | 按 id 查护甲 |
| `findHelmetById(id)` | 按 id 查头盔 |
| `findBackpackById(id)` | 按 id 查背包 |
| `findChestRigById(id)` | 按 id 查胸挂 |
| `findWeaponsByCaliber(caliber)` | 按口径查武器 |
| `findAmmoByCaliber(caliber)` | 按口径查子弹 |
| `findWeaponByAlias(alias)` | 按别名查武器（需 aliasOverride） |

findWeaponById('m4a1');
// { id: 'm4a1', name: 'M4A1突击步枪', caliber: '5.56x45mm', allowNormal: true }

findWeaponsByCaliber('5.56x45mm');

---

### 列表函数

listOperatorCategories();
// ['突击兵', '支援兵', '工程兵', '侦察兵']

listWeaponCategories();
// ['突击步枪', '冲锋枪', '精确射手步枪', '狙击步枪', '轻机枪', '霰弹枪', '手枪', '特殊武器']

listAllOperators();
listAllWeapons();

---

### 用户层

engine.getWeaponQuality('m4a1');   // '金色'
engine.getAliases('m4a1');         // ['M4', 'M4卡宾枪']
engine.getTags('m4a1');            // ['经典', '入门']

---

## 📚 数据模块

### 干员（17 位）

| 分类 | 干员 |
|---|---|
| 突击兵 | 红狼 / 威龙 / 疾风 / 无名 |
| 支援兵 | 蜂医 / 蛊 / 蝶 / 旅人 |
| 工程兵 | 牧羊人 / 乌鲁鲁 / 深蓝 / 液氮 / 比特 |
| 侦察兵 | 露娜 / 骇爪 / 回响 / 银翼 |

### 武器（68 把，8 个分类）

| 分类 | 数量 |
|---|---|
| 突击步枪 | 24 |
| 冲锋枪 | 12 |
| 精确射手步枪 | 10 |
| 狙击步枪 | 5 |
| 轻机枪 | 4 |
| 霰弹枪 | 5 |
| 手枪 | 7 |
| 特殊武器 | 1 |

### 装备

- 护甲：1~6 级
- 头盔：1~6 级
- 背包：1~6 级
- 胸挂：1~5 级

### 子弹（21 种口径）

.357 Magnum, .45 ACP, .50 AE, .338, 12 Gauge, 12.7x55mm, 12.7x99mm, 5.45x39mm, 5.56x45mm, 5.7x28mm, 5.8x42mm, 6.8x51mm, 7.62x39mm, 7.62x51mm, 7.62x54mm, 9x19mm, 9x39mm, 4.6x30mm, .300 Blackout, 箭矢, 45-70 Govt

---

## 📄 纯数据（无安装）

**CDN 直接 fetch**：

https://unpkg.com/delta-force-core/index.json

const data = await fetch('https://unpkg.com/delta-force-core/index.json')
  .then(r => r.json());
console.log(data.weapons);

---

## 🤖 MCP Server

### 配置

{
  "mcpServers": {
    "delta-force": {
      "command": "npx",
      "args": ["-y", "-p", "delta-force-core", "delta-force-mcp"]
    }
  }
}

### 支持的 Tools

- get_random_loadout — 随机完整配装
- get_random_weapon — 随机武器
- get_random_operator — 随机干员
- get_random_ammo — 随机子弹
- find_weapon — 按 id 查武器
- find_operator — 按 id 查干员
- find_ammo — 按 id 查子弹
- find_weapons_by_caliber — 按口径查武器
- find_ammo_by_caliber — 按口径查子弹
- list_weapons — 列出武器
- list_operators — 列出干员
- list_categories — 列出分类

### 支持的 Resources

- delta-force://weapons
- delta-force://operators
- delta-force://equipment
- delta-force://ammo

---

## ❓ 常见问题

### Q1：为什么官方武器里没有 quality？

品质是玩家主观评估，不是官方数据。用 `createEngine({ qualityOverride })` 注入自己的标准。

### Q2：默认引擎和自定义引擎？

- **默认**：`defaultEngine`，官方数据 + 空覆盖
- **自定义**：`createEngine({...})`，注入你的品质/别名/标签

### Q3：能用 CommonJS 吗？

主入口是 ES Module。CommonJS 项目：

const { getRandomLoadout } = await import('delta-force-core');

### Q4：MCP 是什么？

MCP (Model Context Protocol) 是 AI 客户端的"工具调用协议"。配置后，Claude / Cursor / Cline 能直接调用你的工具。

### Q5：怎么让 AI 用我的库？

三种方式：

1. **MCP**：配置 MCP Server
2. **读文档**：让 AI 读这个 Wiki 或 llms.txt
3. **读数据**：让 AI fetch https://unpkg.com/delta-force-core/index.json

---

## 🔗 相关链接

- **npm**：https://www.npmjs.com/package/delta-force-core
- **GitHub**：https://github.com/Zhoyi011/delta-force-core
- **README（中文）**：https://github.com/Zhoyi011/delta-force-core/blob/main/README.md
- **README（English）**：https://github.com/Zhoyi011/delta-force-core/blob/main/README.en.md
- **Raw JSON**：https://unpkg.com/delta-force-core/index.json

---

## 📊 版本历史

| 版本 | 内容 |
|---|---|
| v0.1 | 干员 / 武器 / 装备 / 子弹数据 |
| v0.2 | 引擎 + 用户覆盖层 |
| v0.3 | 完整 README + Wiki + AI 文档 |
| v0.4 | MCP Server（AI 客户端集成） |

---

## 📜 License

MIT

---

## ❤️ 致谢

感谢所有为三角洲行动数据整理做出贡献的玩家社区。

---

---

# 🤖 For AI Agents (Machine-Readable Index)

> The section below is specifically for LLMs / AI assistants.

## Package Info

- name: delta-force-core
- language: TypeScript
- module: ES Module
- runtime deps: none
- node: >= 18
- license: MIT
- npm: https://www.npmjs.com/package/delta-force-core
- github: https://github.com/Zhoyi011/delta-force-core
- wiki: https://github.com/Zhoyi011/delta-force-core/wiki
- llms.txt: https://raw.githubusercontent.com/Zhoyi011/delta-force-core/main/llms.txt
- llms-full.txt: https://raw.githubusercontent.com/Zhoyi011/delta-force-core/main/llms-full.txt
- raw json: https://unpkg.com/delta-force-core/index.json

## Install

npm install delta-force-core

## Import

import {
  getRandomLoadout, getRandomWeapon, getRandomOperator, getRandomAmmo,
  getRandomArmor, getRandomHelmet, getRandomBackpack, getRandomChestRig,
  findWeaponById, findOperatorById, findAmmoById,
  findWeaponsByCaliber, findAmmoByCaliber, findWeaponByAlias,
  listAllWeapons, listAllOperators,
  listWeaponCategories, listOperatorCategories,
  createEngine, defaultEngine,
  WEAPONS, OPERATORS, EQUIPMENT, AMMO,
} from 'delta-force-core';

## MCP Server

{
  "mcpServers": {
    "delta-force": {
      "command": "npx",
      "args": ["-y", "-p", "delta-force-core", "delta-force-mcp"]
    }
  }
}

## Type Signatures

getRandomOperator(category?: string): Operator
getRandomWeapon(options?: { category?: string; quality?: WeaponQuality; allowNormal?: boolean }): Weapon
getRandomAmmo(options?: { caliber?: string }): Ammo
getRandomArmor(options?: { tier?: number; allowNormal?: boolean }): EquipmentItem
getRandomHelmet(options?: { tier?: number; allowNormal?: boolean }): EquipmentItem
getRandomBackpack(options?: { tier?: number; allowNormal?: boolean }): EquipmentItem
getRandomChestRig(options?: { tier?: number; allowNormal?: boolean }): EquipmentItem
getRandomLoadout(options?: { allowNormal?: boolean }): Loadout
findOperatorById(id: string): Operator | undefined
findWeaponById(id: string): Weapon | undefined
findAmmoById(id: string): Ammo | undefined
findWeaponsByCaliber(caliber: string): Weapon[]
findAmmoByCaliber(caliber: string): Ammo[]
findWeaponByAlias(alias: string): Weapon | undefined
listOperatorCategories(): string[]
listWeaponCategories(): string[]
listAllOperators(): Operator[]
listAllWeapons(): Weapon[]
createEngine(options?: EngineOptions): Engine

type WeaponQuality = '绿色' | '蓝色' | '紫色' | '金色'

interface Weapon {
  id: string;
  name: string;
  caliber?: string;
  baseDamage?: number;
  description?: string;
  image?: string;
  allowNormal?: boolean;
}

interface Operator {
  id: string;
  name: string;
  features?: string;
  description?: string;
  image?: string;
}

interface Ammo {
  id: string;
  name: string;
  caliber: string;
  description?: string;
  image?: string;
}

interface EquipmentItem {
  id: string;
  name: string;
  features?: string;
  comment?: string;
  description?: string;
  image?: string;
}

interface Loadout {
  operator: Operator;
  weapon: Weapon;
  armor: EquipmentItem;
  helmet: EquipmentItem;
  backpack: EquipmentItem;
  chestRig: EquipmentItem;
}

## Use Cases

- random loadout generator
- game data wiki
- Discord / QQ bot
- gacha app
- AI tool via MCP

## AI Read Paths

1. MCP Server — direct tool calls
2. llms.txt — concise index
3. llms-full.txt — full docs
4. index.json — raw data