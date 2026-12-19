# 02 – Instrument Cluster (BYD ATTO 2 DM-i, LHD, EN manual 2026-01-19)

Source: chapter 02, printed pp. 38–48. `*` = configuration-specific. Colours are taken from the printed icon images (pp. 39–41); "as printed" = colour as shown in the manual, actual factory configuration prevails.

## 1. LCD cluster layout (p. 38)
1 Direction · 2 Time · 3 Driving mode · 4 OK · 5 Speedometer · 6 Gear status · 7 Power mode · 8 Outside temperature · 9 Total mileage · 10 Power meter · 11 Driving range · 12 Fuel gauge · 13 State of charge (SOC).

**Simple mode (p. 38):** if the cluster has communication delays it may switch to simple mode (essential info still shown; driving unaffected) and returns to normal automatically. If not:
1. Press and hold the **scroll button on the auxiliary dashboard for 3 s** to restart the cluster display system.
2. When safe, restart the vehicle.
3. Still in simple mode → contact BYD dealer.

General rule repeated throughout: a warning light that comes on only briefly during operation does not indicate a problem. A "fault in monitored components" exists when a light **does not come on / stays on at ignition ON**, or **comes on during driving** → contact BYD dealer ASAP.

## 2. Indicator & warning light table (pp. 39–48)

Rows marked "name only" are listed in the icon table (pp. 39–41) without a description in the manual; meaning is inferred only from the name.

### Green / blue / white – status indicators

| Indicator | Colour | Meaning | Action |
|---|---|---|---|
| Turn signal indicator | Green | Turn signals / hazard lights active (all flash with hazard switch, p. 78) | — |
| Position light indicator | Green | Position lights on | — |
| Discharge indicator | Green | Vehicle discharge function active (name only, p. 39) | — |
| OK indicator | Green | Vehicle ready to drive, even with engine off (motor only, p. 29) | With OK on, vehicle can creep in R/D without accelerator |
| GPF regeneration indicator* | Green (solid) | GPF soot load reached a certain level; GPF actively regenerating (p. 47) | Drive on highways where conditions allow to burn off particulates; light goes out automatically when complete |
| Low beam indicator | Green | Low beams on | — |
| EV indicator | Green | EV (pure electric) mode selected via EV/HEV button | — |
| HEV indicator | Red-orange (as printed) | HEV (dual-mode) selected via EV/HEV button | — |
| AVH indicator | Green | Auto Vehicle Hold active | — |
| AVH standby indicator | White/grey | AVH enabled, standby | — |
| HDC indicator | Green | Hill Descent Control on | — |
| ICC active indicator* | Green | Intelligent Cruise Control active | — |
| Forced EV indicator | Blue | Forced EV mode | — |
| AFL indicator* | Green (standby/activated variants shown p. 74) | Adaptive Front Light standby / activated; separate AFL fault state | See 03-controls.md (AFL) |
| High beam indicator | Blue | High beams on | — |
| ACC working indicator* | Blue (as printed) | Adaptive Cruise Control working | — |
| Lane support system indicator* | Green (as printed) | Lane support system active | — |
| Trailer mode indicator* | Blue | Trailer mode on | — |
| Speed limit indicator* / TSR indicator* | Red circle (as printed) | System has recognised the speed limit on the current road section (p. 47) | Observe limit |

### Amber / yellow – caution & fault lights

| Indicator | Colour | Meaning | Action |
|---|---|---|---|
| AEB fault warning light* | Amber | AEB fault; cluster may show "The AEB function is limited*" | Park safely, contact dealer (p. 48) |
| AEB warning light* | Amber/red (as printed) | On or flashing: risk of collision with vehicle ahead (p. 47) | Increase distance, do not get too close |
| BSD fault warning light* | Amber | Blind-spot detection fault; "Check the BSD system*" / "BSD limited*" | Park safely, contact dealer |
| AVAS OFF indicator | Amber | Acoustic Vehicle Alerting System off | — |
| Driving power limit indicator (turtle) | Amber | Motor power is limited (p. 44) | Contact BYD dealer immediately |
| GPF regeneration fault warning light* | Amber (solid yellow) | GPF soot load at maximum; higher fuel consumption, reduced power (p. 47) | Contact dealer. Note: after long EV-only driving the engine starts for maintenance – cluster: "The engine has been started for maintenance" (pp. 47–48) |
| Rear fog light indicator* | Amber | Rear fog light on | — |
| Low tire pressure warning light / Tire pressure fault warning light | Amber | ON at ignition, off in a few seconds if TPMS OK; on again = TPMS fault. On/flashing + "Please check TPMS" + pressure "---" = TPMS faulty. Solid + values turn yellow = that tyre underinflated. Temperature value yellow = tyre too hot. "No Signal" = signal disturbed or TPMS module damaged (p. 43) | Contact dealer for faults; check/inflate tyres |
| Oil life monitoring indicator | Amber | Oil life monitoring (name only, p. 40) | Have oil serviced per maintenance chapter |
| Smart key warning light | Amber | START/STOP pressed without key in vehicle: lights a few seconds + beep + "Key not detected"; goes out if key brought in within a few seconds. **Flashing** after START/STOP = key battery low (p. 42). "Low key battery, please replace the battery soon" (p. 60) | Bring key inside; replace key battery |
| Main alarm indicator | Amber | General warning (accompanies prompts such as "Check the OBC system", "Check the vehicle network", "Engine attachment limited", p. 48) | Read cluster message, see §3 |
| ESC OFF warning light | Amber | On a few seconds at ignition. Steady when "ESC OFF" switch pressed – ESC not operating; press again → off, ESC normal (p. 44) | Drive slowly in sharp turns/when avoiding obstacles |
| ESC fault warning light | Amber | Steady at ignition, off in a few seconds if OK. **Flashing while driving = ESC working.** On (with ABS & parking brake lights off) = ESC failed, ABS/brakes normal; vehicle very unstable in sharp turns/evasive steering. Fault if: off at power-on (no self-check within 5 s) or steady while driving (pp. 43–44) | Contact dealer ASAP. If ESC + ABS + parking brake lights all on: stop safely immediately, contact dealer |
| Headlight fault warning light | Amber | Headlight faulty – "Check the headlamp system" (p. 48) | Contact dealer |
| Engine fault warning light (Emission system fault warning light) | Amber | On at power ON for self-check; on at other times = a control system may be faulty; continued operation may seriously damage vehicle/emission system (p. 41) | Pull over safely, power off and on; check light when engine starts. Still on → dealer ASAP; meanwhile avoid high speed / full throttle. If it comes on frequently, have it inspected even if it goes out |
| ABS fault warning light | Amber | Steady at ignition, off in a few seconds if OK. On (parking brake light off) = brakes work but no ABS – wheels can lock under emergency/slippery braking, risk of skid/loss of steering (pp. 42–43) | Avoid hard braking esp. in rain/snow; dealer ASAP. ABS + parking brake lights on with EPB fully released = EBD (front/rear brake force distribution) also failed → stop safely, tow; short distance only at low speed with extreme caution |
| High-voltage battery low SOC warning light | Amber | HV battery SOC low (name only, p. 40) | Charge the HV battery |
| Low fuel warning light | Amber | On fuel gauge; little fuel left (may come on earlier on slopes/curves) (p. 42) | Refuel ASAP |
| ICC fault warning light* | Amber | ICC fault | Contact dealer |
| Lane support system fault warning light* | Amber | Lane support system fault | Contact dealer |
| LDA off indicator* | Amber | Lane departure assist switched off | — |
| ELKA fault warning light* | Amber | Emergency lane keeping assist fault | Contact dealer |
| ELKA off indicator* | Amber | ELKA switched off | — |
| TSR off indicator* | Amber | Traffic sign recognition off | — |
| TSR fault warning light* | Amber | TSR fault | Contact dealer |

### Red – critical warning lights

| Indicator | Colour | Meaning | Action |
|---|---|---|---|
| Motor overheating warning light | Red | Motor overheating (name only, p. 40) | Not described in the manual (general guidance, not from manual: stop safely, contact a BYD dealer) |
| Powertrain fault warning light | Red | Powertrain failure; fault if steady at ignition ON or on while driving (p. 46) | Try not to drive; contact dealer ASAP |
| Parking brake system fault warning light | Red | On at ignition ON with low brake fluid. With engine running, solid if brake fluid and EPB normal (sic, p. 45). On together with ABS light = parking brake/EPB may not work normally, longer braking distance, vehicle unstable (p. 45) | Low brake fluid: park, do not continue driving. If on with engine running: brakes may malfunction – firmly depress brake for emergency stop; park safely and contact dealer |
| Seat belt (reminder) indicator | Red | Driver/passenger not buckled with ignition ON; on until fastened (flashes + chime while moving, p. 14) | Fasten belts |
| Airbag fault warning light | Red | On a few seconds at ignition ON then off = OK. Monitors airbag ECU, crash sensors, inflators, warning lights, connections, power supply. Fault: stays off or solid after ignition ON, or on/flashing while driving (p. 44) | Dealer ASAP – airbags may not work |
| Steering system fault warning light | Red (with amber "!") | Steady when (electric) steering system faulty (p. 45) | WARNING: park safely immediately, contact dealer. Note: heavy steering after frequent turning while stationary is thermal protection, not a fault – reduce steering or power off; recovers within 10 min. Do not hold wheel at full lock > 5 s |
| Coolant overheating warning light | Red | Power "ON": coolant temperature high (hot weather, long climbs, high speed) (p. 46) | Stop to cool |
| Low oil pressure warning light | Red | Low oil pressure; also very low oil level. May flash occasionally at idle or briefly after emergency braking; going out on gradual acceleration = normal (p. 46) | Flashing/on while driving: leave the road, park safely, shut engine off immediately; contact dealer. Do not drive even a short distance |
| High-voltage battery charging connection indicator | Red | Charging connector connected (name only, p. 41) | — |
| Low-voltage power system fault warning light | Red | Fault in charging system, DC system or LV power system; engine can keep running until battery depleted (p. 46) | Turn off A/C, fans, multimedia; drive to nearest BYD dealer |
| High-voltage battery overheating warning light | Red | HV battery temperature too high – must stop to cool. **Flashing → stop safely immediately and leave the vehicle ASAP.** Causes: long climbs in hot weather; long stop-and-go, frequent hard acceleration/braking, long continuous running (p. 47) | Stop, cool, evacuate if flashing |
| High-voltage battery fault warning light | Red | On at ignition, off in a few seconds if OK; lights again = system failure; fault if steady at ignition ON or steady/intermittent while driving (p. 47) | Dealer ASAP |
| EPB indicator | Red | Electronic parking brake applied (name only, p. 41) | — |

## 3. Other cluster fault prompts (p. 48)

| Symbol | Prompt | Meaning / response |
|---|---|---|
| Main alarm (triangle) | Check the OBC system | On-board charger fault. Check charging connection, reconnect equipment; if persists → dealer |
| Main alarm | Check the vehicle network | Vehicle may be disconnected from the data network. Park safely immediately, contact dealer |
| Main alarm | Engine attachment limited | Engine system fault → dealer |
| Headlight fault | Check the headlamp system | Headlight faulty → dealer |
| AEB | The AEB function is limited* | AEB fault → park safely, dealer |
| BSD | Check the BSD system* | Blind spot detection fault → park safely, dealer |
| BSD | BSD limited* | BSD function limited → park safely, dealer |
| "FS" | Function safety failure* | Instrument cluster connection fault → dealer |
| P R N D | Check the gear system | Shifter controller fault → park safely, dealer |

Other related prompts in this chapter: "Key not detected" (p. 42), "Please check TPMS" (p. 43), "Please check the EPB" (p. 45), "The engine has been started for maintenance" (p. 48), "Low key battery, please replace the battery soon" (p. 60).

## 4. Combined-light logic (brakes/stability) – quick reference
| Lights on | Meaning |
|---|---|
| ABS only | Normal braking, no ABS – wheels can lock |
| ESC only | ESC failed; ABS and brakes OK |
| ESC flashing (moving) | ESC actively intervening – normal |
| ABS + parking brake | EPB/parking brake may not work; ABS lost; with EPB released = EBD also failed → stop, tow |
| ESC + ABS + parking brake | Stop safely immediately, contact dealer |
