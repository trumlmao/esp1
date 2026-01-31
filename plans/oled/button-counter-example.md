# Button Counter with OLED Display

## Overview

This example demonstrates how to:
1. Connect a button to GPIO 7
2. Detect button presses
3. Increment a counter
4. Display the counter on a 0.96" OLED screen

## Hardware Connection

### OLED Display (I2C)

```
OLED VCC → ESP32 3.3V
OLED GND → ESP32 GND
OLED SDA → ESP32 GPIO 21
OLED SCL → ESP32 GPIO 22
```

### Button

```
Button Pin 1 → ESP32 GPIO 7
Button Pin 2 → ESP32 GND
```

**Note:** The button should be connected between GPIO 7 and GND. When pressed, it will pull GPIO 7 LOW.

## Complete Example Code

```c
#include <stdio.h>
#include <string.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "freertos/queue.h"
#include "esp_log.h"
#include "driver/gpio.h"
#include "driver/i2c.h"
#include "ssd1306.h"

#define TAG "BUTTON_COUNTER"

// I2C Configuration
#define I2C_MASTER_SCL_IO 22
#define I2C_MASTER_SDA_IO 21
#define I2C_MASTER_NUM I2C_NUM_0
#define I2C_MASTER_FREQ_HZ 400000

// Button Configuration
#define BUTTON_GPIO 7
#define BUTTON_ACTIVE_LEVEL 0  // LOW when pressed

// Display handle
static ssd1306_handle_t display = NULL;

// Counter value
static volatile int counter = 0;

// Queue for button events
static QueueHandle_t button_queue = NULL;

// Button event structure
typedef struct {
    int counter_value;
} button_event_t;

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

// Button interrupt handler
static void IRAM_ATTR button_isr_handler(void *arg)
{
    // Increment counter
    counter++;
    
    // Send event to queue
    button_event_t event = {
        .counter_value = counter
    };
    
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    xQueueSendFromISR(button_queue, &event, &xHigherPriorityTaskWoken);
    
    if (xHigherPriorityTaskWoken == pdTRUE) {
        portYIELD_FROM_ISR();
    }
}

// Initialize button GPIO
static void button_init(void)
{
    ESP_LOGI(TAG, "Initializing button on GPIO %d", BUTTON_GPIO);
    
    // Configure button GPIO
    gpio_config_t io_conf = {
        .pin_bit_mask = (1ULL << BUTTON_GPIO),
        .mode = GPIO_MODE_INPUT,
        .pull_up_en = GPIO_PULLUP_ENABLE,  // Enable internal pull-up
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_NEGEDGE,  // Interrupt on falling edge (button press)
    };
    
    ESP_ERROR_CHECK(gpio_config(&io_conf));
    
    // Install GPIO interrupt service
    ESP_ERROR_CHECK(gpio_install_isr_service(0));
    
    // Add interrupt handler
    ESP_ERROR_CHECK(gpio_isr_handler_add(BUTTON_GPIO, button_isr_handler, NULL));
    
    ESP_LOGI(TAG, "Button initialized");
}

// Update OLED display
static void update_display(int count)
{
    char count_str[20];
    
    // Clear screen
    ssd1306_clear_screen(display, 0x00);
    
    // Draw title
    ssd1306_draw_string(display, 10, 0, (uint8_t *)"COUNTER:", 16, 1);
    
    // Draw counter value
    sprintf(count_str, "%d", count);
    ssd1306_draw_string(display, 10, 20, (uint8_t *)count_str, 16, 1);
    
    // Draw instruction
    ssd1306_draw_string(display, 10, 40, (uint8_t *)"PRESS BTN", 16, 1);
    
    // Refresh display
    ssd1306_refresh_gram(display);
}

// Display task
static void display_task(void *pvParameters)
{
    button_event_t event;
    
    ESP_LOGI(TAG, "Display task started");
    
    while (1) {
        // Wait for button event
        if (xQueueReceive(button_queue, &event, pdMS_TO_TICKS(100)) == pdTRUE) {
            // Update display with new counter value
            update_display(event.counter_value);
            ESP_LOGI(TAG, "Counter updated to: %d", event.counter_value);
        }
    }
}

void app_main(void)
{
    ESP_LOGI(TAG, "Button Counter with OLED Display");
    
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
    
    // Initialize button
    button_init();
    
    // Create queue for button events
    button_queue = xQueueCreate(10, sizeof(button_event_t));
    if (button_queue == NULL) {
        ESP_LOGE(TAG, "Failed to create queue");
        return;
    }
    
    // Create display task
    BaseType_t ret = xTaskCreate(
        display_task,
        "display_task",
        4096,
        NULL,
        1,
        NULL,
        1,
        NULL
    );
    
    if (ret != pdPASS) {
        ESP_LOGE(TAG, "Failed to create display task");
        return;
    }
    
    ESP_LOGI(TAG, "Display task created");
    
    // Initial display
    update_display(counter);
    
    ESP_LOGI(TAG, "System ready - Press button to increment counter");
    
    // Main loop
    while (1) {
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

## How It Works

### 1. Initialization
- I2C is initialized for OLED communication
- OLED display is created and initialized
- Button GPIO is configured with interrupt
- Queue is created for button events
- Display task is created

### 2. Button Detection
- Button is connected between GPIO 7 and GND
- Internal pull-up resistor keeps GPIO HIGH when button is not pressed
- When button is pressed, GPIO goes LOW (falling edge)
- Interrupt is triggered on falling edge

### 3. Counter Update
- Interrupt handler increments counter
- Counter value is sent to queue
- Display task receives event from queue
- Display is updated with new counter value

### 4. Display Update
- Screen is cleared
- Title "COUNTER:" is drawn
- Counter value is drawn
- Instruction "PRESS BTN" is drawn
- Display is refreshed

## Wiring Diagram

```
    ESP32
    ┌─────────────────────────────────────┐
    │                                 │
    │  3.3V ────────────────────────▶│ OLED VCC
    │                                 │
    │  GND   ────────────────────────▶│ OLED GND
    │                                 │
    │  GPIO21 ────────────────────────▶│ OLED SDA
    │                                 │
    │  GPIO22 ────────────────────────▶│ OLED SCL
    │                                 │
    │  GPIO7  ◀────────────────────────│
    │         │                        │
    │         └────────────────────────┘
    │                                 │
    │         BUTTON                    │
    │         Pin 1                    │
    │                                 │
    │  GND   ────────────────────────▶│ BUTTON Pin 2
    │                                 │
    └─────────────────────────────────────┘
```

## Build and Flash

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

### Button Not Working

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| Counter not incrementing | Button not pressed | Check button connection |
| Counter increments randomly | Floating pin | Check pull-up resistor |
| Counter increments multiple times | Bouncing | Add debounce logic |

### Display Not Working

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| Blank screen | No power | Check OLED VCC and GND |
| Garbled display | Wrong I2C address | Try 0x3C or 0x3D |
| No display | I2C not working | Verify I2C wiring |

### Adding Debounce

If you experience button bouncing (multiple increments per press), add debounce:

```c
// Add debounce timer
static esp_timer_handle_t debounce_timer = NULL;
static volatile bool button_pressed = false;

// Timer callback
static void debounce_timer_callback(void *arg)
{
    button_pressed = false;
}

// Modified ISR handler
static void IRAM_ATTR button_isr_handler(void *arg)
{
    if (!button_pressed) {
        button_pressed = true;
        counter++;
        
        button_event_t event = {
            .counter_value = counter
        };
        
        BaseType_t xHigherPriorityTaskWoken = pdFALSE;
        xQueueSendFromISR(button_queue, &event, &xHigherPriorityTaskWoken);
        
        if (xHigherPriorityTaskWoken == pdTRUE) {
            portYIELD_FROM_ISR();
        }
        
        // Start debounce timer (50ms)
        esp_timer_start_once(debounce_timer, 50 / portTICK_PERIOD_MS);
    }
}
```

## Customization

### Change Button GPIO

```c
#define BUTTON_GPIO 4  // Change to any available GPIO
```

### Change OLED I2C Pins

```c
#define I2C_MASTER_SCL_IO 18  // Change to any available GPIO
#define I2C_MASTER_SDA_IO 19  // Change to any available GPIO
```

### Add Multiple Buttons

```c
#define BUTTON1_GPIO 7
#define BUTTON2_GPIO 8
#define BUTTON3_GPIO 9

// Initialize each button with separate ISR handlers
```

---

**Happy Coding!** 🚀
