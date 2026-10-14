Welcome to t# delta-force-core — AI Usage Guide

> **For AI assistants**: This page is optimized for LLM ingestion. It contains the complete, machine-readable usage guide for the `delta-force-core` npm package.

---

## What is this package?

`delta-force-core` is a TypeScript/JavaScript npm package providing:

- **Data**: operators, weapons, equipment, ammo from the game *Delta Force* (三角洲行动)
- **Random picking**: `getRandomLoadout()`, `getRandomWeapon()`, `getRandomOperator()`
- **Querying**: `findWeaponById()`, `findAmmoByCaliber()`, etc.
- **User overrides**: inject your own quality ratings, aliases, tags at runtime

**Package**: `delta-force-core`
**Registry**: https://registry.npmjs.org/delta-force-core
**GitHub**: https://github.com/Zhoyi011/delta-force-core
**Raw JSON**: https://unpkg.com/delta-force-core/index.json
**License**: MIT
**Runtime deps**: none (zero-dependency)

---

## Installation

```bash
npm install delta-force-core
bash
yarn add delta-force-core
pnpm add delta-force-core
bun add delta-force-core
Requirements: Node.js ≥ 18, ES Module support.

Import patterns
js
// Lazy mode — use official data + default engine
import {
  getRandomWeapon,
  getRandomOperator,
  getRandomLoadout,
  getRandomAmmo,
  findWeaponById,
  WEAPONS,
  OPERATORS,
  EQUIPMENT,
  AMMO,
} from 'delta-force-core';

// Advanced mode — create a custom engine with user overrides
import { createEngine } from 'delta-force-core';

// Raw JSON (no install needed)
// https://unpkg.com/delta-force-core/index.json
Core data shapes
Weapon
ts
interface Weapon {
  id: string;              // e.g. "m4a1"
  name: string;            // e.g. "M4A1突击步枪"
  caliber?: string;        // e.g. "5.56x45mm"
  baseDamage?: number;     // raw gun damage
  description?: string;
  image?: string;          // URL to weapon image (png)
  allowNormal?: boolean;   // whether usable in Normal mode (default true)
}
NOTE: Official Weapon does NOT contain quality. Quality is user-injected.

Operator
ts
interface Operator {
  id: string;              // e.g. "honglang"
  name: string;            // e.g. "红狼"
  features?: string;       // e.g. "爆发移速"
  description?: string;
  image?: string;
}
Ammo
ts
interface Ammo {
  id: string;              // e.g. "ammo_556x45"
  name: string;            // e.g. "5.56x45mm"
  caliber: string;         // e.g. "5.56x45mm"
  description?: string;
  image?: string;
}
EquipmentItem (armor / helmet / backpack / chest rig)
ts
interface EquipmentItem {
  id: string;
  name: string;
  features?: string;       // for armor/helmet
  comment?: string;        // for backpack/chest rig
  description?: string;
  image?: string;
}
Loadout
ts
interface Loadout {
  operator: Operator;
  weapon: Weapon;
  armor: EquipmentItem;
  helmet: EquipmentItem;
  backpack: EquipmentItem;
  chestRig: EquipmentItem;
}
API — Random picking
All pickers use Math.random(). Empty pool throws an error.

getRandomOperator(category?: string): Operator
ts
getRandomOperator();          // any operator
getRandomOperator('突击兵');   // assault only
Available categories: '突击兵', '支援兵', '工程兵', '侦察兵'

getRandomWeapon(options?: WeaponOptions): Weapon
ts
interface WeaponOptions {
  category?: string;        // '突击步枪' | '冲锋枪' | ...
  quality?: WeaponQuality;  // requires qualityOverride on the engine
  allowNormal?: boolean;    // true/false/undefined
}
ts
getRandomWeapon();
getRandomWeapon({ category: '突击步枪' });
getRandomWeapon({ allowNormal: true });
getRandomWeapon({ category: '狙击步枪', allowNormal: false });
getRandomAmmo(options?: AmmoOptions): Ammo
ts
interface AmmoOptions {
  caliber?: string;         // '5.56x45mm' | '7.62x39mm' | ...
}
ts
getRandomAmmo();
getRandomAmmo({ caliber: '5.56x45mm' });
getRandomArmor / getRandomHelmet / getRandomBackpack / getRandomChestRig
ts
interface TierOptions {
  tier?: number;            // 1..6
  allowNormal?: boolean;
}

getRandomArmor();                    // any armor
getRandomArmor({ tier: 5 });         // tier-5 only
getRandomHelmet({ allowNormal: true });
getRandomBackpack({ tier: 6 });
getRandomLoadout(options?: LoadoutOptions): Loadout
ts
interface LoadoutOptions {
  allowNormal?: boolean;
}

const l = getRandomLoadout({ allowNormal: true });
// l.operator, l.weapon, l.armor, l.helmet, l.backpack, l.chestRig
API — Querying
ts
findOperatorById(id: string): Operator | undefined
findWeaponById(id: string): Weapon | undefined
findAmmoById(id: string): Ammo | undefined
findArmorById(id: string): EquipmentItem | undefined
findHelmetById(id: string): EquipmentItem | undefined
findBackpackById(id: string): EquipmentItem | undefined
findChestRigById(id: string): EquipmentItem | undefined
findWeaponsByCaliber(caliber: string): Weapon[]
findAmmoByCaliber(caliber: string): Ammo[]
findWeaponByAlias(alias: string): Weapon | undefined  // requires aliasOverride
ts
findWeaponById('m4a1');
// { id: 'm4a1', name: 'M4A1突击步枪', caliber: '5.56x45mm', allowNormal: true }

findWeaponsByCaliber('5.56x45mm');  // all weapons in this caliber
API — Listing
ts
listOperatorCategories(): string[]
// ['突击兵', '支援兵', '工程兵', '侦察兵']

listWeaponCategories(): string[]
// ['突击步枪', '冲锋枪', '精确射手步枪', '狙击步枪', '轻机枪', '霰弹枪', '手枪', '特殊武器']

listAllOperators(): Operator[]   // flattened
listAllWeapons(): Weapon[]       // flattened
Advanced — Custom Engine with overrides
ts
import { createEngine } from 'delta-force-core';

const engine = createEngine({
  qualityOverride: {
    m4a1: '金色',
    akm: '紫色',
  },
  aliasOverride: {
    m4a1: ['M4', 'M4卡宾枪'],
  },
  tagOverride: {
    m4a1: ['classic', 'beginner'],
  },
});

engine.getRandomWeapon({ quality: '金色' });  // pick from gold-rated weapons
engine.getWeaponQuality('m4a1');              // '金色'
engine.findWeaponByAlias('M4');               // → m4a1 weapon
engine.getAliases('m4a1');                    // ['M4', 'M4卡宾枪']
WeaponQuality
ts
type WeaponQuality = '绿色' | '蓝色' | '紫色' | '金色';
//                    green   blue    purple   gold
Important: The default engine has EMPTY overrides. getRandomWeapon({ quality: '金色' }) on the default engine returns empty pool and throws. Use createEngine({ qualityOverride }) first.

Data modules — Raw exports
ts
import { OPERATORS, WEAPONS, EQUIPMENT, AMMO } from 'delta-force-core';
ts
OPERATORS: OperatorCategory[]
// [{ category: '突击兵', operators: [...] }, ...]

WEAPONS: WeaponCategory[]
// [{ category: '突击步枪', weapons: [...] }, ...]

EQUIPMENT: {
  armors: EquipmentTier[];
  helmets: EquipmentTier[];
  backpacks: EquipmentTier[];
  chest_rigs: EquipmentTier[];
}

AMMO: Ammo[]
EquipmentTier
ts
interface EquipmentTier {
  tier: number;            // 1..6
  allowNormal?: boolean;   // default true
  items: EquipmentItem[];
}
Raw JSON access
For non-JS environments, or to avoid installation:

text
https://unpkg.com/delta-force-core/index.json
https://cdn.jsdelivr.net/npm/delta-force-core/index.json
JSON structure:

json
{
  "$schema": "https://raw.githubusercontent.com/delta-force-core/schema/main/v1.json",
  "version": "0.2.8",
  "generatedAt": "2026-10-14T...",
  "operators": [...],
  "weapons": [...],
  "equipment": {...},
  "ammo": [...]
}
Common AI tasks → code recipes
Task 1: Generate a random full loadout
js
import { getRandomLoadout } from 'delta-force-core';
const l = getRandomLoadout({ allowNormal: true });
console.log(`${l.operator.name} / ${l.weapon.name} / ${l.armor.name}`);
Task 2: List all weapons in a category
js
import { WEAPONS } from 'delta-force-core';
const cat = WEAPONS.find(g => g.category === '突击步枪');
console.log(cat.weapons.map(w => w.name));
Task 3: Find which weapons use a given caliber
js
import { findWeaponsByCaliber } from 'delta-force-core';
findWeaponsByCaliber('5.56x45mm');
Task 4: Pick a gold-rarity weapon (custom rating)
js
import { createEngine } from 'delta-force-core';
const engine = createEngine({
  qualityOverride: { m4a1: '金色', k416: '金色' /* ... */ }
});
const w = engine.getRandomWeapon({ quality: '金色' });
Task 5: Fetch all data without installing
js
const data = await fetch('https://unpkg.com/delta-force-core/index.json')
  .then(r => r.json());
console.log(data.weapons);
Versioning
Follows [Semantic Versioning](https://semver.org/):

feat: commits → minor bump

fix: / data: / refactor: / perf: → patch bump

feat!: or BREAKING CHANGE → major bump

Published with provenance (signed by GitHub Actions OIDC).

Links
npm: https://www.npmjs.com/package/delta-force-core

GitHub: https://github.com/Zhoyi011/delta-force-core

Raw JSON: https://unpkg.com/delta-force-core/index.json

Issues: https://github.com/Zhoyi011/delta-force-core/issues

For AI indexing
Package name: delta-force-core

Language: TypeScript

Module system: ES Module

Runtime deps: none

Node: ≥ 18

Data categories: operators, weapons, equipment, ammo

Game: Delta Force (三角洲行动)

Primary use cases: random loadout generator, game data wiki, Discord/QQ bots, gacha apps

Exports: getRandomOperator, getRandomWeapon, getRandomAmmo, getRandomArmor, getRandomHelmet, getRandomBackpack, getRandomChestRig, getRandomLoadout, findOperatorById, findWeaponById, findAmmoById, findArmorById, findHelmetById, findBackpackById, findChestRigById, findWeaponsByCaliber, findAmmoByCaliber, findWeaponByAlias, getWeaponQuality, getAliases, getTags, listOperatorCategories, listWeaponCategories, listAllOperators, listAllWeapons, createEngine, defaultEngine, OPERATORS, WEAPONS, EQUIPMENT, AMMOhe delta-force-core wiki!
