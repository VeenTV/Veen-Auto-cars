# Veen Auto car database

The cars [Veen Auto](https://github.com/VeenTV/Veen-Auto) knows: models and
their test status, VIN prefixes, and the hybrid / EV battery tables
(diagnostic addresses, identifiers, formulas, per-cell series, identity
fields and scan ranges) of **every brand** the app supports. The app has no
car data of its own: each build bundles the newest signed release from here,
and the app fetches newer releases (Settings → Car → *Car models*, and weekly
in the background). New cars, status changes and formula fixes therefore
need no app release – only a new way of talking to a car does.

## Cars

| Brands | Table | Models | Status |
|---|---|---|---|
| Citroën, DS, Opel, Peugeot | `STELLANTIS` | 13 | Citroën C5 X Hybrid **tested**, others not tested |
| Volkswagen, Cupra, Škoda, Audi | `VW_MQB` | 25 | not tested |
| Hyundai, Kia | `HYUNDAI_KIA` | 11 | not tested |
| Toyota, Lexus, Suzuki (Swace, Across) | `TOYOTA` | 26 | not tested |
| BMW | `BMW` | 10 | not tested |
| Mercedes-Benz | `MERCEDES` | 6 | not tested |
| Any other car | `GENERIC` | 1 | standard OBD-II only |

*Not tested* means identifiers from public sources, checked against recorded
replies where there are any, but not yet confirmed on a car by a Veen Auto
user. Brands whose cars give engine data only (e.g. Suzuki's own hybrids)
are not listed.

## Reports from cars

The app's **car check** (main screen, menu → *Car check*, Settings → Car)
walks the driver through comparing Veen Auto's values with the car's own
display and sends a report – to the developer through the report relay
(filed in a private repository), by e-mail to veenauto@veen.tv, or shared.
Confirmed reports move a model to `IN_DEVELOPMENT` or `TESTED` here, and
their replies can become test cases in `tests/recorded.json`. A valid,
useful report is rewarded with one month of Veen Auto Pro.

**License:** [CC BY-SA 4.0](LICENSE.md). Use it, change it, share it – with
attribution and under the same license. See *Attribution* below.

## Files

| File | What |
|---|---|
| `cars.json` | the database (edit this) |
| `dtc.json` | fault code descriptions and combinations (fi / en / sv) |
| `tests/dtc-cases.json` | example fault code sets with the combinations and titles they must give |
| `tools/check-dtc.js` | checks `dtc.json` and the cases: `node tools/check-dtc.js` |
| `tests/recorded.json` | replies recorded on real cars, with the values they must give |
| `tools/check.js` | checks structure, safety rules and the recorded replies: `node tools/check.js` |
| `public-key.txt` | public half of the signing key (the same key is built into the app) |
| `.github/workflows/release.yml` | on every change to `main`: check, stamp version, sign, publish a release |

## Format (schema 1)

```jsonc
{
  "schema": 1,
  "version": "2026.11.22.10",           // set by the release workflow
  "models": [
    { "id": "toyota-rav4-phev", "brand": "Toyota", "name": "RAV4 Plug-in", "years": "2020–",
      "platform": "TOYOTA",               // how the app talks to the battery unit (code in the app)
      "readiness": "NOT_TESTED",          // TESTED | IN_DEVELOPMENT | NOT_TESTED | GENERIC
      "source": "OBDb (CC BY-SA 4.0) …",
      "prefers29Bit": false, "vwVariant": "MQB",   // VW group only
      "minApp": 76,                       // optional: oldest app versionCode that may use this entry
      "nominalAh": 41, "nominalKwh": 11.3 } // optional: battery capacity when new (cell Ah; usable kWh),
                                          // only when every pack sold under this model has it
  ],
  "wmi": { "Toyota": ["JTD", "SB1", …] }, // VIN prefixes per brand
  "tables": {                             // one per platform, see below
    "TOYOTA": {
      "units":  [{ "id": "hv", "name": "hybrid control 0x7D2", "request": "7D2", "reply": "7DA",
                   "probe": "1F9A", "service": "UDS", "extAddr": "07" /* BMW only */ }],
      "values": [{ "unit": "hv", "id": "1F9A", "name": "Pack voltage", "unitText": "V", "decimals": 1,
                   "rate": "FAST", "key": "bms.D815",
                   "fmt": { "bix": 16, "len": 16, "mul": 156.25, "div": 10000 } }],
      "texts":  [ … ], "series": [ … ], "identity": { … }, "scan": { … }
    }
  }
}
```

Tables: `STELLANTIS` (Citroën, DS, Opel, Peugeot), `VW_MQB` (VW, Cupra,
Škoda, Audi), `HYUNDAI_KIA`, `TOYOTA`, `BMW`, `MERCEDES` – every battery unit
Veen Auto knows.

### Stellantis constructs (app 0.37.0 and newer; older apps ignore the Stellantis table)

| Field | Where | Meaning |
|---|---|---|
| `"variantBy": {"unit", "id", "matches", "default"}` | table | the formulas come from a reply of the car: F08F (battery unit supplier) containing `PHEV` or `LGC` means the plug-in hybrid unit (`PHEV`), else `ECMP` |
| `"clamp": true` | formula | limit to `min`…`max` instead of dropping (the estimated dashboard %) |
| `"alternatives": [{"name", "size", "fmt"}]` | series | formats tried in turn; the first whose values are all within the range wins (unused raw-zero slots at the end dropped) |
| `"rate": "NORMAL"` | series | read with the values every 3rd round instead of with the lists every 20th |
| `"format": "ascii" / "bcdDate" / "productionDate"` | text, 3rd item of an identity entry | named text formats |

### More constructs (app 0.36.0 and newer; older apps ignore the VW and Hyundai tables)

| Field | Where | Meaning |
|---|---|---|
| `"bits29": true` | unit | 29-bit CAN: `request` / `reply` are full IDs (`17FC007B`) |
| `"group": "bms"` | unit | alternatives for the same battery unit (VW 29-bit / 11-bit, Hyundai UDS / KWP): only the first that gives real data is used; with `prefers29Bit` the 29-bit one is tried first |
| `"unit": ["bms29", "bms11"]` | value, text, series | the same entry on several units |
| `"fmts": [ … ]` | value | several formulas, the first that gives a value wins; `minBytes` / `maxBytes` choose by reply length |
| `"variants": ["MLB"]` | value, loop | only for models with that `vwVariant` |
| `"count": 32` | series | at most this many values; series with the same `listKey` are joined in order (Hyundai cell blocks) |
| `"loops": [ … ]` | table | one value per identifier from `first` (VW cells 1E40+): `max`, `outlier` (stop at a value further than this from the median), `stopAtGap`, `minCount`, `modules` / `moduleCells` (module averages) |
| `"scan": {"group": …}`, `"identity": {"group": …}` | table | the group's answering unit |

### Candidate values

Values named "(candidate)" or "(unknown)" have no `key`, so they never feed
the dashboard. They show in Raw data so a meaning can be confirmed on a car.
Example: the Stellantis table's second unit `hcu2` (HCU2 0x6A6) reads live
the 21 identifiers the HCU2 stores with its fault codes. D551 is read as a 12 V
candidate (0.1 V per step), to find the auxiliary 12 V battery of the plug-in
hybrids, and D802 as an odometer candidate. Once a meaning is confirmed, the
value gets a proper name and, if useful, a `key`.

Confirmed on the C5 X (report #11, multimeter): D551 is the HCU2's 12 V
supply (14.8 V against 14.88 V at the engine-bay battery and 14.91 V at the
console battery: both batteries are charged together while the car is
awake). D802 is the odometer (the same as the battery unit's copy). D406,
D407, D408 and D410 read as temperatures (raw - 40 °C) and stay
candidates; D407 and D410 warm up with electric driving (electric motor or
inverter?). D555 is the engine temperature: it equals OBD coolant (PID 05)
once the engine has run (69/69 °C, 48/48 °C), but stays near the outside
temperature on electric-only trips (report #16: 1 °C at -4 °C outside), while
PID 05 reads warmer (18 °C) because the 5 kW electric cabin heater heats the
coolant in EV mode. So D555 is the better "has the engine warmed up" reading. The app also uses these names to explain freeze frames
(e.g. the odometer when a fault was stored).

### Fault code units (app 0.39.0 and newer; older apps ignore them)

| Field | Where | Meaning |
|---|---|---|
| `"faultUnits": [{"id", "name", "request", "reply"}]` | table | further control units asked for their fault codes (UDS 19 02, and 19 04 / 19 06 details on request), besides the battery unit and the standard engine (0x7E0) and gearbox (0x7E1) units. Same address rules as `units` (`bits29`, `extAddr`), UDS only, no probe, at most 8 |

A formula (`fmt`) takes `len` bits from bit `bix` of the reply data (the
bytes after `62 DID DID`, big-endian, bit 0 = first bit), signed if `sign`;
a raw value ≥ `nullFrom` means "no value"; the value is
`raw × mul ÷ div + add`; results outside `min`…`max` are dropped. This is
the same scheme as [OBDb](https://github.com/OBDb).

**Live value keys** (`key`): `bms.D815` pack voltage, `bms.D816` current
(+ = discharging), `bms.D810` state of charge, `bms.dashpct` charge as the
car shows it, `bms.D817` / `bms.D87D` / `bms.D877` temperature max / min /
average, `bms.D870` / `bms.D86F` cell voltage max / min, `bms.D822` 12 V,
`bms.D860` health, `bms.D865` energy. **List keys** (`series.listKey`):
`cells.D440` cell voltages, `cells.D442` temperatures, `cells.D8AD`
module / block voltages.

### What the data can't do

The app only ever sends read requests (UDS 0x22, KWP 0x21) to the fixed
request / reply address pairs of a table's units – 11-bit (0x000–0x7FF), or
29-bit for units marked `bits29`, with BMW's one-byte extended address
(`extAddr`) on 11-bit only – and rejects a database that asks for anything
else (the same rules as `tools/check.js`). It never sweeps addresses. New ways of talking to a car (protocols, addressing) need an
app update; a new `platform` name is ignored by older apps.

## Fault codes (`dtc.json`, app 0.38.0 and newer)

Veen Auto's fault code scan (only when the user asks for it) reads the generic
stored, pending and permanent codes and the battery unit's own codes, and
explains them with this file. Each code is looked up in this order: the car
brand's own meaning (`brands`), the code itself (`codes`), the narrowest
range that contains it (`ranges`), and finally only what the code number
itself says (system, generic or manufacturer). `combos` describe what
several codes together usually mean.

```jsonc
{
  "schema": 1, "version": "…",            // version set by the release workflow
  "advice": { "battery_test": {"en": "…", "fi": "…", "sv": "…"} },
  "failureTypes": { "1C": {"en": "voltage out of range", …} },  // 3rd byte of battery unit codes
  "codes":  { "P0A80": { "area": "battery", "sev": "high", "advice": "battery_test",
                          "en": {"title": "…", "text": "…"}, "fi": {…}, "sv": {…} } },
  "ranges": [ { "from": "P0B00", "to": "P0BFF", "area": "battery", "sev": "medium", … } ],
  "brands": { "Toyota": { "P3014": { … } } },   // manufacturer codes (P1, P3, …) per brand
  "combos": [ { "id": "weak-module", "all": ["P0A80"], "any": ["P0AFA", "P3011"],
                "anyMin": 1, "also": ["U0001-U02FF"], "alsoMin": 2, "sev": "high", "en": {…}, … } ]
}
```

- `area`: battery, hybrid, charging, engine, fuel, emissions, transmission,
  electrical, network, chassis, body, other. `sev`: low, medium, high, critical.
- Combinations are matched against active codes (failing now, pending,
  confirmed or warning lamp); `"history": true` makes one look at history
  codes too (e.g. a 12 V dip that left internal faults in several units).
- A combination applies when every `all` pattern matches one of the codes,
  at least `anyMin` (default 1) codes match `any`, and at least `alsoMin`
  (default 1) match `also`. A pattern is a code or a range (`P0300-P0312`).
  Battery unit codes like `P0AFA-1C` are matched without the `-1C` part.
- **Wording:** write descriptions in your own words. Code numbers and the
  SAE category names are facts, but don't copy text from manuals or code
  lists. Explain what the code means for the driver, the battery and fuel use.
- Every entry needs English, Finnish and Swedish.

## Changing the data

1. Edit `cars.json` (e.g. a model's `readiness` to `TESTED` after reports
   confirm it, or a corrected formula).
2. If you have a recorded reply, add it to `tests/recorded.json`.
3. `node tools/check.js` – then commit to `main` (or open a pull request:
   the check runs there too, without releasing).

The workflow publishes `cars-<version>` with `cars.json`, `dtc.json` and
their `.sig` files; apps pick it up on the next refresh, and the next app
build bundles it. An app uses a downloaded database only if the signature
matches its built-in public key, the data passes the same checks and the
version is newer than its own copy.

**Compatibility:** apps before 0.36.0 ignore the VW and Hyundai tables,
apps before 0.37.0 the Stellantis table (they keep their built-in code for
those brands). Use `minApp` on a model that needs a newer app.

## Signing (set up once)

Repository → Settings → Secrets and variables → Actions → **New repository
secret** `CARS_SIGNING_KEY` = the whole private key PEM
(`-----BEGIN EC PRIVATE KEY-----` … `-----END EC PRIVATE KEY-----`). It must
be the private half of `public-key.txt`; the workflow refuses to sign with
any other key. Keep a copy of the key somewhere safe (e.g. a password
manager): a lost key means a new app release with a new public key.

## Attribution

- **OBDb** (<https://github.com/OBDb>), CC BY-SA 4.0 – signal definitions
  for Toyota, Lexus, Suzuki, BMW, Mercedes-Benz, Audi, Škoda, Volkswagen,
  Cupra, Hyundai and Kia, and the recorded replies in `tests/recorded.json`.
  Changed: converted to this format, values renamed, signs aligned to
  "+ = discharging".
- **Esco EV OBD Scanner** by EsaHub (<https://github.com/EsaHub/EscoEvObdScanner>),
  CC BY 4.0 – Stellantis identifiers.
- **Veen Auto** (Veen TV) – Citroën C5 X Hybrid formulas, test status,
  corrections from Veen Auto car check reports, and the fault code
  descriptions and combinations in `dtc.json`.
