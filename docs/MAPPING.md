# Grimlord EventTap — mapping (0.1.0-beta)

`mapping.json` (LHFX v1.1, 12 rules -> 12 effect tags) for **Grimlord** (`pc-Grimlord`, Steam appid 1910860).

First-pass original design: each rule fires one LHFX effect on one hook (`on`, plus optional `when` condition and `cooldown_ms`/`mutex`). Edit in the LH Mapper / LH Editor; verify offline with `python -m lhmodengine validate mapping.json` and `python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run`.

## Rules

| # | event (`on`) | when | effect tag | effect name | bus | intensity | zone/fill | decay ms | cooldown ms | mutex |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `UE.Damage` | dir >= 0.5 | `GrimlordDamageDirectional` | Damage from a direction | CRITICAL_IMPACT | `clamp(0.35 + 0.65 * amount, 0.3, 1)` | Torso/`ux,0.2,uz` | 200 | 80 | damage |
| 2 | `UE.Damage` | dir < 0.5 | `GrimlordDamageNoDirection` | Damage no direction | CRITICAL_IMPACT | `clamp(0.35 + 0.65 * amount, 0.3, 1)` | Torso/`both` | 200 | 80 | damage |
| 3 | `UE.Death` | — | `GrimlordPlayerDeath` | Player death | PLAYER_VITALS | `clamp(0.4 + 0.4 * amount, 0.4, 0.8)` | Torso/`both` | 700 | 1500 | — |
| 4 | `UE.Heal` | — | `GrimlordDrinking` | Drinking (consumable) | PLAYER_VITALS | `0.20` | Torso/`both` | 500 | 400 | — |
| 5 | `UE.Shot` | side <= 0 | `GrimlordShotLeft` | Left hand shot | WEAPON_RECOIL | `clamp(0.35 + 0.5 * power, 0.3, 0.9)` | HandLeft/`front` | 110 | 40 | — |
| 6 | `UE.Shot` | side > 0 | `GrimlordShotRight` | Right hand shot | WEAPON_RECOIL | `clamp(0.35 + 0.5 * power, 0.3, 0.9)` | HandRight/`front` | 110 | 40 | — |
| 7 | `UE.Grab` | side <= 0 | `GrimlordGrabLeft` | Left hand grab | UI_FEEDBACK | `0.40` | HandLeft/`front` | 200 | 100 | — |
| 8 | `UE.Grab` | side > 0 | `GrimlordGrabRight` | Right hand grab | UI_FEEDBACK | `0.40` | HandRight/`front` | 200 | 100 | — |
| 9 | `UE.Slot` | front >= 0.5 | `GrimlordSlotFront` | Item moved to slot (front) | UI_FEEDBACK | `0.40` | Torso/`front` | 200 | 150 | — |
| 10 | `UE.Slot` | front < 0.5 | `GrimlordSlotBack` | Item moved to slot (back) | UI_FEEDBACK | `0.50` | Torso/`back` | 350 | 150 | — |
| 11 | `UE.Impact` | side <= 0 | `GrimlordImpactLeft` | Left hand impact | CRITICAL_IMPACT | `0.50` | HandLeft/`front` | 200 | 60 | damage |
| 12 | `UE.Impact` | side > 0 | `GrimlordImpactRight` | Right hand impact | CRITICAL_IMPACT | `0.50` | HandRight/`front` | 200 | 60 | damage |

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks | bus | tags |
|---|---|---|---|
| `GrimlordDamageDirectional` | `UE.Damage` | CRITICAL_IMPACT | damage, directional |
| `GrimlordDamageNoDirection` | `UE.Damage` | CRITICAL_IMPACT | damage |
| `GrimlordPlayerDeath` | `UE.Death` | PLAYER_VITALS | death |
| `GrimlordDrinking` | `UE.Heal` | PLAYER_VITALS | consumable, vitals |
| `GrimlordShotLeft` | `UE.Shot` | WEAPON_RECOIL | weapon, fire |
| `GrimlordShotRight` | `UE.Shot` | WEAPON_RECOIL | weapon, fire |
| `GrimlordGrabLeft` | `UE.Grab` | UI_FEEDBACK | interaction, grab |
| `GrimlordGrabRight` | `UE.Grab` | UI_FEEDBACK | interaction, grab |
| `GrimlordSlotFront` | `UE.Slot` | UI_FEEDBACK | inventory |
| `GrimlordSlotBack` | `UE.Slot` | UI_FEEDBACK | inventory |
| `GrimlordImpactLeft` | `UE.Impact` | CRITICAL_IMPACT | impact |
| `GrimlordImpactRight` | `UE.Impact` | CRITICAL_IMPACT | impact |
