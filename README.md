# 🐾 Cutesy Animal Trading Card Game — Game Design Document (GDD)

> **Purpose:** This document is the authoritative reference for the game's design, mechanics, and structure. It is optimized as a source-of-truth prompt context for future AI-assisted development.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Card Anatomy](#3-card-anatomy)
4. [Rarity System](#4-rarity-system)
5. [Card Styles & Finishes](#5-card-styles--finishes)
6. [Pack Types](#6-pack-types)
7. [Card Categories & Types](#7-card-categories--types)
8. [Abilities & Effects System](#8-abilities--effects-system)
9. [Status Effects](#9-status-effects)
10. [Example Cards](#10-example-cards)
11. [Art Style](#11-art-style)
12. [Core Gameplay Loop](#12-core-gameplay-loop)

---

## 1. Project Overview

A **collectible trading card game (TCG)** played online, centered on opening packs to collect cards featuring animals, items, food, and more. The primary gameplay loop is acquiring packs, opening them, and building a collection. Cards have unique abilities, varying rarities, and special visual finishes.

**Key differentiator:** Packs are themed by category (Animals, Items, Food, Mixed), each containing cards specific to that theme. This creates targeted collecting goals and themed set identities.

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js |
| Language | TypeScript |
| Styling | Tailwind CSS |

---

## 3. Card Anatomy

Every card has the following fields. All values are **creator-defined** (set manually, not procedurally generated).

```
Card {
  id:         string          // Unique identifier (e.g., "dog-poodle-001")
  name:       string          // Display name (e.g., "Poodle")
  type:       string          // Subtype within category (e.g., "Dog")
  category:   string          // Parent category (e.g., "Animal")
  pack:       string          // Source pack (e.g., "Animal Pack")
  health:     number          // HP value, set by creator
  rarity:     Rarity          // See Rarity System
  finish:     Finish[]        // Visual treatment(s) applied to the card
  image:      string          // Path/URL to 32-bit sprite asset
  abilities:  Ability[]       // Array of 1 or more abilities (attacks or passive effects)
}
```

### Field Notes

- **health** — Set by the creator based on feel and balance. No formula required.
- **type** — A subcategory within the card's parent category (e.g., "Dog" is a type under the "Animal" category).
- **abilities** — Every card has at least one ability. Abilities may deal damage, apply effects, or both. See Section 8.
- **image** — 32-bit pixel art sprite, created by the creator, collaborators, or AI generation.

---

## 4. Rarity System

Rarity determines how frequently a card appears in packs and is directly linked to which visual finishes the card can have.

| Rarity Tier | Label | Drop Rate (approximate) | Eligible Finishes |
|---|---|---|---|
| 1 | **Common** | Very High | Standard only |
| 2 | **Uncommon** | High | Standard, minor sheen |
| 3 | **Rare** | Medium | Foil, Holo, Shiny, or combinations |
| 4 | **Super Rare** | Low | All Rare finishes + Full Art eligible |
| 5 | **Hyper Rare** | Very Low | Full Art, guaranteed special finish |

> **Rule:** Rarity is set manually per card by the creator. A Rare card will always have at least one special finish. Full Art is reserved for Super Rare and Hyper Rare.

---

## 5. Card Styles & Finishes

Finishes are the visual treatment applied to a card's surface. Multiple finishes can be combined on a single card.

| Finish | Description |
|---|---|
| **Standard** | No special treatment. Base card art only. |
| **Foil** | Metallic foil overlay on non-art regions of the card. |
| **Holo** | Holographic rainbow shimmer effect across the card. |
| **Shiny** | Bright, glossy, oversaturated version of the card art. |
| **Full Art** | The card's artwork bleeds to the edges, covering the entire card face. Reserved for Super Rare / Hyper Rare. |

### Finish Combinations (Examples)

- `Foil + Holo` — Metallic border with rainbow shimmer
- `Holo + Shiny` — Vibrant art with holographic overlay
- `Full Art + Holo` — Full-bleed art with holographic shimmer (top-tier card)

---

## 6. Pack Types

Packs are the primary acquisition mechanic. Each pack type contains only cards belonging to its theme. Mixed Packs are the exception.

| Pack Name | Contents |
|---|---|
| **Animal Pack** | Cards featuring real and fantastical animals (dogs, cats, birds, etc.) |
| **Item Pack** | Cards featuring objects, tools, accessories, and artifacts |
| **Food Pack** | Cards featuring foods, drinks, ingredients, and meals |
| **Mixed Pack** | Cards drawn from any and all categories |

### Pack Design Rules

- Each themed pack (Animal, Item, Food) only pulls from its own card pool.
- Rarity drop rates remain consistent across all pack types.
- Mixed Packs may have slightly adjusted rates to account for the larger pool.

---

## 7. Card Categories & Types

Cards are organized by **Category** (matches the pack theme) and **Type** (specific subcategory within that category).

### Animal Category

| Type | Examples |
|---|---|
| Dog | Poodle, Beagle, Corgi, Husky |
| Cat | Persian, Tabby, Siamese, Maine Coon |
| Bird | Parrot, Penguin, Owl, Flamingo |
| Big Cat | Lion, Tiger, Cheetah, Leopard |
| Reptile | Gecko, Chameleon, Iguana, Crocodile |
| Aquatic | Dolphin, Octopus, Clownfish, Shark |
| *(Expandable)* | New types added per set/expansion |

### Item Category

| Type | Examples |
|---|---|
| Tool | Hammer, Wrench, Shovel |
| Accessory | Hat, Glasses, Bow Tie |
| Weapon | Sword, Bow, Staff |
| *(Expandable)* | |

### Food Category

| Type | Examples |
|---|---|
| Fruit | Apple, Watermelon, Strawberry |
| Meal | Pizza, Ramen, Burger |
| Dessert | Ice Cream, Cake, Cookie |
| Drink | Smoothie, Lemonade, Tea |
| *(Expandable)* | |

---

## 8. Abilities & Effects System

### Ability Structure

```
Ability {
  name:       string          // Display name (e.g., "Growl", "Bite")
  damage:     number          // Damage dealt. 0 if the ability is effect-only.
  effect:     Effect | null   // Optional status effect applied to the target
  target:     "opponent" | "self"  // Who the effect is applied to
  description: string         // Human-readable flavor/rules text
}
```

### Ability Rules

- Every card has **one or more** abilities.
- An ability can deal **damage only**, **apply an effect only**, or **both**.
- Abilities are **unique per card** — no two cards share the exact same ability (though similar archetypes are allowed).
- Abilities are creator-defined. There is no procedural generation.

### Damage + Effect Combinations

| Scenario | Damage | Effect |
|---|---|---|
| Pure Damage | > 0 | null |
| Pure Effect | 0 | Status Effect |
| Damage + Effect | > 0 | Status Effect |

---

## 9. Status Effects

Status effects are applied by abilities and affect gameplay. This list is expandable.

| Effect Name | Description | Mechanic |
|---|---|---|
| **Frightened** | The target is scared and may fail to act. | Target's attacks have a 50% chance to miss on their next turn. |
| *(More TBD)* | Effects will be added as cards are designed. | |

### Effect Design Notes

- Effects are named thematically to match the card's animal/item/food identity.
- Effects should have clear, simple mechanics that can be expressed in a single sentence.
- New effects should be documented here before being added to any card.

---

## 10. Example Cards

### Example 1 — Poodle

```
Name:     Poodle
Type:     Dog
Category: Animal
Pack:     Animal Pack
Health:   100
Rarity:   Rare
Finish:   Holo
Image:    /sprites/animals/dog/poodle.png

Abilities:
  [1] Growl
      Damage: 0
      Effect: Frightened (applied to opponent's active card)
      Description: "The Poodle barks fiercely. The opponent's fighter is now Frightened — their next attack has a 50% chance to miss."

  [2] Bite
      Damage: 30
      Effect: null
      Description: "The Poodle lunges and bites. Deals 30 damage."
```

---

## 11. Art Style

- **Style:** 32-bit pixel art
- **Goal:** Simple enough to produce at scale, detailed enough to be expressive and charming.
- **Creators:** Lead creator, collaborator (girlfriend), or AI-generated (as needed).
- **Format:** PNG with transparent background, consistent sprite canvas size (TBD per card template).
- **Tone:** Cute, colorful, and friendly. Not scary or overly realistic.

---

## 12. Core Gameplay Loop

```
1. Player acquires a Pack (Animal, Item, Food, or Mixed)
2. Player opens the Pack — cards are revealed one by one
3. Cards are added to the Player's Collection
4. Players can collect duplicates of any card
5. Some cards are significantly rarer than others, driving replayability
6. Special finishes (Foil, Holo, Full Art, etc.) add visual variety even for the same card
```

> **Note:** Active battling / PvP mechanics are not defined in this version of the GDD. This document covers the collection and card design systems. Battle rules should be added as a separate section when designed.

---

*Last updated: 6-1-26*
*Version: 0.1 — Initial Draft*