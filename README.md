# KiCad Symbol Library: DS3231 Breakout Board

**A KiCad symbol library for the DS3231 Real-Time Clock (RTC) breakout board.**

## Overview

This library provides a **KiCad symbol** for the **DS3231 breakout board**, a popular I²C real-time clock module with a built-in temperature-compensated crystal oscillator (TCXO). The symbol includes all standard pins exposed on typical breakout boards.

## Installation

1. **Download the Library**:

   - Clone this repository or download the `.lib` file directly.

2. **Add to KiCad**:

   - Open KiCad and go to **Preferences > Manage Symbol Libraries**.
   - Click **Add existing library to table** and browse to the downloaded `.kicad_sym` file.
   - Assign a nickname (e.g., `DS3231_Breakout`).

3. **Use in Schematics**:
   - Open your schematic editor.
   - Press `A` to add a component, search for `DS3231_Breakout`, and place the symbol.

## Usage Notes

- **I²C Address**: Default is `0x68`.
- **Power**: Operates at 3.3V or 5V.
- **Backup Battery**: Insert a CR2032 battery into the battery holder to maintain timekeeping during power loss.
- **Square Wave Output**: Configurable via registers for alarms or interrupts.

## License

This library is released under the **[MIT License](LICENSE)**. Use, modify, and distribute freely.

## Contributing

Found an issue or want to improve the library?

- Open an issue or submit a pull request.

## Resources

- [DS3231 Datasheet](https://datasheets.maximintegrated.com/en/ds/DS3231.pdf)
- [Store link for the module (AZ DElivery)](https://www.az-delivery.de/en/products/ds3231-real-time-clock)
- [Datasheet](https://cdn.shopify.com/s/files/1/1509/1638/files/DS3231_RTC_Real_Time_Clock_-_Datenblatt.pdf?v=1753781991)
- [Pinout](https://cdn.shopify.com/s/files/1/1509/1638/files/DS3231_RTC_Pinout.pdf?v=1608137597)
