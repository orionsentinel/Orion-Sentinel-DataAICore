# ha-energy-automation

Production-grade Home Assistant energy automation for a Dutch household:

| Hardware | Status |
|---|---|
| SolarEdge SE10000H inverter (~4kWp, south-facing) | ✅ Supported |
| SolarEdge Home Hub + Home Battery 9.7kWh | ⏳ Coming soon — automations ready |
| Stedin three-phase grid + HomeWizard P1 HWE-P1 | ✅ Supported |
| Alfen Eve wallbox (50five, leeyuentuen HACS) | ✅ Supported |
| Tesla (alandtse HACS or official Fleet API) | ✅ Informational SOC only |
| Nord Pool NL dynamic contract | ✅ Supported |

---

## ⚠️ Critical Warnings — Read These First

### 1. Run an Ethernet Cable ASAP

SolarEdge is actively removing WiFi Modbus in firmware updates. Your inverter is currently WiFi-only. **The Modbus connection will break** on the next firmware push.

→ **[See docs/MODBUS_PROXY.md](docs/MODBUS_PROXY.md)** — interim proxy workaround + permanent Ethernet fix.

### 2. Alfen Flash Wear

Writing to the Alfen current-limit register in a loop **physically destroys the charger**. This repo uses only the enable/disable switch — never current limits.

→ **[See docs/ALFEN_WARNING.md](docs/ALFEN_WARNING.md)** — full explanation + safe usage rules.

### 3. Tesla SOC is Unreliable

All EV charging decisions use the Alfen power sensor as the primary signal. Tesla SOC is a soft hint in notifications only.

→ **[See docs/TESLA_SETUP.md](docs/TESLA_SETUP.md)**

---

## Repository Structure

| File | Description |
|---|---|
| `secrets.yaml.template` | Template for `/config/secrets.yaml` |
| `packages/` | One file per topic; [docs/SETUP.md](docs/SETUP.md) lists which ones you need |
| `dashboards/energy_dashboard.yaml` | Full Lovelace dashboard |
| `docs/SETUP.md` | Complete 14-step setup guide |
| `docs/MODBUS_PROXY.md` | WiFi Modbus deprecation + solutions |
| `docs/ALFEN_WARNING.md` | Flash wear danger + session lock |
| `docs/TESLA_SETUP.md` | Tesla integration options |
| `docs/BATTERY_STATE_MACHINE.md` | State machine architecture + debugging |
| `docs/NOW_VS_LATER.md` | Pre/post battery install feature table |
| `docs/ENTITY_NAMES.md` | Entity discovery + rename guide |
| `tests/` | Manual test procedures for all automations |

---

## Quick Start (3 Steps)

### Step 1: Run an Ethernet Cable

See [docs/MODBUS_PROXY.md](docs/MODBUS_PROXY.md). Do this before anything else.

### Step 2: Enable packages in `configuration.yaml`

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Copy the packages you need to `/config/packages/` (list in [docs/SETUP.md](docs/SETUP.md)).

### Step 3: Create `secrets.yaml`

```bash
cp secrets.yaml.template /config/secrets.yaml
# Edit /config/secrets.yaml with your actual values
```

Then follow the full [docs/SETUP.md](docs/SETUP.md) guide.

---

## Key Architecture Decision: Battery State Machine

This repo uses a **Single Writer Pattern** for battery control. Seven rule automations evaluate conditions and write to `input_select.battery_desired_mode`. One executor automation translates that to Modbus writes. This eliminates race conditions.

```
Rule automations → input_select.battery_desired_mode → Mode Executor → Modbus
```

**Priority:** `FORCE_DISCHARGE > FORCE_CHARGE > GRID_CHARGE > PEAK_DISCHARGE > HOLD > SELF_CONSUME`

→ [docs/BATTERY_STATE_MACHINE.md](docs/BATTERY_STATE_MACHINE.md)

---

## Which supplier?

Nord Pool is the price source for every dynamic contract. Enter your supplier's markup and the
energy tax on the dashboard (tab **System**).

---

## Required HACS Integrations

| Integration | Purpose |
|---|---|
| SolarEdge Modbus Multi | Inverter + battery Modbus control |
| alfen_wallbox (leeyuentuen) | Alfen Eve control |

The dashboards use only built-in cards.

---

## First Things To Do Checklist

- [ ] Run an Ethernet cable to the inverter (most important — see docs/MODBUS_PROXY.md)
- [ ] Copy `secrets.yaml.template` → `/config/secrets.yaml` and fill in values
- [ ] Enable packages in `configuration.yaml`
- [ ] Install Nord Pool integration (NL, EUR)
- [ ] Install HomeWizard Energy integration
- [ ] Install and configure SolarEdge Modbus Multi (HACS)
- [ ] Install and configure Alfen EV Wallbox (HACS)
- [ ] Replace appliance placeholder entities (`grep -r "← replace" packages/`)
- [ ] Add dashboard from `dashboards/energy_dashboard.yaml`
- [ ] Verify no YAML errors: Settings → System → Logs

---

## License

MIT License — free to use, modify, and distribute.
