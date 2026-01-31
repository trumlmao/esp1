# 0.96" OLED Display Guide - Using Official Espressif Drivers

## Table of Contents
1. [Introduction](#introduction)
2. [Hardware Overview](#hardware-overview)
3. [Wiring Diagram](#wiring-diagram)
4. [Official ESP-IDF Components](#official-esp-idf-components)
5. [Configuration](#configuration)
6. [Basic Examples](#basic-examples)
7. [Advanced Features](#advanced-features)
8. [Project Ideas](#project-ideas)
9. [Troubleshooting](#troubleshooting)

---

## Introduction

### What is a 0.96" OLED Display?

The 0.96" OLED (Organic Light Emitting Diode) display is a small, low-power screen commonly used with microcontrollers like ESP32.

**Key Features:**
- **Resolution**: 128x64 pixels
- **Controller**: SSD1306 (most common)
- **Interface**: I2C (typically) or SPI
- **Colors**: White, Blue, Yellow, or Multi-color
- **Power**: 3.3V - 5V compatible
- **Size**: 0.96 inch diagonal

### Official Espressif Components

This guide uses only **official ESP-IDF components**:
- **esp_lcd**: Official LCD driver framework
- **esp_lcd_panel_io**: Panel I/O interface
- **esp_lcd_panel_ssd1306**: Official SSD1306 panel driver
- **driver/i2c**: Official I2C driver

---

## Hardware Overview

### Display Specifications

| Parameter | Value |
|-----------|-------|
| Resolution | 128 x 64 pixels |
| Controller | SSD1306 |
| Interface | I2C (default) |
| I2C Address | 0x3C (common) or 0x3D |
| Voltage | 3.3V - 5V |
| Current | ~20mA (typical) |
| Temperature | -40°C to +85°C |

### Pinout (I2C Version)

```
OLED Display          ESP32
─────────────        ─────
GND      ──────────▶ GND
VCC      ──────────▶ 3.3V
SCL      ──────────▶ GPIO 22 (I2C SCL)
SDA      ──────────▶ GPIO 21 (I2C SDA)
```

---

## Wiring Diagram

### I2C Connection (Recommended)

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

### Connection Table

| OLED Pin | ESP32 Pin | Function |
|----------|-----------|----------|
| VCC | 3.3V | Power (3.3V recommended) |
| GND | GND | Ground |
| SDA | GPIO 21 | I2C Data |
| SCL | GPIO 22 | I2C Clock |

---

## Official ESP-IDF Components

### Component Overview

ESP-IDF provides official components for display management:

| Component | Purpose |
|-----------|---------|
| `esp_lcd` | LCD driver framework |
| `esp_lcd_panel_io` | Panel I/O interface (I2C/SPI) |
| `esp_lcd_panel_ssd1306` | SSD1306 panel driver |
| `driver/i2c` | I2C peripheral driver |

### Component Dependencies

The official SSD1306 driver is part of ESP-IDF and requires:
- `esp_lcd` component
- `esp_lcd_panel_io` component
- `driver/i2c` component

---

## Configuration

### Step 1: Update sdkconfig

Add the following to your [`sdkconfig`](sdkconfig) or use `idf.py menuconfig`:

```
# Enable I2C driver
CONFIG_I2C_ENABLE=y

# Enable ESP LCD components
CONFIG_ESP_LCD_ENABLE=y
CONFIG_ESP_LCD_PANEL_IO_ENABLE=y
CONFIG_ESP_LCD_PANEL_SSD1306_ENABLE=y
```

Or use menuconfig:
```bash
idf.py menuconfig
```

Navigate to:
```
Component config → ESP LCD → Enable ESP LCD
Component config → ESP LCD → Enable SSD1306 panel driver
Component config → Driver Config → I2C Driver → Enable I2C
```

### Step 2: Update CMakeLists.txt

Update [`main/CMakeLists.txt`](main/CMakeLists.txt) to include required components:

```cmake
idf_component_register(SRCS "main.c"
                    INCLUDE_DIRS "."
                    REQUIRES driver esp_lcd esp_lcd_panel_io esp_lcd_panel_ssd1306)
```

### Step 3: Project Structure

```
esp1/
├── CMakeLists.txt
├── sdkconfig
├── main/
│   ├── CMakeLists.txt
│   └── main.c
```

---

## Basic Examples

### Example 1: Hello World - Simple Text Display

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "esp_lcd_panel_io.h"
#include "esp_lcd_panel_vendor.h"
#include "esp_lcd_panel_ops.h"
#include "esp_lcd_panel_ssd1306.h"

#define TAG "OLED"

// I2C configuration
#define I2C_MASTER_SCL_IO 22
#define I2C_MASTER_SDA_IO 21
#define I2C_MASTER_NUM I2C_NUM_0
#define I2C_MASTER_FREQ_HZ 400000
#define SSD1306_I2C_ADDRESS 0x3C

// Display configuration
#define LCD_PIXEL_CLOCK_HZ (400 * 1000)
#define LCD_BK_LIGHT_ON_LEVEL 1
#define LCD_BK_LIGHT_OFF_LEVEL !LCD_BK_LIGHT_ON_LEVEL

static esp_lcd_panel_handle_t panel_handle = NULL;

// I2C master initialization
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

// Initialize SSD1306 display using official driver
static esp_err_t ssd1306_init(void)
{
    ESP_LOGI(TAG, "Initialize SSD1306 panel");
    
    // Create I2C panel IO
    esp_lcd_panel_io_handle_t io_handle = NULL;
    esp_lcd_panel_io_i2c_config_t io_config = {
        .dev_addr = SSD1306_I2C_ADDRESS,
        .scl_speed_hz = I2C_MASTER_FREQ_HZ,
        .control_phase_bytes = 1,  // SSD1306 requires 1 control byte
        .lcd_cmd_bits = 8,
        .lcd_param_bits = 8,
        .dc_bit_offset = 0,
    };
    
    ESP_ERROR_CHECK(esp_lcd_new_panel_io_i2c((esp_lcd_i2c_bus_handle_t)I2C_MASTER_NUM, &io_config, &io_handle));
    
    // Create SSD1306 panel
    esp_lcd_panel_dev_config_t panel_config = {
        .reset_gpio_num = -1,  // No reset pin
        .color_space = ESP_LCD_COLOR_SPACE_MONOCHROME,
    };
    
    ESP_ERROR_CHECK(esp_lcd_new_panel_ssd1306(io_handle, &panel_config, &panel_handle));
    
    // Reset panel
    ESP_ERROR_CHECK(esp_lcd_panel_reset(panel_handle));
    
    // Initialize panel
    ESP_ERROR_CHECK(esp_lcd_panel_init(panel_handle));
    
    // Turn on display
    ESP_ERROR_CHECK(esp_lcd_panel_disp_on_off(panel_handle, true));
    
    return ESP_OK;
}

// Draw text on display
static void draw_text(int x, int y, const char *text)
{
    // Note: Official driver doesn't include font rendering
    // You need to implement font rendering or use a font library
    // This is a placeholder for the concept
    
    ESP_LOGI(TAG, "Drawing text at (%d, %d): %s", x, y, text);
    
    // For actual text rendering, you would:
    // 1. Create a framebuffer
    // 2. Render font characters to the framebuffer
    // 3. Use esp_lcd_panel_draw_bitmap() to display
}

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Display Example - Official Driver");
    
    // Initialize I2C
    ESP_ERROR_CHECK(i2c_master_init());
    ESP_LOGI(TAG, "I2C initialized");
    
    // Initialize display
    vTaskDelay(100 / portTICK_PERIOD_MS);
    ESP_ERROR_CHECK(ssd1306_init());
    ESP_LOGI(TAG, "SSD1306 initialized");
    
    // Clear display
    ESP_ERROR_CHECK(esp_lcd_panel_clear(panel_handle, NULL));
    
    ESP_LOGI(TAG, "Display ready");
    
    while (1) {
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

### Example 2: Display Bitmap

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "esp_lcd_panel_io.h"
#include "esp_lcd_panel_vendor.h"
#include "esp_lcd_panel_ops.h"
#include "esp_lcd_panel_ssd1306.h"

#define TAG "OLED_BITMAP"

// Include initialization functions from Example 1
// (i2c_master_init, ssd1306_init)

// Simple 8x8 bitmap (smiley face)
static const uint8_t smiley_bitmap[] = {
    0x3C, 0x42, 0xA5, 0x81, 0xA5, 0x99, 0x42, 0x3C
};

// Draw bitmap on display
static void draw_bitmap(int x, int y, const uint8_t *bitmap, int width, int height)
{
    ESP_ERROR_CHECK(esp_lcd_panel_draw_bitmap(panel_handle, x, y, width, height, bitmap));
}

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Bitmap Example");
    
    // Initialize I2C and display
    i2c_master_init();
    vTaskDelay(100 / portTICK_PERIOD_MS);
    ssd1306_init();
    
    // Clear display
    esp_lcd_panel_clear(panel_handle, NULL);
    vTaskDelay(100 / portTICK_PERIOD_MS);
    
    // Draw bitmap at position (60, 28)
    draw_bitmap(60, 28, smiley_bitmap, 8, 8);
    
    ESP_LOGI(TAG, "Bitmap displayed");
    
    while (1) {
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

### Example 3: Full Display with Framebuffer

```c
#include <stdio.h>
#include <string.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "esp_lcd_panel_io.h"
#include "esp_lcd_panel_vendor.h"
#include "esp_lcd_panel_ops.h"
#include "esp_lcd_panel_ssd1306.h"

#define TAG "OLED_FRAMEBUFFER"

// Display dimensions
#define LCD_WIDTH 128
#define LCD_HEIGHT 64
#define LCD_BUFFER_SIZE (LCD_WIDTH * LCD_HEIGHT / 8)

// Include initialization functions from Example 1
// (i2c_master_init, ssd1306_init)

// Simple 5x7 font (subset - A-Z, 0-9)
static const uint8_t font_5x7[][5] = {
    {0x3E, 0x51, 0x49, 0x45, 0x3E}, // 0
    {0x00, 0x42, 0x7F, 0x40, 0x00}, // 1
    {0x42, 0x61, 0x51, 0x49, 0x46}, // 2
    {0x21, 0x41, 0x45, 0x4B, 0x31}, // 3
    {0x18, 0x14, 0x12, 0x7F, 0x10}, // 4
    {0x27, 0x45, 0x45, 0x45, 0x39}, // 5
    {0x3C, 0x4A, 0x49, 0x49, 0x30}, // 6
    {0x01, 0x71, 0x09, 0x05, 0x03}, // 7
    {0x36, 0x49, 0x49, 0x49, 0x36}, // 8
    {0x06, 0x49, 0x49, 0x29, 0x1E}, // 9
    {0x7E, 0x11, 0x11, 0x11, 0x7E}, // A
    {0x7F, 0x49, 0x49, 0x49, 0x36}, // B
    {0x3E, 0x41, 0x41, 0x41, 0x22}, // C
    {0x7F, 0x41, 0x41, 0x22, 0x1C}, // D
    {0x7F, 0x49, 0x49, 0x49, 0x41}, // E
    {0x7F, 0x09, 0x09, 0x09, 0x01}, // F
    {0x3E, 0x41, 0x49, 0x49, 0x7A}, // G
    {0x7F, 0x08, 0x08, 0x08, 0x7F}, // H
    {0x00, 0x41, 0x7F, 0x41, 0x00}, // I
    {0x20, 0x40, 0x41, 0x3F, 0x01}, // J
    {0x7F, 0x08, 0x14, 0x22, 0x41}, // K
    {0x7F, 0x40, 0x40, 0x40, 0x40}, // L
    {0x7F, 0x02, 0x0C, 0x02, 0x7F}, // M
    {0x7F, 0x04, 0x08, 0x10, 0x7F}, // N
    {0x3E, 0x41, 0x41, 0x41, 0x3E}, // O
    {0x7F, 0x09, 0x09, 0x09, 0x06}, // P
    {0x3E, 0x41, 0x51, 0x21, 0x5E}, // Q
    {0x7F, 0x09, 0x19, 0x29, 0x46}, // R
    {0x46, 0x49, 0x49, 0x49, 0x31}, // S
    {0x01, 0x01, 0x7F, 0x01, 0x01}, // T
    {0x3F, 0x40, 0x40, 0x40, 0x3F}, // U
    {0x1F, 0x20, 0x40, 0x20, 0x1F}, // V
    {0x3F, 0x40, 0x38, 0x40, 0x3F}, // W
    {0x63, 0x14, 0x08, 0x14, 0x63}, // X
    {0x07, 0x08, 0x70, 0x08, 0x07}, // Y
    {0x61, 0x51, 0x49, 0x45, 0x43}, // Z
};

// Framebuffer
static uint8_t framebuffer[LCD_BUFFER_SIZE];

// Clear framebuffer
static void clear_framebuffer(void)
{
    memset(framebuffer, 0, LCD_BUFFER_SIZE);
}

// Set pixel in framebuffer
static void set_pixel(int x, int y, bool on)
{
    if (x < 0 || x >= LCD_WIDTH || y < 0 || y >= LCD_HEIGHT) {
        return;
    }
    
    int page = y / 8;
    int bit = y % 8;
    int index = page * LCD_WIDTH + x;
    
    if (on) {
        framebuffer[index] |= (1 << bit);
    } else {
        framebuffer[index] &= ~(1 << bit);
    }
}

// Draw character in framebuffer
static void draw_char(int x, int y, char c)
{
    if (c >= '0' && c <= '9') {
        c = c - '0';
    } else if (c >= 'A' && c <= 'Z') {
        c = c - 'A' + 10;
    } else {
        return;  // Unsupported character
    }
    
    for (int col = 0; col < 5; col++) {
        uint8_t col_data = font_5x7[c][col];
        for (int row = 0; row < 7; row++) {
            if (col_data & (1 << row)) {
                set_pixel(x + col, y + row, true);
            }
        }
    }
}

// Draw string in framebuffer
static void draw_string(int x, int y, const char *str)
{
    int pos = x;
    while (*str && pos < LCD_WIDTH - 5) {
        draw_char(pos, y, *str);
        pos += 6;  // 5 pixels + 1 space
        str++;
    }
}

// Update display from framebuffer
static void update_display(void)
{
    ESP_ERROR_CHECK(esp_lcd_panel_draw_bitmap(panel_handle, 0, 0, LCD_WIDTH, LCD_HEIGHT, framebuffer));
}

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Framebuffer Example");
    
    // Initialize I2C and display
    i2c_master_init();
    vTaskDelay(100 / portTICK_PERIOD_MS);
    ssd1306_init();
    
    int counter = 0;
    
    while (1) {
        // Clear framebuffer
        clear_framebuffer();
        
        // Draw text
        draw_string(10, 10, "HELLO");
        draw_string(10, 25, "WORLD");
        
        // Draw counter
        char count_str[10];
        sprintf(count_str, "%d", counter);
        draw_string(10, 40, count_str);
        
        // Update display
        update_display();
        
        counter++;
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

### Example 4: Display Sensor Data

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "driver/i2c.h"
#include "driver/adc.h"
#include "esp_lcd_panel_io.h"
#include "esp_lcd_panel_vendor.h"
#include "esp_lcd_panel_ops.h"
#include "esp_lcd_panel_ssd1306.h"

#define TAG "OLED_SENSOR"

// Include initialization functions from Example 3
// (i2c_master_init, ssd1306_init, framebuffer functions)

// Read temperature from ADC
static float read_temperature(void)
{
    int adc_raw = adc1_get_raw(ADC1_CHANNEL_0);
    float voltage = adc_raw * (3.3 / 4095.0);
    float temperature = (voltage - 0.5) * 100.0;
    return temperature;
}

// Draw integer in framebuffer
static void draw_int(int x, int y, int num)
{
    char str[10];
    sprintf(str, "%d", num);
    draw_string(x, y, str);
}

// Draw float in framebuffer
static void draw_float(int x, int y, float num)
{
    char str[20];
    sprintf(str, "%.1f", num);
    draw_string(x, y, str);
}

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Sensor Display");
    
    // Initialize I2C and display
    i2c_master_init();
    vTaskDelay(100 / portTICK_PERIOD_MS);
    ssd1306_init();
    
    // Initialize ADC
    adc1_config_width(ADC_WIDTH_BIT_12);
    adc1_config_channel_atten(ADC1_CHANNEL_0, ADC_ATTEN_DB_11);
    
    int counter = 0;
    
    while (1) {
        // Read temperature
        float temp = read_temperature();
        
        // Clear framebuffer
        clear_framebuffer();
        
        // Draw title
        draw_string(0, 0, "SENSOR");
        draw_string(0, 10, "DATA");
        
        // Draw temperature
        draw_string(0, 25, "TEMP:");
        draw_float(50, 25, temp);
        draw_string(90, 25, "C");
        
        // Draw counter
        draw_string(0, 40, "COUNT:");
        draw_int(50, 40, counter);
        
        // Update display
        update_display();
        
        counter++;
        vTaskDelay(2000 / portTICK_PERIOD_MS);
    }
}
```

---

## Advanced Features

### Using esp_lcd_draw_bitmap

The official driver provides efficient bitmap drawing:

```c
// Draw a bitmap at specific position
esp_err_t esp_lcd_panel_draw_bitmap(
    esp_lcd_panel_handle_t panel,
    int x_start,
    int y_start,
    int width,
    int height,
    const uint8_t *bitmap
);
```

### Panel Operations

```c
// Clear display
esp_lcd_panel_clear(panel_handle, NULL);

// Turn display on/off
esp_lcd_panel_disp_on_off(panel_handle, true);  // On
esp_lcd_panel_disp_on_off(panel_handle, false); // Off

// Reset display
esp_lcd_panel_reset(panel_handle);

// Mirror display
esp_lcd_panel_mirror(panel_handle, true, true);  // Mirror X and Y
```

### Invert Display

```c
// Invert display colors
esp_lcd_panel_invert_color(panel_handle, true);   // Inverted
esp_lcd_panel_invert_color(panel_handle, false);  // Normal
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
| Garbled display | Wrong initialization | Check panel configuration |
| No display | I2C not working | Verify I2C wiring and pull-ups |

### Common Issues

**Issue: Display stays blank**
```c
// Check I2C connection
esp_err_t ret = i2c_master_probe(I2C_MASTER_NUM, SSD1306_I2C_ADDRESS, 1);
if (ret != ESP_OK) {
    ESP_LOGE(TAG, "I2C probe failed: %s", esp_err_to_name(ret));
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

**Issue: Component not found**
```bash
# Check if component is available
ls $IDF_PATH/components/esp_lcd/
ls $IDF_PATH/components/esp_lcd_panel_io/
ls $IDF_PATH/components/esp_lcd_panel_ssd1306/
```

**Issue: Build errors**
```bash
# Clean and rebuild
idf.py fullclean
idf.py build
```

---

## Quick Reference

### Official Components

| Component | Header File | Purpose |
|-----------|-------------|---------|
| `esp_lcd` | `esp_lcd.h` | LCD driver framework |
| `esp_lcd_panel_io` | `esp_lcd_panel_io.h` | Panel I/O interface |
| `esp_lcd_panel_ops` | `esp_lcd_panel_ops.h` | Panel operations |
| `esp_lcd_panel_ssd1306` | `esp_lcd_panel_ssd1306.h` | SSD1306 driver |
| `driver/i2c` | `driver/i2c.h` | I2C driver |

### Common Functions

| Function | Purpose |
|----------|---------|
| `esp_lcd_new_panel_io_i2c()` | Create I2C panel IO |
| `esp_lcd_new_panel_ssd1306()` | Create SSD1306 panel |
| `esp_lcd_panel_init()` | Initialize panel |
| `esp_lcd_panel_draw_bitmap()` | Draw bitmap |
| `esp_lcd_panel_clear()` | Clear display |
| `esp_lcd_panel_disp_on_off()` | Turn display on/off |

### Build Commands

```bash
# Configure project
idf.py menuconfig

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

## Next Steps

1. **Start with Example 1** - Get basic display working
2. **Use Example 3** - Implement framebuffer for text
3. **Add sensors** - Display real data (Example 4)
4. **Create UI** - Build a menu system
5. **Add graphics** - Draw shapes and icons
6. **Integrate with WiFi** - Display network info

---

## Official Documentation

- **ESP LCD Driver**: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/lcd.html
- **SSD1306 Panel Driver**: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/esp_lcd_panel_ssd1306.html
- **I2C Driver**: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/i2c.html

---

**Happy Coding with Official Drivers!** 🚀
