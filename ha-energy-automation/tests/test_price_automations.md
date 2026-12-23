# Price Automation Tests

Manual test procedures for `02_energy_prices.yaml` price sensors and guards.

---

## Test 1: All-In Price Calculation

**Purpose:** Verify `sensor.energy_price_all_in` calculates correctly.

**Steps:**
1. Go to **Developer Tools → Template**
2. Run this template to verify the formula:

```jinja2
{% set calculated = states('sensor.nord_pool_nl_current_price') | float * 1.21
   + states('input_number.energy_tax') | float + states('input_number.supplier_markup') | float %}
Match: {{ (calculated - states('sensor.energy_price_all_in') | float) | abs < 0.0001 }}
```

**Expected:** "Match: True" — calculated value matches sensor.

---

## Test 2: Price Freshness Guard

**Purpose:** Verify `sensor.price_freshness_ok` correctly reflects data age.

**Steps:**
1. Go to **Developer Tools → Template** and run:

```jinja2
{% set h = (as_timestamp(now()) // 3600 * 3600) | int %}
Price for this hour: {{ state_attr('sensor.nord_pool_prices', 'hours') | selectattr(0, 'eq', h) | list }}
price_freshness_ok: {{ states('sensor.price_freshness_ok') }}
```

**Expected:** one row and `true`. Without a row: `false`.

2. Check the sensor on the dashboard — should show the same result.

---

## Test 3: Cheap and expensive hours

**Steps:** run in **Developer Tools → Template**:

```jinja2
{% for h in state_attr('sensor.nord_pool_prices', 'hours') %}
{{ h[0] | timestamp_custom('%a %H:%M') }}  {{ h[1] }} €/kWh {{ 'cheap' if h[2] }}{{ 'expensive' if h[3] }}
{% endfor %}
```

**Expected:** the 6 cheapest and 6 most expensive hours of each day are marked (more if prices are
equal). `binary_sensor.is_cheap_hour` / `is_expensive_hour` follow the row of the current hour.

---

## Test 4: Simulate Negative Price

**Purpose:** Verify negative price detection and notification.

**Steps (conceptual — real negative prices are rare):**
1. Go to **Developer Tools → Template** and verify the template logic:

```jinja2
{% set spot = states('sensor.nord_pool_nl_current_price') | float(0) %}
{% set is_negative = spot < 0 %}
{% set is_fresh = states('sensor.price_freshness_ok') == 'true' %}

Spot: {{ spot }} €/kWh
Is negative: {{ is_negative }}
Is fresh: {{ is_fresh }}
binary_sensor.is_negative_price would be: {{ is_negative and is_fresh }}
```

2. To actually test the negative price notification: you can temporarily modify the
   `binary_sensor.is_negative_price` via Developer Tools → States, or wait for a real
   negative price event (common on sunny/windy days in NL, typically 10-20x/year).

3. When `binary_sensor.is_negative_price` goes to `on`:
   - Verify notification fires: "💚 Negative energy price!"
   - Verify `automation.battery_rule_grid_charge_cheap_price` fires
   - Verify the notification is NOT repeated every minute (debounced — single fire)

---

## Test 6: Price Staleness Watchdog

**Purpose:** Verify watchdog fires when price is stale and cooldown works.

**Steps:**
1. Check current `input_datetime.last_stale_price_notification` value
2. Manually trigger `automation.watchdog_nordpool_stale_prices` via Developer Tools → Automations
   (this bypasses the time and staleness conditions — fires immediately)
3. Verify `input_datetime.last_stale_price_notification` gets updated to current time
4. Verify notification received

**Verify cooldown:**
1. Try triggering the watchdog again immediately
2. Expected: notification NOT sent (cooldown 2 hours)

**Reset cooldown:**
1. Set `input_datetime.last_stale_price_notification` to a date far in the past
2. Now the watchdog can fire again

---

## Test 7: Cheapest 4 hours overnight and tomorrow's prices

Run after about 14:00, when Nord Pool has published tomorrow's prices.

1. `state_attr('sensor.nord_pool_prices', 'tomorrow_known')` is `true`.
2. `sensor.cheapest_4h_overnight_start` shows a time between 20:00 and 04:00.
3. `binary_sensor.cheapest_4h_overnight` is on for 4 hours from that time.

Before publication, step 2 shows `unknown`. That is correct: nothing is guessed.
