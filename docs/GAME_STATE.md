# Aeneid Trail — Core Game State Definition

**Locked in Phase 1 — Foundation**  
**Expanded in Phase 2 — Narrative Skeleton**  
Last updated: 2026-07-21

All game logic operates on a single serializable `GameState` object.  
Content (events, choices, text) is data-driven and separate from the state engine.

---

## Primary Resources (Oregon Trail DNA)

| Key          | Type    | Description                                      | Notes |
|--------------|---------|--------------------------------------------------|-------|
| `men`        | number  | Surviving Trojan warriors and able-bodied men    | Can die in events, disease, battle, storms |
| `ships`      | number  | Seaworthy vessels                                | Lost to storms, fire, grounding |
| `supplies`   | number  | Food, water, general provisions (units)          | Drain per travel leg + events |
| `morale`     | number  | Collective will / hope (0–100)                   | Affects event outcomes, desertion risk |

## Secondary Stats

| Key              | Type    | Description                                      |
|------------------|---------|--------------------------------------------------|
| `piety`          | number  | Favor with the gods / sense of duty (0–100)      | Influences divine events, omens |
| `junoHostility`  | number  | Juno’s ongoing anger (starts high)               | Increases storm / misfortune chance |
| `venusFavor`     | number  | Support from Venus (Aeneas’ mother)              | Can mitigate disasters |
| `health`         | number  | Aeneas’ personal condition (0–100)               | Rarely critical until late |

## Party Members

Named companions tracked individually. Death is permanent and should feel significant.

```ts
interface Companion {
  id: string;
  name: string;
  status: "alive" | "dead" | "missing";
  role: string;
}
```

**Core party (early game):**
- Anchises (father) — dies in Sicily (Chapter 3)
- Ascanius / Iulus (son)
- Creusa (wife) — lost in Troy
- Achates (loyal lieutenant)

Later companions may be added or noted via flags (Pallas, etc.).
