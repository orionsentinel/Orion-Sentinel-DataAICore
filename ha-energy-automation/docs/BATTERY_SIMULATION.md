# Battery simulation on your real data

Shows, inside Home Assistant, what your home produces, consumes, imports and
exports, what that costs on a dynamic contract, and what it would have cost with
a battery. It is read-only and controls nothing.

| Input | Source |
|---|---|
| Grid import and export | Your P1 meter's lifetime counters |
| Solar production | Your inverter's lifetime counter |
| Price | Nord Pool NL day-ahead prices, per 15 minutes |
| Home consumption | Solar + import - export |

Missing data is never estimated. That period is left out of all totals and shown
as "minutes left out".

## Install

Needs Home Assistant 2024.12 or newer. The other packages in this repo are not needed.

1. **Settings > Devices & services > Add integration > Nord Pool.** Area `NL`, currency `EUR`.
   Check that your P1 meter and solar inverter are there too.
2. Copy these two files with the File editor or Samba add-on:
   - `packages/14_battery_simulation.yaml` to `/config/packages/`
   - `dashboards/battery_simulation.yaml` to `/config/dashboards/`
3. Make sure `/config/configuration.yaml` contains:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
   If it already has a `homeassistant:` section, add only the `packages:` line there.
4. **Developer tools > YAML > Check configuration**, then **Restart**.
5. Open **Battery simulation** in the sidebar (browser or mobile app), tab **Setup**.

## Setup tab

1. **Your meters.** The page lists the energy counters it finds in your Home
   Assistant. Copy the right entity IDs into the three fields. Use lifetime
   totals, not "today" counters.
2. **Battery.** Usable capacity (kWh), power (kW) and round-trip efficiency (%)
   from the datasheet of the battery you are considering.
3. **Contract.**
   - Energy tax incl. VAT: 0.11085 EUR/kWh for 2026. This changes on 1 January;
     take the new rate from the Belastingdienst or your supplier.
   - Supplier markup incl. VAT: from the dynamic contract you are considering.
   - Export bonus or fee: from the same contract, 0 if none.
4. **Start.** Switch it on. The first figures appear within about 10 minutes.

After changing the battery or contract, run "reset all totals" so old and new
settings are not mixed.

## How it is calculated

- Every 5 minutes it takes the energy your meters counted.
- Import price = Nord Pool x 1.21 + markup + energy tax. Export price = Nord Pool
  + bonus or fee. A negative price makes exporting cost money.
- The battery stores surplus solar and discharges to cover your home. It charges
  from the grid only in the cheapest quarter of the day, and only if a later peak
  that day is expensive enough to cover the losses.
- It only uses prices that were already published at that moment.

## Limits

- It counts from the moment you switch it on, not back in time.
- Net metering (salderen) is not applied, which matches the rules from 1 January 2027.
- Fixed monthly charges, the yearly energy tax rebate, battery purchase and
  battery wear are not included.
- The battery starts empty, and it plans within one day, not for tomorrow's
  prices. It also never sells stored energy to the grid. A smarter controller
  could save more.
- A solar counter that updates slowly makes the 5-minute power figures jumpy. The
  daily totals stay correct.
