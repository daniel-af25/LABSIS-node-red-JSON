# Trip debrief v2.3

`generate_trip_debrief.js` makes the PDF and the CSV of a trip when you stop recording. The score, incidents and limits come from `telemetry-core.cjs`, the packed calculations of [telemetry-sim](https://github.com/daniel-af25/telemetry-sim). **Both files must be in the same folder.**

## Install

Do this while no trip is being recorded.

1. Copy the folder `C:/Users/danie/labsis_telemetry` to a safe place. It contains the database.
2. Copy `telemetry/generate_trip_debrief.js` and `telemetry/telemetry-core.cjs` to `C:/Users/danie/labsis_telemetry`. Do **not** copy `labsis_telemetry.db`: yours is newer.
3. Stop Node-RED, replace its `flows.json` with the one of this repository, and start it again.
4. Test the script with a trip that you already have. It writes the CSV and PDF of that trip again and sends no email:

   ```powershell
   node C:/Users/danie/labsis_telemetry/generate_trip_debrief.js TRIP_20261117_175207
   ```

   Expected: score 100, range `98 to 100`, 2.41 km.
5. In Node-RED, `Add New Columns` must show **22 columns**, and `Store Car Limits` the limits of the selected car.
6. Record a short trip, to see the new row in the database and the message on the dashboard.

## Go back

Stop Node-RED and use `flows.json` and `telemetry/generate_trip_debrief.js` of commit `9d93d8d`, the last one before this version. The new database columns can stay: the old version ignores them.

## What the flow does now

| Part | Behaviour |
| --- | --- |
| Score | Only the debrief calculates it. The dashboard shows `...` until the PDF is ready, then the same score, which is also saved in `sessions.efficiency_score`. |
| No score | When the data does not support one, for example with a dead motion sensor. The PDF, the CSV and the email are made, and say why. |
| Live warnings | Use the limits of the selected car, without the offset of the sensor at rest. Fixed values if the limits cannot be calculated. |
| GPS stopped | The score is kept if the GPS time stops for up to 60 s, comes back, and the recorded samples fill at least 80% of that time. Before, 5 s were enough to lose it. |
| Speed without a GPS fix | Stored as `NULL`, not 0. The gauge still shows 0. |
| New columns | `lux`, `azMin`, `azMax` (g), `gxPk`, `gyPk` (°/s), `imuN`, `gpsAge` (ms) and `csErr`, added once at startup. They stay empty until the firmware sends them. |
| Distance | The distance travelled, also across short recording gaps. The simulator shows only the recorded road, so its number can be smaller. |
| Light sensor | Send `"lux"` as a number at 5 Hz, with all other fields unchanged. |
| CSV | The same 33 columns in the same order. `catalog_id` and the new values come after them. |

Axes and signs are those of the board, as before: X lateral, Y longitudinal, Z up. Gyro X is pitch and gyro Y is roll.

## Report of a corrected trip

`import_corrected_trip.js` adds a corrected CSV to the database as a **new** trip, so the recorded one stays as it is. Copy it next to the other two files, and back up the database first. Driver, car and temperature come from the recorded trips.

```powershell
node C:/Users/danie/labsis_telemetry/import_corrected_trip.js "<corrected.csv>" <new trip id> <recorded trip id> [<second recorded trip id>]
```

Two optional columns of the CSV are used: `gps_estimated` (1 = position and speed were estimated) and `board_moving` (1 = the board was not fixed). Rows with `board_moving` count for the distance and the map, but not for the score, the peaks and the force diagram, and the report says so.

Then make its report with `generate_trip_debrief.js <new trip id>`.

## Update the calculations

`telemetry-core.cjs` has one change that is not in telemetry-sim: the 60 s rule for a stopped GPS. Add it again after building the file.

In telemetry-sim, run `npm run build:debrief` and copy `dist-debrief/telemetry-core.cjs` here. Its first lines name the scoring version and the commit it was made from.
