# Home Assistant heating monitor: Windmi

> ⚠️ Experimental and AI-assisted. Provided as is, with no warranty and no liability. See [DISCLAIMER](../DISCLAIMER.md).

## Modbus, flow, flue and tank sensors

Dec 3, 2026 · tvofi

## Summary

One ESP32 running ESPHome, mounted on a screw-terminal carrier inside a sealed box, reads the Windmi over Modbus and all four sensors for about 1,050 to 1,150 SEK delivered. It can also change the heat pump's mode, setpoints and heating curve. A cased Waveshare controller is described as Option B.

- **Tidier than the first proposal:** every field wire lands on a labelled screw terminal, the electronics sit in one closed box with cable glands, and only three cables leave it towards the heating system.
- **Cheaper electronics:** the controller, RS485 adapter, thermocouple amplifier and temperature probes come from AliExpress for about 295 SEK in total. The flow sensor and the press fittings come from Swedish stores.
- **Two separate flows are measured.** The heat pump reports its own pump flow over Modbus (register 102AH). The YF-B10 measures the circuit after the mixing valve, which is a different flow.
- **Verified** from the Rotenso manual: Modbus RTU, 9600 baud, 8 data bits, no parity, 1 stop bit, address 11, and the register list used in the YAML.
- **Not verified:** where the A, B and E terminals sit on your unit, AliExpress prices on the day you order, and store shipping fees. Each is listed under Open items.

## Design

![One ESP32 node reads every sensor and the heat pump](images/system-layout.png)

*system layout · 4 sensors, 1 controller, heat pump and Home Assistant*

A single controller does all four jobs, so there is one power supply, one firmware and one device in Home Assistant.

- **Controller:** a 38-pin ESP32 DevKitC plugged into a screw-terminal carrier board. The carrier breaks every pin out to a labelled terminal, so no soldering is needed.
- **Heat pump link:** a small TTL to RS485 adapter with automatic direction control. RS485 tolerates long runs, so the box stays in the boiler room and a twisted pair goes to the Windmi.
- **Flue temperature:** a type K probe with a 100 mm steel sheath reaches into the gas stream. It needs a MAX6675 amplifier, which sits in the box. The MAX6675 is chosen over the MAX31855 because it tolerates a probe whose tip is grounded to the flue.
- **Tank and floor return:** two DS18B20 probes share one wire pair and one GPIO.
- **Flow:** a brass YF-B10 turbine sensor gives pulses that the ESP32 counts.

**Alternatives.** The Waveshare ESP32-S3-RS485-CAN is described as Option B below. The Eletechsup ES38485 carrier has RS485 built in, but it wires RS485 to the same pins as the USB serial port, which complicates flashing, so it is not recommended.

## Shopping list

Parts total about 935 SEK, and shipping adds roughly 100 to 200 SEK across three stores. Prices marked "seen" were on the product page on 3 December 2026; "typical" ones are estimates, because AliExpress prices change daily. USD is converted at about 10 SEK.

### Electronics, AliExpress

| # | Part | Qty | Price (SEK) | Basis | Link |
|---|------|-----|-------------|-------|------|
| 1 | ESP32 DevKitC, 38 pins, USB-C | 1 | 45 | typical | search |
| 2 | Screw-terminal carrier for 38-pin ESP32, DIN-rail type, "38PIN only Board" | 1 | 75 | seen, $7.35 for a sister variant | item |
| 3 | TTL to RS485 module, automatic flow control, 3.3 V | 1 | 15 | typical | item |
| 4 | MAX6675 thermocouple module | 1 | 25 | typical | search |
| 5 | Type K probe, M8 thread, 100 mm sheath, 0 to 800 °C, choose "2m M8 K" or longer | 1 | 60 | typical | item |
| 6 | DS18B20 waterproof probe, 6 mm steel tip, 3 m cable | 2 | 40 | typical | search |
| 7 | Resistors: one 4.7 kΩ, one 10 kΩ, one 20 kΩ (an assortment kit is cheapest) | 1 | 20 | typical | any seller |
| 8 | Jumper wires, female to female, 10 cm | 1 pack | 15 | typical | any seller |

Subtotal about 295 SEK. Shipping to Sweden is usually free above roughly 100 SEK per order on "Choice" items, and VAT is charged at checkout. Allow up to 40 SEK and two to three weeks.

Buy items 1 and 2 from listings that state the same board width. 38-pin ESP32 boards come in a narrow and a wide version, and the carrier must match.

### Flow sensor and plumbing, Sweden

| # | Part | Qty | Price (SEK) | Basis | Link |
|---|------|-----|-------------|-------|------|
| 9 | YF-B10 brass flow sensor, G1" male, 2 to 50 L/min | 1 | 233 | seen | Amazon.se |
| 10 | V-press adapter 8270G, 28 mm x 1" female thread | 2 | 270 | seen, 135 each | Hornbach |
| 11 | V-press coupling 9270, 28 mm | 1 | 67 | seen | Hornbach |

Subtotal 570 SEK. Hornbach offers home delivery in about 2 to 4 working days or free pick-up in store; its delivery fee is shown at checkout and was not confirmed. The Amazon.se listing words its thread inconsistently, so confirm G1" male before ordering. AliExpress sells the same sensor for less, but no listing price was confirmed.

### Local hardware store

| # | Part | Qty | Price (SEK) | Basis |
|---|------|-----|-------------|-------|
| 12 | Junction box, IP55 or better, about 150 x 110 x 70 mm, with cable glands | 1 | 70 | typical |

### Assumed on hand

- USB phone charger, 5 V and at least 1 A, with a USB-C cable.
- Twisted-pair cable from the box to the heat pump. Leftover Cat5e works; the manual asks for shielded communication cable.
- Three-core cable to extend the flow sensor lead if needed.
- Thread sealant (flax and paste, or Loctite 55), cable ties, a little pipe insulation, aluminium tape.
- A V-profile press tool with a 28 mm jaw, owned or rented.

### Total

| Scope | Parts (SEK) | With shipping (SEK) |
|-------|-------------|---------------------|
| Everything | 935 | about 1,050 to 1,150 |
| Without flow sensor and fittings (items 9 to 11) | 365 | about 400 |

## Hardware installation

Build and test the box on a table first, then install the sensors one at a time. Flash the firmware before mounting anything (see Software).

### 1. Assemble the box

1. Plug the ESP32 into the carrier, with the USB port facing a box wall so the cable can enter through a gland.
2. Fix the carrier in the junction box with screws or double-sided foam tape. Fix the RS485 module and the MAX6675 module beside it.
3. Wire the two modules to the carrier with jumper wires, following the wiring table below.
4. Fit the three resistors directly in the carrier's screw terminals (wiring table).
5. Fit one cable gland per cable: USB power, RS485, thermocouple, flow sensor, and one shared by the two DS18B20 leads.
6. Mount the box on a wall in the boiler room, away from the flue and above any possible leak.

### 2. Heat pump Modbus cable

1. Switch the heat pump off at its isolator before opening any cover. Mains voltage is present inside the control box.
2. Find the Modbus connector. The manual says it is "a connector provided for this purpose inside the control box". A community guide for the Windmi connects to terminals marked A, B and E. Confirm the labels on your unit or in the wiring diagram inside the cover.
3. Run the twisted pair from the box to the heat pump, in a separate conduit from power cables. Connect one pair: A to A, B to B.
4. Leave E unconnected at first. If communication is unreliable, connect E to GND on the RS485 module with a spare conductor.
5. Earth the cable shield at one end only.
6. The factory settings are address 11 and 9600 baud. If the wired controller's service menu shows them, check that they are unchanged.

### 3. Flow sensor on the 28 mm pipe

The sensor goes on the pipe after the mixing valve. Water there is mixed down, so it stays well inside the sensor family's typical limit of about 80 °C.

![Flow sensor assembly, side view](images/flow-sensor-assembly.png)

*flow sensor assembly · side view*

The pipe stub and the coupling are only needed when the pipe cannot flex enough to enter the second adapter.

1. Choose a straight section after the mixing valve with about 25 cm clear, and leave a few pipe diameters of straight pipe before the sensor.
2. On the bench, screw one press adapter onto each end of the sensor with thread sealant. Note the flow arrow on the sensor body. Tighten on the brass hexes only.
3. Isolate and drain that part of the system.
4. Cut out a pipe section. Its length is the assembly's length minus the two socket insertion depths. Deburr the pipe ends and mark the insertion depth on each.
5. Push one adapter onto one pipe end. If the pipe cannot flex enough to enter the second socket, shorten the cut by a further 60 mm, press a stub of the removed pipe into the second adapter, and join stub and pipe with the 28 mm coupling.
6. Press all sockets with the V-profile 28 mm jaw. Refill, bleed and check for leaks at working temperature.
7. Route the sensor lead away from hot pipes to the box.

A turbine sensor adds some pressure drop. Check afterwards that the circulation pump still delivers the flow it did before.

### 4. Flue gas probe

![Flue probe, side view, not to scale](images/flue-probe.png)

*flue probe · side view, not to scale*

1. Use the existing measuring hole in the flue pipe if there is one. Otherwise drill an 8.5 mm hole in the connecting flue pipe, 30 to 50 cm after the furnace outlet.
2. Insert the probe so its tip sits near the centre of the pipe. Clamp it with an M8 nut on each side of the sheet metal.
3. Route the lead away from the flue surface. The lead's insulation tolerates far less heat than the sheath.
4. Do not extend a thermocouple lead with ordinary copper wire; it adds error. Order a lead long enough to reach the box.
5. If your chimney sweep has views on holes in the flue, ask before drilling.

### 5. Buffer tank and floor return probes

![Probe placement, tank and floor return](images/probe-placement.png)

*probe placement · tank and floor return*

1. Tank: push one DS18B20 to the bottom of the existing dip pipe. A dab of thermal paste improves contact. Plug the pipe opening with a little insulation.
2. Floor return: clean a spot on the return pipe, hold the second probe flat against it with two cable ties or aluminium tape, and wrap at least 10 cm of pipe insulation over it.
3. Join both leads at the box: red to red, black to black, yellow to yellow.

## Wiring table

Every connection lands on a carrier terminal named after the ESP32 pin. The pins match the YAML below.

![Wiring, four devices, one panel each](images/wiring.png)

*wiring · four devices, one panel each*

Read each panel left to right: a device pin, its wire, and the carrier terminal it lands on. The table below repeats the same connections.

| Device | Device pin or wire | Carrier terminal | Note |
|--------|--------------------|------------------|------|
| RS485 module | VCC | 3V3 | |
| RS485 module | GND | GND | |
| RS485 module | TXD | GPIO17 | If there is no reply from the heat pump, swap these two wires; module labelling varies |
| RS485 module | RXD | GPIO16 | |
| RS485 module | A | heat pump A | twisted pair |
| RS485 module | B | heat pump B | twisted pair |
| MAX6675 | VCC | 3V3 | 3.3 V keeps its output safe for the ESP32 |
| MAX6675 | GND | GND | |
| MAX6675 | SCK | GPIO18 | |
| MAX6675 | SO | GPIO19 | |
| MAX6675 | CS | GPIO5 | |
| MAX6675 | T+ and T- | thermocouple leads | If the reading falls when the tip is warmed, swap the two leads |
| DS18B20, both | red | 3V3 | |
| DS18B20, both | black | GND | |
| DS18B20, both | yellow (data) | GPIO4 | |
| 4.7 kΩ resistor | | between GPIO4 and 3V3 | 1-Wire pull-up, one for both probes |
| Flow sensor | red | 5V (VIN) | |
| Flow sensor | black | GND | |
| Flow sensor | yellow (pulse) | through the 10 kΩ resistor to GPIO27 | |
| 20 kΩ resistor | | between GPIO27 and GND | with the 10 kΩ it divides the 5 V pulse down to 3.3 V |
| Power | USB-C cable | ESP32 USB port | from the phone charger |

Two terminals can share a screw. Where three wires meet (GND, 3V3), use a Wago lever connector or the carrier's duplicate pin headers.

## Option B: Waveshare ESP32-S3-RS485-CAN

The Waveshare board is tidier and electrically safer on the heat pump link, but not tidier for the sensors, and it costs about 185 SEK more. Choose it if the cable to the heat pump is long or you see communication errors with Option A.

| | Option A: ESP32 on carrier | Option B: Waveshare |
|---|---|---|
| RS485 | Separate module, not isolated | Built in, isolated, on screw terminals, 120 Ω jumper |
| Housing | Your own junction box | DIN-rail case, 91.6 x 23.3 x 58.7 mm |
| Power | 5 V USB | 7 to 36 V on screw terminals, or USB-C |
| Sensor wiring | Every pin on a screw terminal | Two pins on a small 4-pin plug (cable included); the rest on a 2.0 mm pin header |
| Extra box needed | No | Yes, a small one for the MAX6675 and the resistors |
| Price | about 135 SEK (items 1 to 3) | about 300 SEK ($29.69 seen on AliExpress), plus 2.0 mm jumper leads, about 20 SEK |

**What changes in the build.**

- Items 1, 2 and 3 of the shopping list are replaced by the Waveshare board.
- The heat pump pair goes straight to the board's A+ and B- terminals.
- The 4-pin plug carries GND, 3V3, GPIO1 and GPIO2. Use GPIO1 for the 1-Wire bus and GPIO2 for the flow pulse, with the same resistors as in the wiring table.
- The MAX6675 needs three more pins and the flow sensor needs 5 V. Both must come from the 2.0 mm header. Its pinout could not be confirmed from Waveshare's pages, so read it off the schematic before wiring.

**What changes in the YAML.** The RS485 pins below come from a community write-up, not from Waveshare. This variant also passes `esphome config`.

```yaml
esp32:
  board: esp32-s3-devkitc-1
  flash_size: 16MB
  framework:
    type: esp-idf

uart:
  id: uart_hp
  tx_pin: GPIO17
  rx_pin: GPIO18
  baud_rate: 9600
  data_bits: 8
  parity: NONE
  stop_bits: 1

modbus:
  id: modbus_hp
  uart_id: uart_hp
  flow_control_pin: GPIO21
  send_wait_time: 250ms

one_wire:
  - platform: gpio
    pin: GPIO1

# flow sensor: change the pulse_counter pin number to GPIO2
# MAX6675: set clk_pin, miso_pin and cs_pin to three free header pins
```

## Software

ESPHome builds the firmware from one YAML file, and Home Assistant discovers the device by itself. The configuration below reads every documented heat pump register and exposes the writable ones as controls.

### 1. Install ESPHome and create the device

1. In Home Assistant open Settings, Add-ons, Add-on store, and install ESPHome Device Builder. Start it and open its web UI.
2. Click New device, name it `heating-monitor`, choose ESP32, and skip the first install.
3. Click Secrets (top right) and add the four lines from the secrets block below, with your own values.
4. Click Edit on the new device, delete everything, and paste the full configuration.
5. Connect the ESP32 to your computer by USB. Click Install, then "Plug into this computer". Use Chrome or Edge. Later updates go over Wi-Fi.
6. Home Assistant shows "New device discovered" under Settings, Devices and services. Click Configure and enter the API key from your secrets.

```yaml
# secrets.yaml
wifi_ssid: "your-wifi-name"
wifi_password: "your-wifi-password"
api_key: "paste a key generated at https://esphome.io/components/api/"
ota_password: "choose-a-password"
```

The full configuration in the next step passes `esphome config` on ESPHome 2026.11.2. It has not been compiled or run on hardware.

### 2. Full configuration

The same file lives in this repository as [heating-monitor.yaml](../heating-monitor.yaml).

```yaml
substitutions:
  name: heating-monitor
  friendly_name: Heating monitor
  hp_address: "11"            # Windmi Modbus address, factory default
  flow_k: "6.0"               # YF-B10 nominal: f [Hz] = 6 x Q [L/min] - 8
  flow_offset: "8.0"
  # Replace both after the first boot (step 3)
  tank_addr: "0x0000000000000001"
  return_addr: "0x0000000000000002"

esphome:
  name: ${name}
  friendly_name: ${friendly_name}

esp32:
  board: esp32dev
  framework:
    type: esp-idf

logger:
  level: INFO

api:
  encryption:
    key: !secret api_key

ota:
  - platform: esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    ssid: "${name} fallback"

captive_portal:

# ---------- Heat pump: Modbus RTU over RS485 ----------
uart:
  id: uart_hp
  tx_pin: GPIO17
  rx_pin: GPIO16
  baud_rate: 9600
  data_bits: 8
  parity: NONE
  stop_bits: 1

modbus:
  id: modbus_hp
  uart_id: uart_hp
  send_wait_time: 250ms

modbus_controller:
  - id: windmi
    modbus_id: modbus_hp
    address: ${hp_address}
    update_interval: 30s
    command_throttle: 200ms

# ---------- 1-Wire bus for the DS18B20 probes ----------
one_wire:
  - platform: gpio
    pin: GPIO4

# ---------- SPI bus for the MAX6675 ----------
spi:
  clk_pin: GPIO18
  miso_pin: GPIO19

# ---------- Templates for heat pump registers (ESPHome ignores keys that start with a dot) ----------
.t: &t          # temperature, register = degrees C x 10, -40 means "no sensor"
  platform: modbus_controller
  modbus_controller_id: windmi
  register_type: holding
  value_type: S_WORD
  unit_of_measurement: "°C"
  device_class: temperature
  state_class: measurement
  accuracy_decimals: 1
  filters:
    - multiply: 0.1
    - lambda: 'return x <= -39.9 ? NAN : x;'
.val: &val      # measured value
  platform: modbus_controller
  modbus_controller_id: windmi
  register_type: holding
  value_type: U_WORD
  state_class: measurement
.diag: &diag    # diagnostic value
  platform: modbus_controller
  modbus_controller_id: windmi
  register_type: holding
  value_type: U_WORD
  entity_category: diagnostic
.bin: &bin      # on/off status, bit 0 unless a bitmask is given
  platform: modbus_controller
  modbus_controller_id: windmi
  register_type: holding
  bitmask: 1
.alarm: &alarm  # one alarm bit
  platform: modbus_controller
  modbus_controller_id: windmi
  register_type: holding
  device_class: problem
  entity_category: diagnostic
.nt: &nt        # writable temperature, register = degrees C x 10
  platform: modbus_controller
  modbus_controller_id: windmi
  value_type: S_WORD
  multiply: 10
  step: 0.5
  unit_of_measurement: "°C"
  mode: box
  entity_category: config
.clock: &clock  # writable time of day shown as HHMM (2230 = 22:30); register = hours x 256 + minutes
  platform: modbus_controller
  modbus_controller_id: windmi
  value_type: U_WORD
  min_value: 0
  max_value: 2359
  step: 1
  mode: box
  entity_category: config
  lambda: |-
    int v = (int) x;
    return (float) ((v >> 8) * 100 + (v & 0xFF));
  write_lambda: |-
    int v = (int) x;
    payload.push_back((uint16_t) ((v / 100) * 256 + (v % 100)));
    return x;
.sel: &sel      # writable choice
  platform: modbus_controller
  modbus_controller_id: windmi
  value_type: U_WORD
  entity_category: config
.sw: &sw        # writable on/off
  platform: modbus_controller
  modbus_controller_id: windmi
  register_type: holding
  bitmask: 1
  entity_category: config
.di_opts: &di_opts {"Disabled": 0, "Power limit (night mode)": 1, "Load shed": 2, "Anti-legionella request": 3, "Hot water request": 4, "Hot water priority": 5}
.do_opts: &do_opts {"Disabled": 0, "Unit in alarm": 1, "Standby": 2, "Running": 3, "Cooling": 4, "Heating": 5, "Hot water": 6, "Defrost": 7, "Controlled by Modbus": 8}
.day_opts: &day_opts {"Never": 0, "Every day": 254, "Monday to Friday": 248, "Saturday and Sunday": 6}

sensor:
  # ----- Local sensors -----
  - platform: dallas_temp
    address: ${tank_addr}
    name: "Buffer tank temperature"
    update_interval: 30s

  - platform: dallas_temp
    address: ${return_addr}
    name: "Floor heating return temperature"
    update_interval: 30s

  - platform: max6675
    name: "Flue gas temperature"
    cs_pin: GPIO5
    update_interval: 10s
    accuracy_decimals: 0

  - platform: pulse_counter
    id: circuit_flow
    name: "Circuit flow"
    pin:
      number: GPIO27
      mode: INPUT
    update_interval: 10s
    unit_of_measurement: "L/min"
    accuracy_decimals: 1
    state_class: measurement
    icon: mdi:water-pump
    filters:
      - lambda: |-
          // pulse_counter reports pulses per minute
          float hz = x / 60.0;
          if (hz < 1.0) return 0.0;
          return (hz + ${flow_offset}) / ${flow_k};

  - platform: wifi_signal
    name: "WiFi signal"
    update_interval: 60s

  # ----- Heat pump: water and refrigerant temperatures -----
  - {<<: *t, name: "HP outdoor air temperature", address: 0x0001}
  - {<<: *t, name: "HP indoor air temperature", address: 0x0002}
  - {<<: *t, name: "HP entering water temperature", address: 0x0003, id: hp_ewt}
  - {<<: *t, name: "HP leaving water temperature", address: 0x0004, id: hp_lwt}
  - {<<: *t, name: "HP refrigerant liquid temperature", address: 0x0005}
  - {<<: *t, name: "HP compressor discharge temperature", address: 0x000A}
  - {<<: *t, name: "HP outdoor coil temperature", address: 0x000B}
  - {<<: *t, name: "HP hot water tank temperature", address: 0x00CE}
  - {<<: *t, name: "HP leaving water temperature at plate exchanger", address: 0x1008}
  - {<<: *t, name: "HP inverter cooling pipe temperature", address: 0x1013}
  - {<<: *t, name: "HP inverter module temperature", address: 0x1023}
  - {<<: *t, name: "HP defrost reference temperature", address: 0x1024}
  - {<<: *t, name: "HP target discharge temperature", address: 0x1026}
  # ----- Heat pump: compressor, pump, fans, valve -----
  - {<<: *val, name: "HP compressor frequency", address: 0x0017, unit_of_measurement: "Hz", accuracy_decimals: 1, filters: [{multiply: 0.1}]}
  - {<<: *val, name: "HP compressor frequency target", address: 0x100F, unit_of_measurement: "Hz", accuracy_decimals: 1, filters: [{multiply: 0.1}]}
  - {<<: *val, name: "HP pump speed", address: 0x0055, unit_of_measurement: "%"}
  - {<<: *val, id: hp_flow, name: "HP water flow", address: 0x102A, unit_of_measurement: "m³/h", accuracy_decimals: 2, filters: [{multiply: 0.01}]}
  - {<<: *val, name: "HP fan speed level", address: 0x1005}                    # 0 to 8
  - {<<: *val, name: "HP upper fan speed", address: 0x101D, unit_of_measurement: "rpm", filters: [{multiply: 10}]}
  - {<<: *val, name: "HP lower fan speed", address: 0x101E, unit_of_measurement: "rpm", filters: [{multiply: 10}]}
  - {<<: *val, name: "HP upper fan speed target", address: 0x101A, unit_of_measurement: "rpm", filters: [{multiply: 10}]}
  - {<<: *val, name: "HP lower fan speed target", address: 0x101B, unit_of_measurement: "rpm", filters: [{multiply: 10}]}
  - {<<: *val, name: "HP expansion valve opening", address: 0x1012, unit_of_measurement: "steps", filters: [{multiply: 4}]}
  - {<<: *val, name: "HP expansion valve opening target", address: 0x101C, unit_of_measurement: "steps", filters: [{multiply: 4}]}
  # ----- Heat pump: capacity and electrical -----
  - {<<: *val, name: "HP rated capacity", address: 0x1006, unit_of_measurement: "kW"}
  - {<<: *val, name: "HP capacity demand from water side", address: 0x1001}   # index, the manual gives no unit
  - {<<: *val, name: "HP capacity demand after outdoor unit limits", address: 0x1002}
  - {<<: *val, name: "HP capacity output", address: 0x1004}
  - {<<: *val, name: "HP AC current", address: 0x1014, unit_of_measurement: "A", device_class: current, filters: [{multiply: 2}]}
  - {<<: *val, name: "HP DC current", address: 0x1015, unit_of_measurement: "A", device_class: current, filters: [{multiply: 4}]}
  - {<<: *val, name: "HP AC voltage", address: 0x1016, unit_of_measurement: "V", device_class: voltage}
  - {<<: *val, name: "HP DC bus voltage", address: 0x1017, unit_of_measurement: "V", device_class: voltage, filters: [{multiply: 0.5}]}
  - {<<: *val, name: "HP compressor runtime", address: 0x0174, unit_of_measurement: "h", state_class: total_increasing}
  - {<<: *val, name: "HP pump runtime", address: 0x0176, unit_of_measurement: "h", state_class: total_increasing}
  # ----- Heat pump: diagnostics -----
  - {<<: *diag, name: "HP alarm word 1", address: 0x1009}                      # 0 = no hydraulic alarm; single alarms are binary sensors below
  - {<<: *diag, name: "HP alarm word 2", address: 0x100A}
  - {<<: *diag, name: "HP alarm word 3", address: 0x100B}
  - {<<: *diag, name: "HP alarm word 4", address: 0x100C}
  - {<<: *diag, name: "HP outdoor program version", address: 0x1020}
  - {<<: *diag, name: "HP outdoor EEPROM version", address: 0x1021}
  - {<<: *diag, name: "HP outdoor board checksum high", address: 0x1027}
  - {<<: *diag, name: "HP outdoor board checksum low", address: 0x1028}
  - {<<: *diag, name: "HP indoor board checksum high", address: 0x1029}
  - {<<: *diag, name: "HP indoor board checksum low", address: 0x1030}
  - {<<: *diag, name: "HP Modbus baud rate", address: 0x1031, unit_of_measurement: "Bd", filters: [{multiply: 100}]}
  - {<<: *diag, name: "HP Modbus address", address: 0x1033}                    # row 132 in the newer manual edition
  # values shown as text further down
  - {<<: *val, id: hp_mode_raw, internal: true, address: 0x002D}
  - {<<: *val, id: hp_dhw_mode_raw, internal: true, address: 0x00C9}
  - {<<: *val, id: hp_p6_raw, internal: true, address: 0x1022}
  - {<<: *val, id: hp_parity_raw, internal: true, address: 0x1032}

  # ----- Heat pump thermal output, calculated -----
  - platform: template
    name: "HP thermal power"
    unit_of_measurement: "kW"
    device_class: power
    state_class: measurement
    accuracy_decimals: 2
    update_interval: 30s
    lambda: |-
      if (isnan(id(hp_flow).state) || isnan(id(hp_lwt).state) || isnan(id(hp_ewt).state)) return NAN;
      // kW = m3/h x K x 1.163
      return id(hp_flow).state * (id(hp_lwt).state - id(hp_ewt).state) * 1.163;

binary_sensor:
  # ----- Status -----
  - {<<: *bin, name: "HP night mode limiting compressor", address: 0x0044}
  - {<<: *bin, name: "HP eco mode", address: 0x0067}
  - {<<: *bin, name: "HP flow switch closed", address: 0x0069}
  - {<<: *bin, name: "HP discrete input 5 closed", address: 0x006A}
  - {<<: *bin, name: "HP discrete input 6 closed", address: 0x006B}
  - {<<: *bin, name: "HP discrete input 7 closed", address: 0x006C}
  - {<<: *bin, name: "HP discrete input 8 closed", address: 0x006D}
  - {<<: *bin, name: "HP hot water valve open", address: 0x00D2}
  - {<<: *bin, name: "HP low pressure switch", address: 0x101F, device_class: problem}
  - {<<: *bin, name: "HP high pressure switch", address: 0x101F, bitmask: 2, device_class: problem}
  # ----- Outdoor unit outputs (register 100EH) -----
  - {<<: *bin, name: "HP fan output high", address: 0x100E, bitmask: 0x01}
  - {<<: *bin, name: "HP fan output low", address: 0x100E, bitmask: 0x02}
  - {<<: *bin, name: "HP compressor heater", address: 0x100E, bitmask: 0x04}
  - {<<: *bin, name: "HP base pan heater", address: 0x100E, bitmask: 0x08}
  - {<<: *bin, name: "HP power PTC output", address: 0x100E, bitmask: 0x10}
  - {<<: *bin, name: "HP solenoid valve 1", address: 0x100E, bitmask: 0x20}
  - {<<: *bin, name: "HP four-way valve", address: 0x100E, bitmask: 0x40}
  - {<<: *bin, name: "HP solenoid valve 2", address: 0x100E, bitmask: 0x80}
  # ----- Why the compressor frequency is being limited (registers 1019H and 1025H) -----
  - {<<: *bin, name: "HP limit: outdoor coil temperature", address: 0x1019, bitmask: 0x01, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: outdoor air temperature", address: 0x1019, bitmask: 0x02, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: discharge temperature", address: 0x1019, bitmask: 0x04, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: supply voltage", address: 0x1019, bitmask: 0x08, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: current", address: 0x1019, bitmask: 0x10, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: inverter module temperature", address: 0x1019, bitmask: 0x20, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: night mode", address: 0x1019, bitmask: 0x40, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: leaving water temperature", address: 0x1019, bitmask: 0x80, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: water temperature difference", address: 0x1025, bitmask: 0x01, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: heating superheat", address: 0x1025, bitmask: 0x02, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: minimum frequency for outdoor temperature", address: 0x1025, bitmask: 0x04, entity_category: diagnostic}
  - {<<: *bin, name: "HP limit: cooling refrigerant temperature", address: 0x1025, bitmask: 0x08, entity_category: diagnostic}
  # ----- Alarms, hydraulic side (register 1009H; codes as on the wired controller) -----
  - {<<: *alarm, name: "HP alarm E0 water flow switch", address: 0x1009, bitmask: 0x0001}
  - {<<: *alarm, name: "HP alarm E1 communication with outdoor board", address: 0x1009, bitmask: 0x0002}
  - {<<: *alarm, name: "HP alarm E2 water sensor after electric heater", address: 0x1009, bitmask: 0x0004}
  - {<<: *alarm, name: "HP alarm E3 refrigerant gas sensor", address: 0x1009, bitmask: 0x0008}
  - {<<: *alarm, name: "HP alarm E4 refrigerant liquid sensor", address: 0x1009, bitmask: 0x0010}
  - {<<: *alarm, name: "HP alarm E5 outdoor unit fault", address: 0x1009, bitmask: 0x0020}
  - {<<: *alarm, name: "HP alarm E6 hot water tank sensor", address: 0x1009, bitmask: 0x0040}
  - {<<: *alarm, name: "HP alarm E7 entering water sensor", address: 0x1009, bitmask: 0x0080}
  - {<<: *alarm, name: "HP alarm E8 leaving water sensor", address: 0x1009, bitmask: 0x0100}
  - {<<: *alarm, name: "HP alarm E9 communication with wired controller", address: 0x1009, bitmask: 0x0200}
  - {<<: *alarm, name: "HP alarm EA second zone sensor", address: 0x1009, bitmask: 0x0400}
  - {<<: *alarm, name: "HP alarm EB auxiliary heat source sensor", address: 0x1009, bitmask: 0x0800}
  # ----- Alarms, water protections (register 100AH) -----
  - {<<: *alarm, name: "HP alarm P1 water temperature difference too large", address: 0x100A, bitmask: 0x0002}
  - {<<: *alarm, name: "HP alarm P2 water flow too low", address: 0x100A, bitmask: 0x0004}
  - {<<: *alarm, name: "HP alarm P3 water temperature difference abnormal", address: 0x100A, bitmask: 0x0008}
  - {<<: *alarm, name: "HP alarm P6 electric heater overheat", address: 0x100A, bitmask: 0x0040}
  # ----- Alarms, outdoor unit (registers 100BH and 100CH; codes as on the outdoor board display) -----
  - {<<: *alarm, name: "HP outdoor alarm coil sensor", address: 0x100B, bitmask: 0x0001}
  - {<<: *alarm, name: "HP outdoor alarm discharge sensor", address: 0x100B, bitmask: 0x0002}
  - {<<: *alarm, name: "HP outdoor alarm refrigerant temperature too high", address: 0x100B, bitmask: 0x0008}
  - {<<: *alarm, name: "HP outdoor alarm inverter protection 3 times in 30 min", address: 0x100B, bitmask: 0x0010}
  - {<<: *alarm, name: "HP outdoor alarm AC voltage abnormal", address: 0x100B, bitmask: 0x0020}
  - {<<: *alarm, name: "HP outdoor alarm outdoor air sensor", address: 0x100B, bitmask: 0x0040}
  - {<<: *alarm, name: "HP outdoor alarm overcurrent", address: 0x100B, bitmask: 0x0080}
  - {<<: *alarm, name: "HP outdoor alarm P6 inverter module protection", address: 0x100B, bitmask: 0x0100}
  - {<<: *alarm, name: "HP outdoor alarm H6 discharge too hot 3 times in 100 min", address: 0x100B, bitmask: 0x0200}
  - {<<: *alarm, name: "HP outdoor alarm H12 inverter too hot 3 times in 60 min", address: 0x100B, bitmask: 0x0400}
  - {<<: *alarm, name: "HP outdoor alarm E10 EEPROM", address: 0x100B, bitmask: 0x0800}
  - {<<: *alarm, name: "HP outdoor alarm P1 high pressure", address: 0x100B, bitmask: 0x1000}
  - {<<: *alarm, name: "HP outdoor alarm H5 low pressure 3 times in 30 min", address: 0x100B, bitmask: 0x2000}
  - {<<: *alarm, name: "HP outdoor alarm H9 fan motor 2 times in 10 min", address: 0x100B, bitmask: 0x4000}
  - {<<: *alarm, name: "HP outdoor alarm P5 coil too hot", address: 0x100B, bitmask: 0x8000}
  - {<<: *alarm, name: "HP outdoor alarm E2 communication with hydraulic board", address: 0x100C, bitmask: 0x0001}
  - {<<: *alarm, name: "HP outdoor alarm P9 fan motor", address: 0x100C, bitmask: 0x0002}
  - {<<: *alarm, name: "HP outdoor alarm Pb inverter module too hot", address: 0x100C, bitmask: 0x0004}
  - {<<: *alarm, name: "HP outdoor alarm H7 unit count decreased", address: 0x100C, bitmask: 0x0008}
  - {<<: *alarm, name: "HP outdoor alarm H10 overcurrent 3 times in 60 min", address: 0x100C, bitmask: 0x0010}
  - {<<: *alarm, name: "HP outdoor alarm P4 discharge temperature", address: 0x100C, bitmask: 0x0020}
  - {<<: *alarm, name: "HP outdoor alarm Ec cooling pipe sensor", address: 0x100C, bitmask: 0x0040}
  - {<<: *alarm, name: "HP outdoor alarm P2 low pressure", address: 0x100C, bitmask: 0x0080}

text_sensor:
  - platform: template
    name: "HP running mode"
    update_interval: 30s
    lambda: |-
      if (isnan(id(hp_mode_raw).state)) return {};
      switch ((int) id(hp_mode_raw).state) {
        case 0: return {"Off"};
        case 1: return {"Cooling"};
        case 2: return {"Heating"};
        case 4: return {"Hot water"};
        case 7: return {"Defrost"};
        case 20: return {"Anti-freeze"};
        default: return {"Unknown"};
      }
  - platform: template
    name: "HP hot water mode"
    update_interval: 30s
    lambda: |-
      if (isnan(id(hp_dhw_mode_raw).state)) return {};
      switch ((int) id(hp_dhw_mode_raw).state) {
        case 0: return {"Eco"};
        case 1: return {"Anti-legionella"};
        case 2: return {"Regular"};
        default: return {"Unknown"};
      }
  - platform: template
    name: "HP inverter protection reason"
    entity_category: diagnostic
    update_interval: 30s
    lambda: |-
      if (isnan(id(hp_p6_raw).state)) return {};
      switch ((int) id(hp_p6_raw).state) {
        case 0: return {"None"};
        case 1: return {"DC voltage too low"};
        case 2: return {"DC voltage too high"};
        case 4: return {"Motor control synchronisation error"};
        case 5: return {"Compressor speed fault"};
        case 7: return {"Phase error"};
        case 8: return {"Compressor speed change fault"};
        case 9: return {"Compressor speed incorrect"};
        case 10: return {"Inverter module error"};
        default: return {"Unknown"};
      }
  - platform: template
    name: "HP Modbus parity"
    entity_category: diagnostic
    update_interval: 60s
    lambda: |-
      if (isnan(id(hp_parity_raw).state)) return {};
      switch ((int) id(hp_parity_raw).state) {
        case 0: return {"None"};
        case 1: return {"Odd"};
        case 2: return {"Even"};
        default: return {"Unknown"};
      }

# ---------- Heat pump: writable registers ----------
select:
  - <<: *sel
    name: "HP operating mode"
    address: 0x002C
    # modes 3 to 5 (cooling, heating or hot water alone) exist only on the factory's own-brand units
    optionsmap: {"Off": 0, "Cooling + hot water": 1, "Heating + hot water": 2}
  - <<: *sel
    name: "HP occupancy mode"
    address: 0x0029
    optionsmap: {"Away": 0, "Sleep": 1, "Home": 2}
  - <<: *sel
    name: "HP controlled by"
    address: 0x0209
    optionsmap: {"Dry contacts": 1, "Wired controller": 2}
  - <<: *sel
    name: "HP regulates on"
    address: 0x100D
    optionsmap: {"Water temperature": 0, "Room air temperature": 1}
  - <<: *sel
    name: "HP backup heat sources"
    address: 0x0259
    optionsmap: {"Loop heaters + hot water heater + boiler": 0, "Loop heaters + hot water heater": 1, "Hot water heater + boiler": 2, "Loop heaters + boiler": 3, "Hot water heater only": 4, "Boiler only": 5, "Loop heaters only": 6, "No backup": 7}
  - <<: *sel
    name: "HP heating curve"
    address: 0x0245
    value_type: S_WORD
    optionsmap: {"Fixed setpoint": -1, "Custom curve": 0, "Curve 1": 1, "Curve 2": 2, "Curve 3": 3, "Curve 4": 4, "Curve 5": 5, "Curve 6": 6, "Curve 7": 7, "Curve 8": 8, "Curve 9": 9, "Curve 10": 10, "Curve 11": 11, "Curve 12": 12}
  - <<: *sel
    name: "HP cooling curve"
    address: 0x024A
    value_type: S_WORD
    optionsmap: {"Fixed setpoint": -1, "Custom curve": 0, "Curve 1": 1, "Curve 2": 2}
  - {<<: *sel, name: "HP discrete input 5 function", address: 0x01F6, optionsmap: *di_opts}
  - {<<: *sel, name: "HP discrete input 6 function", address: 0x01F7, optionsmap: *di_opts}
  - {<<: *sel, name: "HP discrete input 7 function", address: 0x01F8, optionsmap: *di_opts}
  - {<<: *sel, name: "HP discrete input 8 function", address: 0x01F9, optionsmap: *di_opts}
  - {<<: *sel, name: "HP discrete output 5 function", address: 0x01F4, optionsmap: *do_opts}
  - {<<: *sel, name: "HP discrete output 8 function", address: 0x01FA, optionsmap: *do_opts}
  - {<<: *sel, name: "HP discrete output 9 function", address: 0x01FB, optionsmap: *do_opts}
  # day schedules are bitmaps (Monday = bit 7 ... Sunday = bit 1); other combinations must be set on the controller
  - {<<: *sel, name: "HP hot water schedule days", address: 0x02C7, optionsmap: *day_opts}
  - {<<: *sel, name: "HP anti-legionella days", address: 0x02CA, optionsmap: *day_opts}

number:
  # water side
  - {<<: *nt, name: "HP water setpoint", address: 0x0033, min_value: 5, max_value: 63}
  - {<<: *nt, name: "HP occupied heating water setpoint", address: 0x0191, min_value: 25, max_value: 63}
  - {<<: *nt, name: "HP unoccupied heating water offset", address: 0x0192, min_value: -20, max_value: 0}
  - {<<: *nt, name: "HP eco heating water offset", address: 0x0193, min_value: -20, max_value: 0}
  - {<<: *nt, name: "HP occupied cooling water setpoint", address: 0x0197, min_value: 5, max_value: 25}
  - {<<: *nt, name: "HP unoccupied cooling water offset", address: 0x0198, min_value: 0, max_value: 10}
  - {<<: *nt, name: "HP eco cooling water offset", address: 0x0199, min_value: 0, max_value: 10}
  - {<<: *nt, name: "HP water delta-T setpoint", address: 0x0239, min_value: 3.5, max_value: 5}
  # room air side
  - {<<: *nt, name: "HP occupied heating air setpoint", address: 0x01A5, min_value: 16, max_value: 32}
  - {<<: *nt, name: "HP unoccupied heating air offset", address: 0x01A6, min_value: -20, max_value: 0}
  - {<<: *nt, name: "HP eco heating air offset", address: 0x01A7, min_value: -20, max_value: 0}
  - {<<: *nt, name: "HP occupied cooling air setpoint", address: 0x01A8, min_value: 16, max_value: 32}
  - {<<: *nt, name: "HP unoccupied cooling air offset", address: 0x01A9, min_value: 0, max_value: 10}
  - {<<: *nt, name: "HP eco cooling air offset", address: 0x01AA, min_value: 0, max_value: 10}
  # custom climatic curves
  - {<<: *nt, name: "HP custom heating curve min outdoor", address: 0x0246, min_value: -30, max_value: 10}
  - {<<: *nt, name: "HP custom heating curve max outdoor", address: 0x0247, min_value: 10, max_value: 30}
  - {<<: *nt, name: "HP custom heating curve min water", address: 0x0248, min_value: 25, max_value: 40}
  - {<<: *nt, name: "HP custom heating curve max water", address: 0x0249, min_value: 30, max_value: 60}
  - {<<: *nt, name: "HP heating curve offset", address: 0x019C, min_value: -5, max_value: 5}
  - {<<: *nt, name: "HP custom cooling curve min outdoor", address: 0x024B, min_value: 0, max_value: 30}
  - {<<: *nt, name: "HP custom cooling curve max outdoor", address: 0x024C, min_value: 24, max_value: 50}
  - {<<: *nt, name: "HP custom cooling curve min water", address: 0x024D, min_value: 5, max_value: 20}
  - {<<: *nt, name: "HP custom cooling curve max water", address: 0x024E, min_value: 5, max_value: 20}
  - {<<: *nt, name: "HP cooling curve offset", address: 0x019D, min_value: -5, max_value: 5}
  # hot water
  - {<<: *nt, name: "HP hot water setpoint", address: 0x0194, min_value: 40, max_value: 63}
  - {<<: *nt, name: "HP eco hot water setpoint", address: 0x0196, min_value: 40, max_value: 63}
  - {<<: *nt, name: "HP anti-legionella setpoint", address: 0x0195, min_value: 60, max_value: 70}
  - {<<: *clock, name: "HP hot water schedule start (HHMM)", address: 0x02C8}
  - {<<: *clock, name: "HP hot water schedule stop (HHMM)", address: 0x02C9}
  - {<<: *clock, name: "HP anti-legionella start (HHMM)", address: 0x02CB}
  # night mode, backup heat, limits
  - {<<: *clock, name: "HP night mode start (HHMM)", address: 0x0206}
  - {<<: *clock, name: "HP night mode end (HHMM)", address: 0x0207}
  - {<<: *nt, name: "HP backup heat outdoor threshold", address: 0x025C, min_value: -20, max_value: 15}
  - {<<: *nt, name: "HP backup heat delta temperature", address: 0x025B, min_value: 1, max_value: 20}
  - {<<: *nt, name: "HP minimum outdoor temperature for compressor heating", address: 0x0202, min_value: -26, max_value: 10}
  - platform: modbus_controller
    modbus_controller_id: windmi
    name: "HP warm-up time before backup heat"
    address: 0x025A
    value_type: U_WORD
    min_value: 0
    max_value: 60
    step: 1
    unit_of_measurement: "min"
    mode: box
    entity_category: config

switch:
  - {<<: *sw, name: "HP hot water priority", address: 0x02BF}
  - {<<: *sw, name: "HP force discrete output 5", address: 0x0140, disabled_by_default: true}
  - {<<: *sw, name: "HP force discrete output 8", address: 0x0151, disabled_by_default: true}
  - {<<: *sw, name: "HP force discrete output 9", address: 0x0152, disabled_by_default: true}
```

### Register coverage

The configuration covers 118 heat pump registers, and every one now has a plain name, a unit or a list of named choices. No entity is called "raw" any more.

| Group | Registers | Shown in Home Assistant as |
|-------|-----------|----------------------------|
| Temperatures | 13 | sensors in °C |
| Compressor, pump, fans, expansion valve | 11 | sensors in Hz, %, m³/h, rpm, steps |
| Capacity and electrical | 10 | sensors in kW, A, V, hours; three demand values have no unit in the manual |
| Running mode, hot water mode, inverter protection reason, parity | 4 | text sensors |
| Status inputs and outdoor outputs | 10 | 18 on/off sensors |
| Reasons the compressor is being limited | 2 | 12 on/off sensors |
| Alarms | 4 | 39 named alarm sensors, plus the four alarm words |
| Versions, checksums, Modbus settings | 8 | diagnostic sensors |
| Writable choices | 16 | selects |
| Writable setpoints, offsets, curves and times | 36 | numbers; times are entered as HHMM |
| Writable on/off | 4 | switches |

**Where the names and scalings come from.**

- Rotenso manual, section 14: addresses, ranges, alarm bits, limit reasons, inverter protection codes and outdoor output bits.
- Alarm code letters (E0 to EB, P1 to P6, and the outdoor H and P codes): matched from the manual's alarm list in section 13.
- A community register list for the same unit (tvofi/tuya_heat_pump): compressor frequency in 0.1 Hz, currents, DC voltage, fan speeds in rpm, valve steps, baud rate, delta-T in 0.1 °C, the Modbus address register (1033H), the occupied heating water setpoint (0191H), and the same option lists for inputs 6 to 8 and outputs 8 and 9. Its authors state they have not run it on a real unit either.

**Still uncertain.**

- Input function numbering. The Modbus list says 3 = anti-legionella request and 4 = hot water request. Section 9.4 of the same manual gives them the other way round. Check on the wired controller before using either.
- Operating mode. The newer manual marks cooling, heating and hot water on their own as available only on the factory's own-brand units. The select therefore offers Off, Cooling + hot water and Heating + hot water.
- Delta-T range. The manual prints 35 to 50, read here as 3.5 to 5.0 °C.
- Current and voltage scaling follows the manual's "actual = display x 2" style notes. Compare with a clamp meter once.
- Capacity demand and output are indexes without a documented unit.
- Day schedules are bitmaps. The selects offer four presets (never, every day, weekdays, weekend); any other combination must be set on the controller.
- Three entries marked read/write without a write address (1004H, 1019H, 1026H) are treated as read-only.
- The newer manual edition (September 2023) is now checked page by page. Its row numbers run to 159 but skip 82, 84 to 106 and 150 to 158 in the middle of continuous pages, so those rows do not exist. Every row that does exist maps to a register in this configuration. It also confirms registers 0191H and 1033H and the option lists for inputs 6 to 8 and outputs 8 and 9. The page text is scrambled in places, so a few ranges could not be re-checked.
- The heat pump entities, including the C++ snippets, compile in a native test build. Nothing has been run against a real unit.

### 3. Find the 1-Wire addresses

1. With both DS18B20 probes connected, click Logs on the device in ESPHome.
2. Near the top of the boot log, the `one_wire` section lists two addresses that start with `0x`.
3. Paste them into `tank_addr` and `return_addr` and install again.
4. Warm one probe in your hand to see which entity rises. Swap the two addresses if they are the wrong way round.

### 4. Control: writable entities

The control entities are part of the configuration in step 2: 16 selects, 36 numbers and 4 switches. They appear under Configuration on the device page. Nothing is written until you change one. No write has been tested on a real unit.

**What can and cannot be written.** The limits above are the ranges printed in the manual's register list.

| Goal | How | Register |
|------|-----|----------|
| Start, stop, choose heating, cooling or hot water | HP operating mode | 002CH, read/write |
| Change supply temperature | HP water setpoint, or the heating curve and its offset | 0033H, 0245H, 019CH, read/write |
| Change hot water temperature | HP hot water setpoint | 0194H, read/write |
| Compressor frequency | Not writable. It is listed read-only (0017H actual, 100FH required). The unit modulates it to hold the water setpoint, so lower the setpoint or curve to make it run slower | read-only |
| Pump speed | Not writable (0055H is read-only). The pump most likely follows the water delta-T setpoint, so a larger delta-T should mean a slower pump; the manual does not describe this, so test it | 0239H, read/write |

**Electric heaters and other backup sources.** "HP backup heat sources" (0259H) chooses which backup sources the unit may use: the heaters on the main water loop, the hot water tank heater, a boiler, or none. The option names come from the wired controller's "Back up function" table, because the Modbus entry is garbled in the PDF. The number of heater stages is not a Modbus setting. The manual describes 3 kW as standard with two more heaters connectable on site, and no register for that count. When the heaters start is set by "HP backup heat outdoor threshold", "HP backup heat delta temperature" and "HP warm-up time before backup heat".

**Before relying on it.**

1. Try each entity once while standing at the wired controller and confirm the value changes there.
2. If a write is ignored or reverts, the wired controller or a climatic curve is overriding it. With a curve active (heating curve not -1), the fixed water setpoint has no effect.
3. The manual's ranges for a few registers are garbled in the PDF. If the unit rejects a value, narrow `min_value` and `max_value`.
4. Keep automations to a few writes per hour. The manual does not say whether settings are stored in memory that wears.
5. Times are entered as HHMM, so 22:30 is 2230.

## Commissioning and calibration

Bring up one function at a time and compare each reading with something you can see on site.

1. **Modbus.** Open the ESPHome log. Heat pump values should appear within a minute. Compare outdoor, entering and leaving water temperatures with the wired controller; they should agree within about 0.5 °C.
2. **Heat pump flow.** With the pump running, "HP water flow" should read a plausible value for a 14 kW unit, roughly 1.5 to 2.5 m³/h. If it reads 100 times too high or too low, change the multiply filter.
3. **Compressor frequency and pump speed.** Frequency is scaled as 0.1 Hz and pump speed as percent, following a community register list. Compare with the controller's service view and add `multiply: 0.1` if needed.
4. **DS18B20 probes.** Both should read room temperature before installation and agree within 1 °C.
5. **Flue probe.** It should read room temperature cold and rise within seconds when the tip is warmed with a lighter. A wood furnace typically shows 150 to 300 °C in steady burn.
6. **Flow sensor.** With the circulation pump off the reading must be 0. With it on, compare with the pump's own display or the flow implied by the pump curve.

### Calibrating the flow sensor

The nominal YF-B10 characteristic is f = 6 x Q - 8, with f in Hz and Q in L/min, and listings quote different constants. Treat the reading as within about 10 % until calibrated.

- The mixed circuit has no reference meter. If its circulation pump shows flow on a display, compare "Circuit flow" with it at two pump speeds and adjust `flow_k` until they agree.
- Otherwise, calibrate by energy balance: with a known electric heater or the heat pump as the only source, flow in L/min = power in kW / (0.0698 x temperature difference in K).

## Home Assistant

All entities appear on one device called Heating monitor, and the heat pump's thermal power is already calculated on the ESP32.

- **Energy from the heat pump.** Create an Integral helper (Settings, Devices and services, Helpers) on "HP thermal power", method left, unit prefix none, time unit hours. The result is kWh of heat delivered.
- **Power in the flow-sensor circuit.** Add a template sensor that multiplies flow by the temperature difference across that circuit. It needs the supply temperature after the mixing valve, so add a third DS18B20 there (about 20 SEK). Declare it in the YAML like the other two, with the name "Floor heating supply temperature".

```yaml
# configuration.yaml
template:
  - sensor:
      - name: "Circuit heat power"
        unit_of_measurement: "kW"
        device_class: power
        state_class: measurement
        state: >
          {% set q = states('sensor.heating_monitor_circuit_flow') | float(0) %}
          {% set t_supply = states('sensor.heating_monitor_floor_heating_supply_temperature') | float(0) %}
          {% set t_return = states('sensor.heating_monitor_floor_heating_return_temperature') | float(0) %}
          {{ (q * (t_supply - t_return) * 0.0698) | round(2) }}
```

- **Useful alerts.** Flue gas above 350 °C (over-firing), flue gas falling below 100 °C while the furnace is lit (time to reload), buffer tank above 85 °C, and "HP alarm word 1" changing from 0.

Entity IDs are derived from the device and sensor names; check the exact IDs under the device page before pasting.

## DIP switches on the control board

The Rotenso manual does not describe the board switches at all. The tables below come from Carrier's manual for the 30AWH R32 monobloc, which is built by the same factory and shares the Windmi's parameter and Modbus lists. Treat them as a strong lead, not as Rotenso documentation, and compare with the wiring diagram glued inside your unit before relying on them.

Switch the unit off at its isolator before opening the control box, and photograph the switches before touching any.

### SW4: Modbus baud rate and parity

| SW4-1 | SW4-2 | Baud rate |
|-------|-------|-----------|
| OFF | OFF | 9600 |
| ON | OFF | 4800 |
| OFF | ON | 19200 |
| ON | ON | 38400 |

| SW4-3 | SW4-4 | Parity |
|-------|-------|--------|
| OFF | OFF | none |
| ON | OFF | even |
| OFF | ON | odd |
| ON | ON | none |

The Carrier manual marks 9600 baud and even parity as its defaults. The Rotenso manual states no parity (N,8,1). If the heat pump does not answer with `parity: NONE`, read SW4-3 and SW4-4 and try `parity: EVEN`.

### SW1 and SW8: Modbus address and stop bits

| Switch | OFF | ON |
|--------|-----|----|
| SW8-1 | 1 stop bit | 2 stop bits |
| SW8-4 | address range 1 to 15 (code 0 gives 32) | address range 16 to 31 |

The address itself comes from SW1, a rotary code switch marked 0 to F, combined with the range chosen by SW8-4. SW1 at B with SW8-4 OFF gives address 11, which matches the Rotenso default. SW8-2 and SW8-3 are not defined in any edition.

### SW5: unit options

| Switch | OFF | ON |
|--------|-----|----|
| SW5-1 | heating and cooling | heating only |
| SW5-2 | wired controller | room thermostat contacts |
| SW5-3 | normal operation | laboratory test mode |
| SW5-4 | with hot water mode | without hot water mode |

Leave SW5-3 OFF. Carrier's technical manual describes it as a lab mode used only for capacity testing; it does not change the unit's rating.

### SW7, and the push buttons SW2, SW3 and SW6

- SW7 selects the brand variant of the firmware. All four OFF means Carrier; Carrier's technical manual adds CIAT (1 ON), Riello (2 ON), Generic OEM (2 and 3 ON) and Immergas (1, 2 and 3 ON); the Rotenso setting is not published. Do not change it.
- SW2, SW3 and SW6 are not DIP switches. The wiring diagrams draw them as three push buttons beside the three-digit display on the main control board: SW3 is up, SW2 is down and SW6 is the square button. They step through the values shown on that display. This was read from the drawings themselves: Carrier's wiring label for the 4 to 6 kW units and the 12 to 16 kW three-phase diagram in the Carrier manual.

### Factory positions, and why capacity is not a DIP setting

The drawings show the same factory positions on the 4 to 6 kW label and on the 12 to 16 kW three-phase diagram.

| Switch | Drawn factory position (Carrier) |
|--------|----------------------------------|
| SW4 | 1 OFF, 2 OFF, 3 ON, 4 OFF: 9600 baud, even parity |
| SW5 | all OFF |
| SW7 | all OFF |
| SW8 | all OFF |
| SW1 | rotary pointer at the lower right of its scale, about B |

- The outdoor board (PCB1) carries no DIP switches on the 12 to 16 kW three-phase diagram, only connectors.
- One diagram covers 12, 14 and 16 kW with a single set of switch positions, and those positions match the 4 to 6 kW label. No drawn switch therefore distinguishes one capacity from another.
- Conclusion: a 14 kW unit cannot be turned into a 16 kW unit with the DIP switches shown in these drawings. Capacity is most likely stored in the outdoor board's firmware or EEPROM, which is why the unit reports it in the "HP rated capacity" register. That last step is an inference.
- These are Carrier drawings of the sister unit. Rotenso's SW4 and SW7 positions may differ, since Rotenso states no parity and a different brand code is likely.

### What this means for the setup

- Modbus settings are set by switches, not only by parameters. After the first connection, the entities "HP Modbus baud rate", "HP Modbus parity" and "HP Modbus address" show what the unit is actually using.
- Number of electric heater stages. The Carrier manual lists a wired-controller setting called "Booster stages", 0 to 7, next to the backup function. It is not in the Modbus list, so set it on the controller.

## Raising capacity from 14 to 16 kW

The 14 and 16 kW units are the same hardware, but nothing you can reach (switches, controller or Modbus) changes the rating. The only clean route is a replacement outdoor control board programmed as 16 kW, and the gain in a Swedish winter is about 1 kW.

| | WIM140X3 | WIM160X3 |
|---|----------|----------|
| Weight, operating | 182.9 kg | 182.9 kg |
| Refrigerant charge, R32 | 2.6 kg | 2.6 kg |
| Compressor | DC twin rotary | DC twin rotary |
| Fans | 2, 6100 m³/h | 2, 6100 m³/h |
| Backup heater | 9 kW, 3 stages | 9 kW, 3 stages |
| Heating, A7/W35 | 14.0 kW | 16.0 kW |
| Heating, A2/W35 | 13.7 kW | 14.5 kW |
| Heating, A-7/W35 | 12.5 kW | 13.5 kW |
| Heating, A-7/W55 | 10.5 kW | 11.5 kW |
| Seasonal rated capacity, 35 °C | 14.03 kW | 14.79 kW |
| Breaker | B25 | B32 |
| Supply cable | 5 × 4 mm² | 5 × 6 mm² |

Sources: Carrier technical manual for the sister unit (section 2.1) and Rotenso data sheets.

### Routes checked

1. DIP switches: no. They set only Modbus, brand and operating options; none differs by capacity.
2. Controller and Modbus: no. The capacity register (1006H) is read-only, and no installer parameter sets capacity. The controller's query item 4 only displays it.
3. Editing the outdoor board's memory: not practical. Capacity most likely lives in the outdoor board's EEPROM. Changing it needs a memory dump from a 16 kW board, which is not published. The drive checks its data (fault Ld, EEPROM data wrong) and the unit reports board checksums, so a blind edit is likely to lock the unit out.
4. Replacement outdoor control board: the only realistic route. Ask Thermosilesia for the spare-part numbers of the outdoor main board for WIM140X3 and WIM160X3. Different numbers mean the 16 kW board carries the 16 kW programming and can be fitted in your unit. The same number means capacity is written at the factory and this route closes too.

### Part numbers and memory data: what is public

Neither is published. No spare-parts list for the Windmi, the Carrier 30AWH-R or the other brands on the same platform (CIAT, Riello, Immergas, generic OEM) is online, and no memory dump or capacity code for these boards turned up in English, Polish or Chinese sources. Carrier's own manuals say only that the outdoor unit capacity and an "EEPROM edition" can be read out, not how they are set.

### Settling it with your own Modbus readings

The configuration already reads the registers that identify the outdoor board's software and data. Compare them with the same registers from a WIM160X3, for example from an owner in a forum or the authors of the community register list.

| Register | Shows | If 14 and 16 kW match | If they differ |
|----------|-------|-----------------------|----------------|
| 1006H | rated capacity | (always differs: 14 vs 16) | |
| 1020H | outdoor program version | same firmware for both sizes | firmware differs by size |
| 1021H | outdoor EEPROM version | same data set, capacity chosen elsewhere | a separate data set per size |
| 1027H, 1028H | outdoor board checksum | identical program | different program |
| 1029H, 1030H | indoor board checksum | identical program | different program |

- Same program and EEPROM version, different capacity: the size is most likely one stored setting, and a board from a 16 kW unit would carry it.
- Different EEPROM version: each size has its own data set. A 16 kW spare board is then the only practical source.

### Asking for the part numbers

Send this to Thermosilesia (info@thermosilesia.pl):

> Subject: Spare part numbers, outdoor main board, WIM140X3 and WIM160X3
>
> Hello, I own a Rotenso Windmi WIM140X3 R14, serial number [your serial]. Could you tell me the spare part numbers of the outdoor unit main control board and the inverter (compressor drive) board for the WIM140X3 R14 and for the WIM160X3 R14? I would also like to know whether a replacement board is delivered pre-programmed for the unit size, or programmed on site. Thank you.

Write down the serial number from the rating plate before sending.

### If you dump the memory yourself

Reading the outdoor board's memory chip is possible with a cheap programmer and a clip, with the unit isolated. Keep it to reading: a read gives you a backup and something to compare, while a write without a 16 kW reference is very likely to trigger the inverter's EEPROM data fault (Ld) and stop the unit. Only a dump from a WIM160X3 board would make a comparison meaningful.

### Before any change

- **Electrics come first.** The 16 kW needs a B32 breaker and a 5 × 6 mm² cable. Never fit a larger breaker on the existing 5 × 4 mm² cable: the cable would no longer be protected. Have an electrician check the circuit.
- **Water flow.** Nominal flow rises from 2.41 to 2.76 m³/h. Check that the pipework and pump reach it without flow alarms.
- **No refrigerant work.** Both units hold 2.6 kg of R32, so the circuit stays untouched.
- **Warranty.** A board swap by anyone other than Rotenso's service ends the warranty, and the rating plate no longer matches.
- **Check afterwards.** "HP rated capacity" should read 16, and the compressor frequency target should rise at full load.

Is it worth it? At −7 °C the gain is 1 kW (8 %). The unit already has a 9 kW backup heater, and the wood furnace covers peaks, so the backup heater or furnace covers the same gap without any modification.

## Troubleshooting and open items

Most first-day problems are a swapped wire pair, and each has a quick test.

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Log shows "Modbus device=11 set offline" or no response | A and B swapped, or TXD and RXD swapped on the module | Swap A and B first. If still silent, swap the GPIO16 and GPIO17 wires |
| Still no response | Wrong terminals, address or baud rate | Confirm the terminals in the unit's wiring diagram. Try `hp_address` from the controller's settings |
| CRC errors now and then | Noise or missing reference | Connect E to module GND, keep the cable away from power cables, and raise `command_throttle` to 500ms |
| Heat pump values all -40 | Sensor not fitted on the unit | Normal for unused inputs; remove that entity |
| Flue reads 0 or does not change | Thermocouple open or reversed | Check the two screw terminals on the MAX6675; swap the leads if the value falls when heated |
| Flue reading jumps | Electrical noise on the lead | Route the lead away from mains cables and the RS485 cable |
| Only one DS18B20 found | Missing pull-up or a loose data wire | Check the 4.7 kΩ resistor between GPIO4 and 3V3 |
| DS18B20 reads 85 °C or -127 °C | Power or data fault on the 1-Wire bus | Re-seat the three wires; shorten very long leads |
| Flow reads 0 with the pump running | No pulse reaching GPIO27 | Check 5 V on the red wire and both divider resistors; check the flow arrow |
| ESP32 does not fit the carrier | Narrow and wide board mix-up | Exchange one of the two for the matching width |

### Open items to confirm

- Location and labels of the Modbus terminals inside the Windmi control box.
- Whether to add a third DS18B20 on the supply after the mixing valve, which is needed for floor heating power.
- Inner diameter of the tank's dip pipe (the probes are 6 mm).
- Distance from the flue pipe to the box, to choose the thermocouple lead length.
- Hornbach delivery fee and current AliExpress prices at checkout.
- Thread type on the flow sensor listing: it must be G1" male.
- Compare the switch drawing on your unit's own wiring label with the Carrier defaults described in the DIP switch section.

## Sources

- Rotenso WIM monobloc manual, Thermosilesia (PDF): models WIM40X1 to WIM160X3, Modbus settings and the register list in section 14.
- Rotenso Windmi Modbus notes by hvdb (GitHub gist): terminals A, B and E, and a working Home Assistant register set.
- Eletechsup ES38485 product page: RS485 on IO1, IO3 and IO17.
- Waveshare ESP32-S3-RS485-CAN documentation: isolated RS485, 7 to 36 V input, case size.
- Waveshare ESP32-S3-RS485-CAN on AliExpress: $29.69.
- Hornbach V-press adapter 28 x 1" and V-press coupling 28 mm: prices and delivery options.
- YF-B10 flow sensor on Amazon.se: price and range.
- ESPHome Modbus Controller documentation.
- YamBMS notes on the Waveshare ESP32-S3-RS485-CAN (GitHub): RS485 on GPIO17, GPIO18 and GPIO21.
- Carrier 30AWH R32 monobloc installation manual (PDF): section 8.5, DIP switch settings, and the wired-controller parameter list.
- tvofi/tuya_heat_pump, Windmi Modbus package (GitHub) and its README: scalings, option lists and the manufacturer (GCHV, brand Giwee).
- Rotenso Windmi installation and user manual, September 2023 edition (ManualsLib): Modbus table, pages 118 to 123.
- Carrier 30AWH R32 monobloc manual, December 2023 revision (PDF) and a French edition for the same unit (PDF): SW1 as the address code switch.
- Carrier R32 monobloc technical manual (PDF): specification by size (section 2.1), DIP switches with board photo (3.5), query parameters (3.8).
- Rotenso data sheets for WIM140X3 and WIM160X3 (PDF), and the WIM140X3 performance table (PDF).

The AliExpress listings for the carrier, the RS485 module and the thermocouple probe were found through search results; their pages were not opened, so check the variant and price before ordering.
