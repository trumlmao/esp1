# OLED Display Guides

This folder contains comprehensive guides for working with 0.96" OLED displays with ESP32.

## Available Guides

### [espressif-ssd1306-guide.md](espressif-ssd1306-guide.md)
Guide for using the `espressif__ssd1306` component (already installed in your project).

**Features:**
- Simple, easy-to-use API
- Built-in fonts (6x12, 8x16, 16x16, 32x16)
- Text, shapes, and bitmap drawing
- Complete working examples

**Note:** This component is marked as DEPRECATED but still functional.

### [official-esp-lcd-guide.md](official-esp-lcd-guide.md)
Guide for using the newer ESP-IDF LCD driver framework (`esp_lcd_panel_ssd1306`).

**Features:**
- Official ESP-IDF component
- More advanced features
- Better performance
- Future-proof

## Quick Start

### Hardware Connection

```
OLED VCC → ESP32 3.3V
OLED GND → ESP32 GND
OLED SDA → ESP32 GPIO 21
OLED SCL → ESP32 GPIO 22
```

### Which Guide to Use?

| Situation | Recommended Guide |
|-----------|------------------|
| Quick prototyping | espressif-ssd1306-guide.md |
| Existing code using espressif__ssd1306 | espressif-ssd1306-guide.md |
| New projects | official-esp-lcd-guide.md |
| Need advanced features | official-esp-lcd-guide.md |

## Common Examples

All guides include:
- Hello World (text display)
- Animated counter
- Drawing shapes
- Bitmap display
- Sensor data display
- Different font sizes
- Animation

## Build Commands

```bash
# Build project
idf.py build

# Flash to ESP32
idf.py -p /dev/ttyUSB0 flash

# Monitor output
idf.py -p /dev/ttyUSB0 monitor

# Flash and monitor
idf.py -p /dev/ttyUSB0 flash monitor
```

## Troubleshooting

See individual guides for detailed troubleshooting information.

Common issues:
- Display blank: Check power and I2C connections
- Wrong address: Try 0x3C or 0x3D
- No display: Ensure `ssd1306_refresh_gram()` is called

---

**Happy Coding!** 🚀
