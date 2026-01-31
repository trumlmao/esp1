# 0.96" OLED Display Guide - Using espressif__ssd1306 Component

## Table of Contents
1. [Introduction](#introduction)
2. [Hardware Overview](#hardware-overview)
3. [Wiring Diagram](#wiring-diagram)
4. [Component Setup](#component-setup)
5. [API Reference](#api-reference)
6. [Basic Examples](#basic-examples)
7. [Advanced Examples](#advanced-examples)
8. [Project Ideas](#project-ideas)
9. [Troubleshooting](#troubleshooting)

---

## Introduction

### What is espressif__ssd1306?

The `espressif__ssd1306` is an official Espressif component for driving SSD1306-based OLED displays. It provides a simple API for drawing text, shapes, and bitmaps on 128x64 pixel displays.

**Note:** This component is marked as DEPRECATED. For new projects, consider using the newer `esp_lcd_panel_ssd1306` driver from ESP-IDF. However, this component is still functional and can be used.

### Display Features

| Feature | Value |
|---------|-------|
| Resolution | 128 x 64 pixels |
| Controller | SSD1306 |
| Interface | I2C |
| I2C Address | 0x3C (default) |
| Voltage | 3.3V - 5V |
| Colors | Monochrome (on/off) |

---

## Hardware Overview

### Pinout (I2C Version)

```
OLED Display          ESP32
─────────────        ─────
GND      ──────────▶ GND
VCC      ──────────▶ 3.3V
SCL      ──────────▶ GPIO 22 (I2C SCL)
SDA      ──────────▶ GPIO 21 (I2C SDA)
```

### Connection Table

| OLED Pin | ESP32 Pin | Function |
|----------|-----------|----------|
| VCC | 3.3V | Power (3.3V recommended) |
| GND | GND | Ground |
| SDA | GPIO 21 | I2C Data |
| SCL | GPIO 22 | I2C Clock |

---

## Wiring Diagram

```
    ESP32                    OLED 0.96"
    ┌─────┐                ┌──────────┐
    │     │                │          │
    │ 3.3V│───────────────▶│ VCC      │
    │     │                │          │
    │ GND │───────────────▶│ GND      │
    │     │                │          │
    │ GPIO│                │          │
    │  21 │───────────────▶│ SDA      │
    │     │                │          │
    │ GPIO│                │          │
    │  22 │───────────────▶│ SCL      │
    │     │                │          │
    └─────┘                └──────────┘
```

---

## Component Setup

### Component Location

The component is already installed in your project at:
```
managed_components/espressif__ssd1306/
├── include/
│   ├── ssd1306.h
│   └── ssd1306_fonts.h
├── ssd1306.c
├── ssd1306_fonts.c
└── CMakeLists.txt
```

### Include the Component

In your [`main/main.c`](main/main.c), include the header:

```c
#include "ssd1306.h"
#include "ssd1306_fonts.h"
#include "driver/i2c.h"
```

### Update CMakeLists.txt

Update [`main/CMakeLists.txt`](main/CMakeLists.txt) to include the component:

```cmake
idf_component_register(SRCS "main.c"
                    INCLUDE_DIRS "."
                    REQUIRES driver)
```

The component manager will automatically include `espressif__ssd1306`.

---

## API Reference

### Initialization Functions

| Function | Description |
|----------|-------------|
| [`ssd1306_create()`](managed_components/espressif__ssd1306/include/ssd1306.h:53) | Create and initialize device |
| [`ssd1306_init()`](managed_components/espressif__ssd1306/include/ssd1306.h:42) | Initialize device |
| [`ssd1306_delete()`](managed_components/espressif__ssd1306/include/ssd1306.h:61) | Delete device handle |

### Drawing Functions

| Function | Description |
|----------|-------------|
| [`ssd1306_fill_point()`](managed_components/espressif__ssd1306/include/ssd1306.h:71) | Draw a single pixel |
| [`ssd1306_fill_rectangle()`](managed_components/espressif__ssd1306/include/ssd1306.h:83) | Draw a filled rectangle |
| [`ssd1306_draw_line()`](managed_components/espressif__ssd1306/include/ssd1306.h:154) | Draw a line |
| [`ssd1306_draw_bitmap()`](managed_components/espressif__ssd1306/include/ssd1306.h:142) | Draw a bitmap |

### Text Functions

| Function | Description |
|----------|-------------|
| [`ssd1306_draw_char()`](managed_components/espressif__ssd1306/include/ssd1306.h:96) | Draw a single character |
| [`ssd1306_draw_string()`](managed_components/espressif__ssd1306/include/ssd1306.h:185) | Draw a string |
| [`ssd1306_draw_num()`](managed_components/espressif__ssd1306/include/ssd1306.h:109) | Draw a number |
| [`ssd1306_draw_1616char()`](managed_components/espressif__ssd1306/include/ssd1306.h:120) | Draw 16x16 character |
| [`ssd1306_draw_3216char()`](managed_components/espressif__ssd1306/include/ssd1306.h:130) | Draw 32x16 character |

### Display Control

| Function | Description |
|----------|-------------|
| [`ssd1306_refresh_gram()`](managed_components/espressif__ssd1306/include/ssd1306.h:165) | Refresh display (send buffer) |
| [`ssd1306_clear_screen()`](managed_components/espressif__ssd1306/include/ssd1306.h:173) | Clear the screen |

---

## Basic Examples

### Example 1: Hello World

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "ssd1306.h"

#define TAG "OLED"
#define I2C_MASTER_SCL_IO 22
#define I2C_MASTER_SDA_IO 21
#define I2C_MASTER_NUM I2C_NUM_0
#define I2C_MASTER_FREQ_HZ 400000

static ssd1306_handle_t display = NULL;

// Initialize I2C
static esp_err_t i2c_master_init(void)
{
    i2c_config_t conf = {
        .mode = I2C_MODE_MASTER,
        .sda_io_num = I2C_MASTER_SDA_IO,
        .scl_io_num = I2C_MASTER_SCL_IO,
        .sda_pullup_en = GPIO_PULLUP_ENABLE,
        .scl_pullup_en = GPIO_PULLUP_ENABLE,
        .master.clk_speed = I2C_MASTER_FREQ_HZ,
    };
    
    i2c_param_config(I2C_MASTER_NUM, &conf);
    return i2c_driver_install(I2C_MASTER_NUM, conf.mode, 0, 0, 0);
}

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Hello World");
    
    // Initialize I2C
    ESP_ERROR_CHECK(i2c_master_init());
    ESP_LOGI(TAG, "I2C initialized");
    
    // Create display handle
    display = ssd1306_create(I2C_MASTER_NUM, SSD1306_I2C_ADDRESS);
    if (display == NULL) {
        ESP_LOGE(TAG, "Failed to create display");
        return;
    }
    ESP_LOGI(TAG, "Display created");
    
    // Clear screen
    ssd1306_clear_screen(display, 0x00);
    
    // Draw text
    ssd1306_draw_string(display, 10, 10, (uint8_t *)"HELLO", 16, 1);
    ssd1306_draw_string(display, 10, 30, (uint8_t *)"WORLD!", 16, 1);
    
    // Refresh display
    ssd1306_refresh_gram(display);
    
    ESP_LOGI(TAG, "Text displayed");
    
    while (1) {
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

### Example 2: Animated Counter

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "ssd1306.h"

#define TAG "OLED_COUNTER"

// Include i2c_master_init() from Example 1

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Counter");
    
    // Initialize I2C and display
    i2c_master_init();
    ssd1306_handle_t display = ssd1306_create(I2C_NUM_0, SSD1306_I2C_ADDRESS);
    
    int counter = 0;
    char counter_str[20];
    
    while (1) {
        // Clear screen
        ssd1306_clear_screen(display, 0x00);
        
        // Draw title
        ssd1306_draw_string(display, 10, 10, (uint8_t *)"COUNTER:", 16, 1);
        
        // Draw counter value
        sprintf(counter_str, "%d", counter);
        ssd1306_draw_string(display, 10, 30, (uint8_t *)counter_str, 16, 1);
        
        // Refresh display
        ssd1306_refresh_gram(display);
        
        counter++;
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

### Example 3: Draw Shapes

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "ssd1306.h"

#define TAG "OLED_SHAPES"

// Include i2c_master_init() from Example 1

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Shapes");
    
    // Initialize I2C and display
    i2c_master_init();
    ssd1306_handle_t display = ssd1306_create(I2C_NUM_0, SSD1306_I2C_ADDRESS);
    
    // Clear screen
    ssd1306_clear_screen(display, 0x00);
    
    // Draw rectangle
    ssd1306_fill_rectangle(display, 10, 10, 50, 30, 1);
    
    // Draw line
    ssd1306_draw_line(display, 60, 10, 110, 30);
    
    // Draw another rectangle
    ssd1306_fill_rectangle(display, 10, 40, 50, 60, 1);
    
    // Draw another line
    ssd1306_draw_line(display, 60, 40, 110, 60);
    
    // Refresh display
    ssd1306_refresh_gram(display);
    
    ESP_LOGI(TAG, "Shapes displayed");
    
    while (1) {
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

### Example 4: Display Bitmap

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "ssd1306.h"

#define TAG "OLED_BITMAP"

// Include i2c_master_init() from Example 1

// Simple 8x8 smiley face bitmap
static const uint8_t smiley_bitmap[] = {
    0x3C, 0x42, 0xA5, 0x81, 0xA5, 0x99, 0x42, 0x3C
};

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Bitmap");
    
    // Initialize I2C and display
    i2c_master_init();
    ssd1306_handle_t display = ssd1306_create(I2C_NUM_0, SSD1306_I2C_ADDRESS);
    
    // Clear screen
    ssd1306_clear_screen(display, 0x00);
    
    // Draw bitmap at position (60, 28)
    ssd1306_draw_bitmap(display, 60, 28, smiley_bitmap, 8, 8);
    
    // Draw text
    ssd1306_draw_string(display, 40, 10, (uint8_t *)"SMILE!", 16, 1);
    
    // Refresh display
    ssd1306_refresh_gram(display);
    
    ESP_LOGI(TAG, "Bitmap displayed");
    
    while (1) {
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

---

## Advanced Examples

### Example 5: Sensor Data Display

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "driver/adc.h"
#include "ssd1306.h"

#define TAG "OLED_SENSOR"

// Include i2c_master_init() from Example 1

// Read temperature from ADC (simulated)
static float read_temperature(void)
{
    int adc_raw = adc1_get_raw(ADC1_CHANNEL_0);
    float voltage = adc_raw * (3.3 / 4095.0);
    float temperature = (voltage - 0.5) * 100.0;
    return temperature;
}

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Sensor Display");
    
    // Initialize I2C and display
    i2c_master_init();
    ssd1306_handle_t display = ssd1306_create(I2C_NUM_0, SSD1306_I2C_ADDRESS);
    
    // Initialize ADC
    adc1_config_width(ADC_WIDTH_BIT_12);
    adc1_config_channel_atten(ADC1_CHANNEL_0, ADC_ATTEN_DB_11);
    
    int counter = 0;
    char temp_str[20];
    char count_str[20];
    
    while (1) {
        // Read temperature
        float temp = read_temperature();
        
        // Clear screen
        ssd1306_clear_screen(display, 0x00);
        
        // Draw title
        ssd1306_draw_string(display, 0, 0, (uint8_t *)"SENSOR DATA", 16, 1);
        
        // Draw temperature
        ssd1306_draw_string(display, 0, 20, (uint8_t *)"TEMP:", 16, 1);
        sprintf(temp_str, "%.1fC", temp);
        ssd1306_draw_string(display, 50, 20, (uint8_t *)temp_str, 16, 1);
        
        // Draw counter
        ssd1306_draw_string(display, 0, 40, (uint8_t *)"COUNT:", 16, 1);
        sprintf(count_str, "%d", counter);
        ssd1306_draw_string(display, 50, 40, (uint8_t *)count_str, 16, 1);
        
        // Refresh display
        ssd1306_refresh_gram(display);
        
        counter++;
        vTaskDelay(2000 / portTICK_PERIOD_MS);
    }
}
```

### Example 6: Different Font Sizes

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "ssd1306.h"

#define TAG "OLED_FONTS"

// Include i2c_master_init() from Example 1

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Font Sizes");
    
    // Initialize I2C and display
    i2c_master_init();
    ssd1306_handle_t display = ssd1306_create(I2C_NUM_0, SSD1306_I2C_ADDRESS);
    
    // Clear screen
    ssd1306_clear_screen(display, 0x00);
    
    // Draw text with different sizes
    // Size 12 (6x12 pixels)
    ssd1306_draw_string(display, 0, 0, (uint8_t *)"SIZE 12", 12, 1);
    
    // Size 16 (8x16 pixels)
    ssd1306_draw_string(display, 0, 20, (uint8_t *)"SIZE 16", 16, 1);
    
    // Draw large number (16x16)
    ssd1306_draw_1616char(display, 0, 40, '5');
    
    // Refresh display
    ssd1306_refresh_gram(display);
    
    ESP_LOGI(TAG, "Fonts displayed");
    
    while (1) {
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

### Example 7: Animated Display

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "ssd1306.h"

#define TAG "OLED_ANIM"

// Include i2c_master_init() from Example 1

// Animation frames
static const uint8_t frames[][8] = {
    {0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00},  // Frame 0
    {0x00, 0x00, 0x18, 0x3C, 0x3C, 0x18, 0x00, 0x00},  // Frame 1
    {0x00, 0x3C, 0x7E, 0xFF, 0xFF, 0x7E, 0x3C, 0x00},  // Frame 2
    {0x3C, 0x7E, 0xFF, 0xFF, 0xFF, 0xFF, 0x7E, 0x3C},  // Frame 3
};

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Animation");
    
    // Initialize I2C and display
    i2c_master_init();
    ssd1306_handle_t display = ssd1306_create(I2C_NUM_0, SSD1306_I2C_ADDRESS);
    
    int frame = 0;
    char frame_str[20];
    
    while (1) {
        // Clear screen
        ssd1306_clear_screen(display, 0x00);
        
        // Draw animated bitmap
        ssd1306_draw_bitmap(display, 60, 28, frames[frame], 8, 8);
        
        // Draw frame number
        sprintf(frame_str, "FRAME %d", frame);
        ssd1306_draw_string(display, 40, 0, (uint8_t *)frame_str, 16, 1);
        
        // Refresh display
        ssd1306_refresh_gram(display);
        
        frame = (frame + 1) % 4;
        vTaskDelay(500 / portTICK_PERIOD_MS);
    }
}
```

---

## Project Ideas

### 1. Digital Clock
- Display current time using RTC
- Show date
- Add alarm functionality

### 2. Weather Station
- Display temperature and humidity from sensors
- Show weather icons (bitmaps)
- Update from online API via WiFi

### 3. System Monitor
- Show CPU usage
- Display memory status
- Network information

### 4. Menu System
- Navigate with buttons
- Display options
- Select settings

### 5. Data Logger
- Display sensor readings
- Show graphs
- Log to SD card

### 6. Game Display
- Simple games (Snake, Pong)
- Score display
- Game over screen

---

## Troubleshooting

### Display Not Working

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| Blank screen | No power | Check VCC and GND connections |
| Blank screen | Wrong I2C address | Try 0x3C or 0x3D |
| Garbled display | Wrong initialization | Check display creation |
| No display | I2C not working | Verify I2C wiring and pull-ups |

### Common Issues

**Issue: Display stays blank**
```c
// Check if display was created successfully
if (display == NULL) {
    ESP_LOGE(TAG, "Failed to create display");
    return;
}
```

**Issue: Wrong I2C address**
```c
// Scan for I2C devices
for (uint8_t addr = 0x08; addr < 0x78; addr++) {
    if (i2c_master_probe(I2C_MASTER_NUM, addr, 1) == ESP_OK) {
        ESP_LOGI(TAG, "Found device at 0x%02X", addr);
    }
}
```

**Issue: Text not visible**
```c
// Make sure to refresh the display after drawing
ssd1306_draw_string(display, 10, 10, (uint8_t *)"HELLO", 16, 1);
ssd1306_refresh_gram(display);  // This is required!
```

**Issue: Build errors**
```bash
# Clean and rebuild
idf.py fullclean
idf.py build
```

---

## Quick Reference

### Font Sizes

| Size | Dimensions | Description |
|-------|------------|-------------|
| 12 | 6x12 pixels | Small text |
| 16 | 8x16 pixels | Medium text |
| 1616char | 16x16 pixels | Large digits |
| 3216char | 32x16 pixels | Extra large digits |

### Display Modes

| Mode | Value | Description |
|-------|--------|-------------|
| Normal | 1 | Normal display |
| Inverted | 0 | Inverted colors |

### Common Constants

```c
#define SSD1306_I2C_ADDRESS    0x3C
#define SSD1306_WIDTH          128
#define SSD1306_HEIGHT         64
```

### Build Commands

```bash
# Build project
idf.py build

# Flash to ESP32
idf.py -p /dev/ttyUSB0 flash

# Monitor output
idf.py -p /dev/ttyUSB0 monitor

# Flash and monitor
idf.py -p /dev/ttyUSB0 flash monitor

# Clean build
idf.py fullclean
```

---

## Important Notes

### Deprecation Warning

This component is marked as DEPRECATED. The header file includes this warning:

```c
__attribute__((deprecated("This driver is DEPRECATED. Please use updated SSD1306 driver from ESP-IDF.")));
```

For new projects, consider using:
- `esp_lcd_panel_ssd1306` from ESP-IDF
- See [`plans/oled-official-driver-guide.md`](plans/oled-official-driver-guide.md) for the newer driver

### When to Use This Component

- **Use this component** if you want a simple, easy-to-use API
- **Use this component** for quick prototyping
- **Use this component** if you're maintaining existing code

### When to Use Newer Driver

- **Use newer driver** for new projects
- **Use newer driver** if you need advanced features
- **Use newer driver** for better performance

---

## Next Steps

1. **Start with Example 1** - Get basic text working
2. **Try Example 2** - Add animation
3. **Use Example 5** - Display sensor data
4. **Create UI** - Build a menu system
5. **Add graphics** - Draw shapes and icons
6. **Integrate with WiFi** - Display network info

---

**Happy Coding!** 🚀
