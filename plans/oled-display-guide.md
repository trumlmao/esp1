# 0.96" OLED Display Guide for ESP32

## Table of Contents
1. [Introduction](#introduction)
2. [Hardware Overview](#hardware-overview)
3. [Wiring Diagram](#wiring-diagram)
4. [Library Setup](#library-setup)
5. [Basic Examples](#basic-examples)
6. [Advanced Features](#advanced-features)
7. [Project Ideas](#project-ideas)
8. [Troubleshooting](#troubleshooting)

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

### Why Use OLED?

| Advantage | Description |
|-----------|-------------|
| **Low Power** | Only lit pixels consume power |
| **High Contrast** | True blacks, excellent visibility |
| **Fast Response** | No backlight needed |
| **Wide Viewing Angle** | 160+ degrees |
| **Compact** | Perfect for small projects |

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

### Pinout (SPI Version - Less Common)

```
OLED Display          ESP32
─────────────        ─────
GND      ──────────▶ GND
VCC      ──────────▶ 3.3V
D0/SCK   ──────────▶ GPIO 18 (SPI CLK)
D1/SDA   ──────────▶ GPIO 23 (SPI MOSI)
RES      ──────────▶ GPIO 4 (Reset)
DC       ──────────▶ GPIO 2 (Data/Command)
CS       ──────────▶ GPIO 15 (Chip Select)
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

**Note:** You can use other GPIO pins for I2C, but GPIO 21/22 are the standard I2C pins on ESP32.

---

## Library Setup

### Option 1: Using ESP-IDF Component (Recommended)

Create a new component in your project:

```bash
cd ~/Documents/esp322/esp1
mkdir -p components/ssd1306
cd components/ssd1306
```

Download the SSD1306 library:
```bash
git clone https://github.com/nopnop2002/esp-idf-ssd1306.git .
```

Update [`components/ssd1306/CMakeLists.txt`](components/ssd1306/CMakeLists.txt):
```cmake
idf_component_register(
    SRCS "ssd1306.c" "ssd1306_fonts.c"
    INCLUDE_DIRS "."
    REQUIRES driver
)
```

### Option 2: Using Adafruit SSD1306 Library

For ESP-IDF, you can use a port of the Adafruit library:

```bash
cd components
git clone https://github.com/ThingPulse/esp8266-oled-ssd1306.git
```

### Option 3: Simple Custom Implementation

For learning purposes, I'll provide a simple implementation below.

---

## Basic Examples

### Example 1: Hello World - Simple Text Display

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/i2c.h"
#include "esp_log.h"

#define TAG "OLED"
#define I2C_MASTER_SCL_IO 22
#define I2C_MASTER_SDA_IO 21
#define I2C_MASTER_NUM I2C_NUM_0
#define I2C_MASTER_FREQ_HZ 400000
#define SSD1306_ADDRESS 0x3C

// SSD1306 display dimensions
#define SSD1306_WIDTH 128
#define SSD1306_HEIGHT 64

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

// Write command to SSD1306
static esp_err_t ssd1306_write_command(uint8_t cmd)
{
    uint8_t buf[2] = {0x80, cmd};  // 0x80 = command byte
    return i2c_master_write_to_device(I2C_MASTER_NUM, SSD1306_ADDRESS, buf, 2, 1000 / portTICK_PERIOD_MS);
}

// Write data to SSD1306
static esp_err_t ssd1306_write_data(uint8_t *data, size_t len)
{
    uint8_t *buf = malloc(len + 1);
    buf[0] = 0x40;  // 0x40 = data byte
    memcpy(&buf[1], data, len);
    
    esp_err_t ret = i2c_master_write_to_device(I2C_MASTER_NUM, SSD1306_ADDRESS, buf, len + 1, 1000 / portTICK_PERIOD_MS);
    free(buf);
    return ret;
}

// Initialize SSD1306
static esp_err_t ssd1306_init(void)
{
    // Display off
    ssd1306_write_command(0xAE);
    
    // Set multiplex ratio
    ssd1306_write_command(0xA8);
    ssd1306_write_command(0x3F);
    
    // Set display offset
    ssd1306_write_command(0xD3);
    ssd1306_write_command(0x00);
    
    // Set display start line
    ssd1306_write_command(0x40);
    
    // Charge pump setting
    ssd1306_write_command(0x8D);
    ssd1306_write_command(0x14);
    
    // Set segment re-map
    ssd1306_write_command(0xA1);
    
    // Set COM output scan direction
    ssd1306_write_command(0xC8);
    
    // Set COM pins hardware configuration
    ssd1306_write_command(0xDA);
    ssd1306_write_command(0x12);
    
    // Set contrast control
    ssd1306_write_command(0x81);
    ssd1306_write_command(0xCF);
    
    // Set pre-charge period
    ssd1306_write_command(0xD9);
    ssd1306_write_command(0xF1);
    
    // Set VCOMH deselect level
    ssd1306_write_command(0xDB);
    ssd1306_write_command(0x40);
    
    // Set entire display on/off
    ssd1306_write_command(0xA4);
    
    // Set normal/inverse display
    ssd1306_write_command(0xA6);
    
    // Display on
    ssd1306_write_command(0xAF);
    
    return ESP_OK;
}

// Clear display
static void ssd1306_clear(void)
{
    static uint8_t buffer[SSD1306_WIDTH * SSD1306_HEIGHT / 8];
    memset(buffer, 0, sizeof(buffer));
    ssd1306_write_data(buffer, sizeof(buffer));
}

// Simple 5x7 font (subset)
static const uint8_t font_5x7[][5] = {
    {0x00, 0x00, 0x00, 0x00, 0x00}, // space
    {0x00, 0x00, 0x5F, 0x00, 0x00}, // !
    {0x00, 0x07, 0x00, 0x07, 0x00}, // "
    {0x14, 0x7F, 0x14, 0x7F, 0x14}, // #
    {0x24, 0x2A, 0x7F, 0x2A, 0x12}, // $
    {0x23, 0x13, 0x08, 0x64, 0x62}, // %
    {0x36, 0x49, 0x55, 0x22, 0x50}, // &
    {0x00, 0x05, 0x03, 0x00, 0x00}, // '
    {0x00, 0x1C, 0x22, 0x41, 0x00}, // (
    {0x00, 0x41, 0x22, 0x1C, 0x00}, // )
    {0x14, 0x08, 0x3E, 0x08, 0x14}, // *
    {0x08, 0x08, 0x3E, 0x08, 0x08}, // +
    {0x00, 0x50, 0x30, 0x00, 0x00}, // ,
    {0x08, 0x08, 0x08, 0x08, 0x08}, // -
    {0x00, 0x60, 0x60, 0x00, 0x00}, // .
    {0x20, 0x10, 0x08, 0x04, 0x02}, // /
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
    {0x00, 0x36, 0x36, 0x00, 0x00}, // :
    {0x00, 0x56, 0x36, 0x00, 0x00}, // ;
    {0x08, 0x14, 0x22, 0x41, 0x00}, // <
    {0x14, 0x14, 0x14, 0x14, 0x14}, // =
    {0x00, 0x41, 0x22, 0x14, 0x08}, // >
    {0x02, 0x01, 0x51, 0x09, 0x06}, // ?
    {0x32, 0x49, 0x79, 0x41, 0x3E}, // @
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

// Draw character at position
static void ssd1306_draw_char(uint8_t x, uint8_t y, char c)
{
    if (c < 32 || c > 90) c = 32;  // Default to space
    
    uint8_t buffer[SSD1306_WIDTH * SSD1306_HEIGHT / 8];
    memset(buffer, 0, sizeof(buffer));
    
    // Set page and column
    ssd1306_write_command(0xB0 + y);
    ssd1306_write_command(0x00 + (x & 0x0F));
    ssd1306_write_command(0x10 + ((x >> 4) & 0x0F));
    
    // Write character data
    ssd1306_write_data((uint8_t*)font_5x7[c - 32], 5);
}

// Draw string
static void ssd1306_draw_string(uint8_t x, uint8_t y, const char *str)
{
    uint8_t pos = x;
    while (*str && pos < SSD1306_WIDTH - 5) {
        ssd1306_draw_char(pos, y, *str);
        pos += 6;  // 5 pixels + 1 space
        str++;
    }
}

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Display Example");
    
    // Initialize I2C
    ESP_ERROR_CHECK(i2c_master_init());
    ESP_LOGI(TAG, "I2C initialized");
    
    // Initialize display
    vTaskDelay(100 / portTICK_PERIOD_MS);
    ESP_ERROR_CHECK(ssd1306_init());
    ESP_LOGI(TAG, "SSD1306 initialized");
    
    // Clear display
    ssd1306_clear();
    vTaskDelay(100 / portTICK_PERIOD_MS);
    
    // Display text
    ssd1306_draw_string(10, 0, "HELLO");
    ssd1306_draw_string(10, 1, "WORLD!");
    ssd1306_draw_string(10, 3, "ESP32");
    ssd1306_draw_string(10, 4, "OLED");
    
    ESP_LOGI(TAG, "Text displayed");
    
    while (1) {
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

### Example 2: Display Sensor Data

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/i2c.h"
#include "driver/adc.h"
#include "esp_log.h"

#define TAG "OLED_SENSOR"

// Include the OLED functions from Example 1
// (i2c_master_init, ssd1306_init, ssd1306_clear, ssd1306_draw_string, etc.)

// Convert integer to string
static void int_to_str(int num, char *str)
{
    int i = 0;
    int is_negative = 0;
    
    if (num < 0) {
        is_negative = 1;
        num = -num;
    }
    
    if (num == 0) {
        str[i++] = '0';
    } else {
        char temp[10];
        int j = 0;
        while (num > 0) {
            temp[j++] = '0' + (num % 10);
            num /= 10;
        }
        while (j > 0) {
            str[i++] = temp[--j];
        }
    }
    
    if (is_negative) {
        str[i++] = '-';
    }
    str[i] = '\0';
}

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
    
    // Initialize I2C and OLED
    i2c_master_init();
    vTaskDelay(100 / portTICK_PERIOD_MS);
    ssd1306_init();
    ssd1306_clear();
    
    // Initialize ADC
    adc1_config_width(ADC_WIDTH_BIT_12);
    adc1_config_channel_atten(ADC1_CHANNEL_0, ADC_ATTEN_DB_11);
    
    char temp_str[20];
    int counter = 0;
    
    while (1) {
        // Read temperature
        float temp = read_temperature();
        
        // Clear display
        ssd1306_clear();
        
        // Display title
        ssd1306_draw_string(0, 0, "SENSOR DATA");
        
        // Display temperature
        ssd1306_draw_string(0, 2, "TEMP:");
        int_to_str((int)temp, temp_str);
        ssd1306_draw_string(50, 2, temp_str);
        ssd1306_draw_string(80, 2, "C");
        
        // Display counter
        ssd1306_draw_string(0, 4, "COUNT:");
        int_to_str(counter, temp_str);
        ssd1306_draw_string(50, 4, temp_str);
        
        counter++;
        vTaskDelay(2000 / portTICK_PERIOD_MS);
    }
}
```

### Example 3: Animated Display

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/i2c.h"
#include "esp_log.h"

#define TAG "OLED_ANIM"

// Include OLED functions from Example 1

// Simple animation frames
static const uint8_t animation_frames[][8] = {
    {0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00},  // Frame 0
    {0x00, 0x00, 0x18, 0x3C, 0x3C, 0x18, 0x00, 0x00},  // Frame 1
    {0x00, 0x3C, 0x7E, 0xFF, 0xFF, 0x7E, 0x3C, 0x00},  // Frame 2
    {0x3C, 0x7E, 0xFF, 0xFF, 0xFF, 0xFF, 0x7E, 0x3C},  // Frame 3
};

// Draw 8x8 bitmap
static void ssd1306_draw_bitmap(uint8_t x, uint8_t y, const uint8_t *bitmap)
{
    ssd1306_write_command(0xB0 + y);
    ssd1306_write_command(0x00 + (x & 0x0F));
    ssd1306_write_command(0x10 + ((x >> 4) & 0x0F));
    ssd1306_write_data((uint8_t*)bitmap, 8);
}

void app_main(void)
{
    ESP_LOGI(TAG, "OLED Animation");
    
    i2c_master_init();
    vTaskDelay(100 / portTICK_PERIOD_MS);
    ssd1306_init();
    
    int frame = 0;
    
    while (1) {
        ssd1306_clear();
        
        // Draw animated box
        ssd1306_draw_bitmap(60, 3, animation_frames[frame]);
        
        // Display frame number
        char frame_str[10];
        sprintf(frame_str, "FRAME %d", frame);
        ssd1306_draw_string(40, 0, frame_str);
        
        frame = (frame + 1) % 4;
        vTaskDelay(500 / portTICK_PERIOD_MS);
    }
}
```

---

## Advanced Features

### Custom Fonts

You can create custom fonts by defining character bitmaps:

```c
// 8x8 font example
static const uint8_t font_8x8[][8] = {
    {0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00},  // space
    {0x00, 0x00, 0x5F, 0x00, 0x00, 0x00, 0x00, 0x00},  // !
    // ... more characters
};
```

### Graphics Functions

```c
// Draw horizontal line
static void ssd1306_draw_hline(uint8_t x, uint8_t y, uint8_t width)
{
    for (uint8_t i = 0; i < width; i++) {
        ssd1306_draw_pixel(x + i, y);
    }
}

// Draw vertical line
static void ssd1306_draw_vline(uint8_t x, uint8_t y, uint8_t height)
{
    for (uint8_t i = 0; i < height; i++) {
        ssd1306_draw_pixel(x, y + i);
    }
}

// Draw rectangle
static void ssd1306_draw_rect(uint8_t x, uint8_t y, uint8_t width, uint8_t height)
{
    ssd1306_draw_hline(x, y, width);
    ssd1306_draw_hline(x, y + height - 1, width);
    ssd1306_draw_vline(x, y, height);
    ssd1306_draw_vline(x + width - 1, y, height);
}

// Draw filled rectangle
static void ssd1306_fill_rect(uint8_t x, uint8_t y, uint8_t width, uint8_t height)
{
    for (uint8_t j = 0; j < height; j++) {
        for (uint8_t i = 0; i < width; i++) {
            ssd1306_draw_pixel(x + i, y + j);
        }
    }
}
```

### Scroll Display

```c
// Scroll right
static void ssd1306_scroll_right(uint8_t start_page, uint8_t end_page, uint8_t speed)
{
    ssd1306_write_command(0x26);  // Right scroll
    ssd1306_write_command(0x00);  // Dummy byte
    ssd1306_write_command(start_page);
    ssd1306_write_command(speed);
    ssd1306_write_command(end_page);
    ssd1306_write_command(0x00);  // Dummy byte
    ssd1306_write_command(0xFF);  // Dummy byte
    ssd1306_write_command(0x2F);  // Activate scroll
}

// Stop scrolling
static void ssd1306_scroll_stop(void)
{
    ssd1306_write_command(0x2E);  // Deactivate scroll
}
```

---

## Project Ideas

### 1. Digital Clock
- Display current time
- Show date
- Add alarm functionality

### 2. Weather Station
- Display temperature and humidity
- Show weather icons
- Update from online API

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
| Garbled display | Wrong initialization | Check init sequence |
| No display | I2C not working | Verify I2C wiring and pull-ups |

### Common Issues

**Issue: Display stays blank**
```c
// Check I2C connection
esp_err_t ret = i2c_master_write_to_device(I2C_MASTER_NUM, 0x3C, &cmd, 1, 1000);
if (ret != ESP_OK) {
    ESP_LOGE(TAG, "I2C write failed: %s", esp_err_to_name(ret));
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

**Issue: Display flickers**
- Check power supply stability
- Ensure proper ground connection
- Reduce I2C clock speed

**Issue: Partial display**
- Check display resolution settings
- Verify page/column addressing
- Check buffer size

---

## Quick Reference

### Common Commands

| Command | Description |
|---------|-------------|
| `0xAE` | Display off |
| `0xAF` | Display on |
| `0xA6` | Normal display |
| `0xA7` | Inverse display |
| `0x81` | Set contrast |
| `0xA5` | Entire display on |
| `0xA4` | Resume to RAM content |
| `0x8D` | Charge pump setting |
| `0xD3` | Set display offset |
| `0x40` | Set display start line |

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
```

---

## Next Steps

1. **Start with Example 1** - Get basic text working
2. **Add sensors** - Display real data
3. **Create UI** - Build a menu system
4. **Add graphics** - Draw shapes and icons
5. **Integrate with WiFi** - Display network info

---

**Happy Coding!** 🚀
