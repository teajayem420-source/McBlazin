this is a thermostat app for 

DROLET Tundra II EPA Wood Furnace - with Hot Air Plenum, High Efficiency

and a fairly large heat pump installed together for a heating a cooling system.

both share the same ducts with the heat pump designed to be put on top of an oil furnace.

we also have a pre warmer in between the 2 units
(a copper coil that is an open circuit to a hot water tank that the heater is bad but has a pressure release valve and works well as a pre warming tank)

one day we may change the heat coils to a thermostatic generator such as the heat piggy ( https://www.officialpiggypower.com/product-page/piggypower-cell-250 )



the reason for design is the relay on my woodstove thermostat broke…


[README.md](https://github.com/user-attachments/files/35704865/README.md)
# Thermostat with 1, 2 or 3 zones (ESP32-S3 Mini)

Controls a wood stove, and optionally a 1-stage heat pump and a spare zone, from a web page at
`http://thermostat.local/`. Closed circuit = heat. Open circuit = no heat call.

## Status: not ready to connect to real equipment

| Part | Status |
|------|--------|
| Boots, joins home Wi-Fi, page asks for the login | Checked on the board |
| Control rules | Simulated on a PC only |
| Web page buttons and settings | Tested against a stand-in only |
| DS18B20 sensors, relays, fans | **Not tested on hardware** |
| Pip friend | Refuses requests without a key. Not tested with the real Pip app |
| Heat pump and zone 3 | Disabled in the code |

## Safety

- A wood stove can overheat. Fit an **automatic high-limit switch** in series with its
  circuit. Software cannot open a stuck relay, and a manual air switch is not a limit.
- Keep working smoke and carbon monoxide alarms. Pip is not an alarm.
- **Never connect 24 V, or anything but 3.3 V signals, to an ESP32 pin.**
- The 24 V on the stove and heat pump is unconfirmed. Read the labels. If you find
  120/240 V, stop and use an electrician.
- Keep the stove's and heat pump's 24 V circuits separate from each other.
- Remove the old stove thermostat or put it in series. Never in parallel.
- The heat pump's defrost and safety controls stay on its own board. W, AUX and E
  (backup heat) are not controlled.

## Zones and sensors

Set `ZONE_COUNT` at the top of the sketch, then rebuild:

| ZONE_COUNT | Zones |
|------------|-------|
| 1 | Wood stove |
| 2 (default) | Wood stove and heat pump |
| 3 | Wood stove, heat pump and spare |

**One DS18B20 is enough.** Use 1 to 3, and choose 1, 2, 3 or None for each zone on the
page. Every zone starts on sensor 1. Leave unused sensor pins empty. A zone set to None,
or whose sensor fails, will not heat or cool.

If the stove and heat pump share a sensor, the heat pump's warmth counts for both. It can
hide a fire that has died down, and can clear Emergency Shutdown, so the stove may call
for air again. Give the stove its own sensor if you use both.

## Parts list

Quantities are the most each version can use. Sensors: one is the minimum for any version.

| Part | 1 zone | 2 zones | 3 zones | Notes |
|------|--------|---------|---------|-------|
| ESP32-S3 Mini, 4 MB flash | 1 | 1 | 1 | Have it. Solder a header or wires |
| DS18B20 temperature sensor | 1 | 1 to 2 | 1 to 3 | Waterproof type with a cable is easiest |
| Resistor, 4.7 k ohm | 1 | 1 to 2 | 1 to 3 | One per sensor, data wire to 3.3 V |
| Relay channels | 2 | 5 | 7 | 8-channel, or cheaper 2-channel modules (1, 3 or 4 of them). See below |
| Resistor, 10 k ohm | 2 | 5 | 7 | Each relay input to GND, keeps it off during startup. One more with the 2-channel modules for 2 or 3 zones |
| 5 V supply, 2 A | 1 | 1 | 1 | Powers the ESP32 and relay module |
| Stove high-limit switch | 1 | 1 | 1 | **Required.** Opens when hot, manual reset. Ask the stove maker |
| Fuse and holder | 1 | 2 | 3 | One per 24 V circuit, sized by its label or a technician |
| Thermostat wire, 18 AWG | as needed | as needed | as needed | For the 24 V side |
| Sensor wire, 3-conductor | as needed | as needed | as needed | Keep away from mains and motor wiring |
| Enclosure | 1 | 1 | 1 | Ventilated, away from the stove heat |
| Multimeter | 1 | 1 | 1 | For the relay tests |
| USB-C data cable | 1 | 1 | 1 | Have it. For flashing |

Fans on 120/240 V also need an enclosed contactor rated for the motor, fitted by an
electrician.

### Choosing the relays

- **3.3 V trigger** stated, and **high-level trigger** or an H/L jumper set to H
- Mechanical, with COM / NO / NC terminals
- Contacts rated at least 30 V AC/DC, 2 A, and above the circuit's real current
- Not solid-state: many leak or fail closed
- Powered from the 5 V supply, never from the ESP32's 3.3 V pin

Many 5 V modules do not switch reliably from 3.3 V, or are active-low. If yours is
active-low, set `ACTIVE_HIGH` to `false` in the sketch, rebuild, and fit the 10 k
resistors to 3.3 V instead of GND.

### Budget option: 2-channel relay modules

Often cheaper than an 8-channel module. Use one for 1 zone, three for 2 zones or four
for 3 zones. No code change if they are high-level trigger and work from 3.3 V.

| Module | Relay 1 | Relay 2 | Needed for |
|--------|---------|---------|------------|
| A: Wood stove | Heat, GPIO 4 | Fan, GPIO 5 | 1, 2 and 3 zones |
| B: Heat pump | Y, GPIO 6 | G, GPIO 7 | 2 and 3 zones |
| C: Heat pump | O or B, GPIO 8 | Spare: leave unconnected | 2 and 3 zones |
| D: Zone 3 | Heat, GPIO 9 | Fan, GPIO 10 | 3 zones |

- This keeps the stove's and heat pump's 24 V on separate modules. Do not use module C's
  spare relay for another zone.
- Power each module's VCC from the 5 V supply, not the ESP32's 3.3 V pin. Relays draw
  roughly 70 to 80 mA each, about 0.6 A for seven.
- Join the GND of every module, the 5 V supply and the ESP32.
- Fit a 10 k resistor from each input to GND, including the spare one.
- Use COM and NO, not NC. The contact ratings above still apply.

**Check the trigger type before buying.** Many common blue 2-channel modules are low-level
trigger and made for 5 V. With those, `ACTIVE_HIGH` must be `false`, the 10 k resistors
go to 3.3 V, and 3.3 V may not switch them off reliably, **which could leave the stove
calling for heat**. Look for "3.3 V" and "high level trigger", or an H/L jumper on each
channel. All modules must be the same type, because one setting covers every relay.

## Wiring

Work with all power off. Match the numbers printed on your board.

| Zone | Heat relay | Fan relay | Reversing valve relay | Sensor data (sensor 1, 2, 3) |
|------|------------|-----------|-----------------------|-------------|
| Wood stove | GPIO 4 | GPIO 5 | | GPIO 1 |
| Heat pump | GPIO 6 (Y) | GPIO 7 (G) | GPIO 8 (O or B) | GPIO 2 |
| Zone 3 | GPIO 9 | GPIO 10 | | GPIO 11 |

- **Sensor:** red to 3.3 V, black to GND, data to its pin, 4.7 k from data to 3.3 V.
  Any zone can use any sensor. Colors vary, so check the seller's listing. One sensor per pin.
- **Relay module:** inputs to the pins above, GND to ESP32 GND, power from 5 V.
- **Stove:** 24 V circuit -> fuse -> high-limit switch -> relay COM, relay NO -> stove.
- Use **NO**, not NC, so a dead board means no heat.
- **Heat pump, once confirmed:** R to the COM of its three relays. NO to Y, G and O/B.
  On some brands B is the common wire: connecting it as a valve can short the supply.
- Do not connect the 5 V supply and USB together unless your board allows it.

## Build the 2-zone hardware with the earlier flash

The pins are the same in the earlier 3-zone program and the 2-zone version, so you can
build now and flash later without rewiring. Serial Monitor shows which one you have: the
new one says `2 zone version` at startup. **Bench only: connect nothing to the stove or
heat pump.**

With the earlier program:

- **Stove:** works with one DS18B20 on GPIO 1.
- **Heat pump:** disabled, so its three relays stay off. It is disabled in the 2-zone
  version too, until its wiring is confirmed.
- **Sharing one sensor:** not available. The heat pump would need its own sensor on
  GPIO 2. With only one sensor, leave GPIO 2 empty.
- **Zone 3:** shows as Disabled. Leave GPIO 9, 10 and 11 empty.

You need one DS18B20, one 4.7 k resistor, 5 relay channels (2 to test only the stove), a
10 k resistor per relay input, and a 5 V supply.

Build order:

1. Unplug everything. Solder the header or wires.
2. Add the sensor and power up by USB only. The stove should show room temperature, and
   rise when you hold the sensor.
3. Unplug. Add the relay module and its 5 V supply, and join the grounds. Do not power
   the board from USB and 5 V together unless your board allows it.
4. With a multimeter on COM and NO, check that every relay is open when unpowered, during
   startup and in Off.
5. Set the stove to Heat with a target above the reading. It closes after up to 5
   minutes, and opens at once in Off.
6. Unplug the sensor while it is closed. It opens within a few seconds.

**Stop if a relay is closed during startup or in Off.** It is probably active-low: see
"Choosing the relays". Do not connect the stove until all six steps pass, 24 V is
confirmed and the high-limit switch is fitted.

## Install

1. In Arduino, install "esp32 by Espressif Systems". Built with 4.0.0.
2. Open `esp32-thermostat-3zone.ino`. Board: **ESP32S3 Dev Module**,
   **USB CDC On Boot: Enabled**, 4 MB flash.
3. Upload. If it is not found, hold BOOT while plugging in USB.
4. Open Serial Monitor at 115200 and press reset. Note the `Web login` password.

No extra libraries are needed. To flash without compiling, use the
`firmware-1zone`, `-2zone` or `-3zone` files from the zip: bootloader `0x0`, partitions `0x8000`, boot_app0 `0xe000`, main
program `0x10000`.

## Wi-Fi and the web page

1. Join the `ESP32-Thermostat` hotspot using the `Web login` password.
2. Open `http://192.168.4.1` and log in as `admin` with the same password.
3. Open **Wi-Fi setup**, enter your home Wi-Fi (2.4 GHz only), save.
4. Back on home Wi-Fi, open `http://thermostat.local/`. If it does not open, use the
   number address from Serial Monitor, and reserve it in your router.

"Reason 15" in Serial Monitor usually means the wrong Wi-Fi password. The page uses
plain HTTP: keep it on your home network and do not port-forward it. Passwords are
stored on the board unencrypted.

## Settings

| Setting | Default | Range |
|---------|---------|-------|
| Heat to: stove, zone 3 | 20 C | 5 to 35 C |
| Heat to: heat pump | 20 C | 10 to 30 C, separate from the stove |
| Cool to: heat pump only | 24 C | 16 to 32 C |
| Hysteresis | 1.0 C | 0.5 to 2.5 C (stove: also limited by the drop) |
| Sensor correction | 0 C | -5 to 5 C |
| Fan after run (not stove) | 120 s | 0 to 600 s |
| Emergency drop (stove) | 1.42 C | 0.5 to 5 C, at least half the hysteresis + 0.25 |
| After hours at temp (stove) | 4 h | 0.5 to 24 h |

## How it behaves

- Heat starts half the hysteresis below the target and stops half above it.
- At least 5 minutes off between runs, also after a power loss. At least 3 minutes on,
  except for Off, a fault, 45 C or Emergency Shutdown, which open the circuit at once.
- **Emergency Shutdown (stove):** after the set hours at temperature, a drop of the set
  amount opens the circuit. It stays open until the target is reached again, you lower
  the target to the current temperature, or you press reset. It survives a power loss.
  Adding wood lets the temperature rise so it can clear.
- **Stove fan:** runs only with a heat call, because it may feed the fire.
- **Heat pump:** the fan always runs with the compressor. Changing between heat and cool
  stops the compressor and waits 5 minutes before the valve moves.
- A missing or bad sensor opens that zone's circuit.
- Zones are independent: the heat pump does not back up the stove.

## Pip friend

Press **Pip friend > Share with Pip**. In Pip, choose Friends > Add a friend and enter the
thermostat's number address and the key. The key only reads one line of news. **Stop
sharing** erases it.

## Test before connecting anything

1. Relays powered, nothing on COM and NO but a multimeter. All must be open when
   unpowered, during startup and in Off.
2. Connect one sensor. The reading should match a room thermometer and rise when held.
3. Set the stove to Heat with a target above the reading. The relay closes within about
   5 minutes. Off opens it at once.
4. Unplug the sensor. The page shows a fault and the relay opens within a few seconds.
5. Cut the power. The relay opens.
6. Have the high-limit switch and the final wiring checked by a technician.

## Enabling the heat pump

Needs: confirmed 24 V, which of R, C, Y, G, O, B, W have wires, and the model number.
Then set `VALVE_ON_FOR_COOL` (O = true, B = false) and `HEATPUMP_CONFIRMED` to true in
the sketch, and rebuild. It does not suit mini-splits with a remote or brand-specific
wall panels. Zone 3 is enabled with `SPARE_ENABLED`.
