# lowcode-matter-pressure-sensor

Matter-enabled differential pressure sensor built on the Espressif LowCode Matter framework — exposes the Würth WSEN PDUS sensor over a Matter/WiFi network without a custom embedded OS.

## Key Technologies

- **MCU:** ESP32-C6
- **Protocol:** Matter (over WiFi)
- **Sensor:** Würth Elektronik WSEN-PDUS differential pressure sensor (I2C)
- **Framework:** Espressif LowCode Matter ([esp-lowcode-matter](https://github.com/OOHehir/esp-lowcode-matter))
- **Driver:** Custom `pressure_sensor_wsen_pdus` component

## How It Works

The WSEN PDUS sensor is read over I2C and its differential pressure value is exposed as a Matter `PressureMeasurement` cluster attribute. The device commissions onto a Matter fabric over WiFi and reports to any compatible Matter controller (Apple Home, Google Home, Home Assistant, etc.).

## Getting Started

Build instructions will be added once the initial code is pushed. The sensor driver and Matter product definition live in the [esp-lowcode-matter](https://github.com/OOHehir/esp-lowcode-matter) fork under `components/pressure_sensor_wsen_pdus/` and `products/pressure_sensor/`.

---

Built by Owen O'Hehir — embedded Linux, IoT, Matter & Rust consulting at [electronicsconsult.com](https://electronicsconsult.com). Available for contract and consulting work.
