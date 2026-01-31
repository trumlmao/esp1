B# Code Explanation Guide - Button Counter with OLED Display

## Overview

This guide explains the [`main/main.c`](main/main.c) code in detail, helping you understand how the button counter system works with the OLED display.

## File Structure

```
main/
└── main.c              # Main application file
```

## Code Breakdown

### 1. Include Statements

```c
#include <stdio.h>
#include <string.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "freertos/queue.h"
#include "driver/gpio.h"
#include "esp_log.h"
#include "ssd1306.h"
```

**What these do:**
- `stdio.h` - Standard input/output functions (like `printf`, `sprintf`)
- `string.h` - String manipulation functions (like `memset`)
- `freertos/FreeRTOS.h` - FreeRTOS core definitions
- `freertos/task.h` - Task creation and management
- `freertos/queue.h` - Queue for inter-task communication
- `driver/gpio.h` - GPIO pin control
- `esp_log.h` - Logging functions
- `ssd1306.h` - OLED display driver

### 2. Configuration Defines

```c
// Button Configuration
#define BUTTON1_GPIO 7
#define BUTTON2_GPIO 6
#define BUTTON_ACTIVE_LEVEL 0  // LOW when pressed

// OLED Configuration
#define I2C_MASTER_SCL_IO 22
#define I2C_MASTER_SDA_IO 21
#define I2C_MASTER_FREQ_HZ 100000
#define SSD1306_I2C_ADDRESS 0x3C
```

**What these do:**
- `BUTTON1_GPIO` - GPIO pin for button 1 (increments counter)
- `BUTTON2_GPIO` - GPIO pin for button 2 (decrements counter)
- `BUTTON_ACTIVE_LEVEL` - Logic level when button is pressed (0 = LOW)
- `I2C_MASTER_SCL_IO` - I2C clock line pin (GPIO 22)
- `I2C_MASTER_SDA_IO` - I2C data line pin (GPIO 21)
- `I2C_MASTER_FREQ_HZ` - I2C communication speed (100 kHz)
- `SSD1306_I2C_ADDRESS` - OLED display I2C address

### 3. Global Variables

```c
static const char *TAG = "MAIN";

// Display handle
static ssd1306_handle_t display = NULL;

// Counter value
static volatile int counter = 0;

// Queue for button events
static QueueHandle_t button_queue = NULL;
```

**What these do:**
- `TAG` - Tag for logging messages (appears in serial output)
- `display` - Handle for OLED display operations
- `counter` - The counter value (volatile because modified in ISR)
- `button_queue` - Queue for passing button events from ISR to task

**Why `volatile`?**
The `volatile` keyword tells the compiler that the variable can change at any time (by the interrupt handler), so it shouldn't optimize away reads/writes to it.

### 4. Data Structures

```c
typedef struct {
    int counter_value;
} button_event_t;
```

**What this does:**
- Defines a structure to hold button event data
- Currently only stores the counter value
- Can be extended to include more information (button ID, timestamp, etc.)

### 5. Interrupt Service Routines (ISRs)

#### Button 1 ISR (Increment)

```c
static void IRAM_ATTR button1_isr_handler(void *arg)
{
    counter++;
    
    button_event_t event = {
        .counter_value = counter
    };
    
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    xQueueSendFromISR(button_queue, &event, &xHigherPriorityTaskWoken);
    
    if (xHigherPriorityTaskWoken == pdTRUE) {
        portYIELD_FROM_ISR();
    }
}
```

**Step-by-step explanation:**

1. **`IRAM_ATTR`** - Places this function in IRAM (Instruction RAM) for faster execution
   - ISRs need to execute quickly
   - IRAM is faster than flash memory

2. **`counter++`** - Increment the counter
   - Simple integer increment
   - Happens immediately when button is pressed

3. **Create event structure** - Package the counter value
   ```c
   button_event_t event = {
       .counter_value = counter
   };
   ```

4. **Send to queue from ISR** - Pass event to display task
   ```c
   xQueueSendFromISR(button_queue, &event, &xHigherPriorityTaskWoken);
   ```
   - `xQueueSendFromISR` - Special version for use in ISRs
   - `button_queue` - Queue to send to
   - `&event` - Pointer to event data
   - `xHigherPriorityTaskWoken` - Output parameter

5. **Context switch if needed** - Yield to higher priority task
   ```c
   if (xHigherPriorityTaskWoken == pdTRUE) {
       portYIELD_FROM_ISR();
   }
   ```
   - If a higher priority task was woken, switch to it
   - Ensures responsive system

#### Button 2 ISR (Decrement)

```c
static void IRAM_ATTR button2_isr_handler(void *arg)
{
    counter--;
    
    button_event_t event = {
        .counter_value = counter
    };
    
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    xQueueSendFromISR(button_queue, &event, &xHigherPriorityTaskWoken);
    
    if (xHigherPriorityTaskWoken == pdTRUE) {
       portYIELD_FROM_ISR();
    }
}
```

**Same as Button 1 ISR, but decrements counter instead.**

### 6. Display Functions

#### Update Display Function

```c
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
    
    // Draw instructions
    ssd1306_draw_string(display, 10, 40, (uint8_t *)"BTN1: +", 16, 1);
    ssd1306_draw_string(display, 10, 50, (uint8_t *)"BTN2: -", 16, 1);
    
    // Refresh display
    ssd1306_refresh_gram(display);
}
```

**Step-by-step explanation:**

1. **Create buffer for string** - `char count_str[20];`
   - Buffer to hold counter as string
   - 20 bytes is enough for large numbers

2. **Clear screen** - `ssd1306_clear_screen(display, 0x00);`
   - Clears entire display
   - `0x00` = clear with black (off)

3. **Draw title** - `ssd1306_draw_string(display, 10, 0, (uint8_t *)"COUNTER:", 16, 1);`
   - `display` - Display handle
   - `10` - X position (pixels from left)
   - `0` - Y position (pixels from top)
   - `(uint8_t *)"COUNTER:"` - Text to draw
   - `16` - Font size (16 pixels tall)
   - `1` - Color (1 = white/on)

4. **Convert counter to string** - `sprintf(count_str, "%d", count);`
   - Converts integer to string
   - Stores in `count_str` buffer

5. **Draw counter value** - `ssd1306_draw_string(display, 10, 20, (uint8_t *)count_str, 16, 1);`
   - Draws the counter value at position (10, 20)

6. **Draw instructions** - Shows which button does what
   - "BTN1: +" at position (10, 40)
   - "BTN2: -" at position (10, 50)

7. **Refresh display** - `ssd1306_refresh_gram(display);`
   - Updates the actual display
   - Must call this to see changes

### 7. Display Task

```c
static void display_task(void *pvParameters)
{
    button_event_t event;
    
    while (1) {
        // Wait for button event
        if (xQueueReceive(button_queue, &event, portMAX_DELAY) == pdTRUE) {
            // Update display with new counter value
            update_display(event.counter_value);
        }
    }
}
```

**Step-by-step explanation:**

1. **Event variable** - `button_event_t event;`
   - Local variable to store received event

2. **Infinite loop** - `while (1)`
   - Task runs forever
   - FreeRTOS tasks should never return

3. **Wait for event** - `xQueueReceive(button_queue, &event, portMAX_DELAY)`
   - `button_queue` - Queue to receive from
   - `&event` - Where to store received data
   - `portMAX_DELAY` - Wait forever (no timeout)
   - Returns `pdTRUE` when data received

4. **Update display** - `update_display(event.counter_value);`
   - Updates OLED with new counter value
   - Called only when button is pressed

### 8. Initialization Functions

#### I2C Initialization

```c
static void i2c_master_init(void)
{
    i2c_config_t conf = {
        .mode = I2C_MODE_MASTER,
        .sda_io_num = I2C_MASTER_SDA_IO,
        .sda_pullup_en = GPIO_PULLUP_ENABLE,
        .scl_io_num = I2C_MASTER_SCL_IO,
        .scl_pullup_en = GPIO_PULLUP_ENABLE,
        .master.clk_speed = I2C_MASTER_FREQ_HZ,
    };
    
    i2c_param_config(I2C_NUM_0, &conf);
    i2c_driver_install(I2C_NUM_0, conf.mode, 0, 0, 0);
}
```

**Step-by-step explanation:**

1. **Configure I2C** - Set up I2C parameters
   - `mode` - Master mode (ESP32 controls the bus)
   - `sda_io_num` - SDA pin (GPIO 21)
   - `sda_pullup_en` - Enable pullup on SDA
   - `scl_io_num` - SCL pin (GPIO 22)
   - `scl_pullup_en` - Enable pullup on SCL
   - `master.clk_speed` - Clock speed (100 kHz)

2. **Apply configuration** - `i2c_param_config(I2C_NUM_0, &conf);`
   - Applies configuration to I2C port 0

3. **Install driver** - `i2c_driver_install(I2C_NUM_0, conf.mode, 0, 0, 0);`
   - Installs I2C driver
   - Enables I2C communication

#### OLED Initialization

```c
static void oled_init(void)
{
    i2c_master_init();
    
    display = ssd1306_create(I2C_NUM_0, SSD1306_I2C_ADDRESS);
    if (display == NULL) {
        ESP_LOGE(TAG, "Failed to create SSD1306 display");
        return;
    }
    
    ssd1306_clear_screen(display, 0x00);
    ssd1306_refresh_gram(display);
    
    ESP_LOGI(TAG, "OLED display initialized");
}
```

**Step-by-step explanation:**

1. **Initialize I2C** - `i2c_master_init();`
   - Must initialize I2C before OLED

2. **Create display handle** - `display = ssd1306_create(I2C_NUM_0, SSD1306_I2C_ADDRESS);`
   - Creates display object
   - `I2C_NUM_0` - I2C port number
   - `SSD1306_I2C_ADDRESS` - OLED I2C address (0x3C)

3. **Check for errors** - `if (display == NULL)`
   - If display creation failed, log error

4. **Clear and refresh** - Clear screen and update
   - Ensures clean display on startup

#### GPIO Initialization

```c
static void gpio_init(void)
{
    // Configure button GPIOs
    gpio_config_t io_conf = {
        .pin_bit_mask = (1ULL << BUTTON1_GPIO) | (1ULL << BUTTON2_GPIO),
        .mode = GPIO_MODE_INPUT,
        .pull_up_en = GPIO_PULLUP_ENABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_NEGEDGE,
    };
    
    gpio_config(&io_conf);
    
    // Install ISR service
    gpio_install_isr_service(0);
    
    // Add ISR handlers for buttons
    gpio_isr_handler_add(BUTTON1_GPIO, button1_isr_handler, NULL);
    gpio_isr_handler_add(BUTTON2_GPIO, button2_isr_handler, NULL);
    
    ESP_LOGI(TAG, "GPIO initialized");
}
```

**Step-by-step explanation:**

1. **Configure GPIO** - Set up button pins
   - `pin_bit_mask` - Which pins to configure (GPIO 6 and 7)
   - `mode` - Input mode
   - `pull_up_en` - Enable internal pullup resistor
   - `pull_down_en` - Disable pulldown
   - `intr_type` - Interrupt on falling edge (HIGH to LOW)

2. **Apply configuration** - `gpio_config(&io_conf);`
   - Applies GPIO settings

3. **Install ISR service** - `gpio_install_isr_service(0);`
   - Enables GPIO interrupt handling
   - Must be called before adding ISR handlers

4. **Add ISR handlers** - Connect buttons to ISRs
   - `gpio_isr_handler_add(BUTTON1_GPIO, button1_isr_handler, NULL);`
   - `gpio_isr_handler_add(BUTTON2_GPIO, button2_isr_handler, NULL);`

### 9. Main Function

```c
void app_main(void)
{
    ESP_LOGI(TAG, "Starting ESP32 Button Counter with OLED");
    
    // Create queue for button events
    button_queue = xQueueCreate(10, sizeof(button_event_t));
    if (button_queue == NULL) {
        ESP_LOGE(TAG, "Failed to create button queue");
        return;
    }
    
    // Initialize OLED display
    oled_init();
    
    // Initialize GPIO for buttons
    gpio_init();
    
    // Create display task
    xTaskCreate(display_task, "display_task", 4096, NULL, 1, NULL);
    
    // Initial display update
    update_display(counter);
    
    ESP_LOGI(TAG, "System initialized");
}
```

**Step-by-step explanation:**

1. **Log startup** - `ESP_LOGI(TAG, "Starting ESP32 Button Counter with OLED");`
   - Prints startup message to serial monitor

2. **Create queue** - `button_queue = xQueueCreate(10, sizeof(button_event_t));`
   - Creates queue for button events
   - `10` - Queue size (can hold 10 events)
   - `sizeof(button_event_t)` - Size of each event

3. **Check queue creation** - `if (button_queue == NULL)`
   - If queue creation failed, log error and return

4. **Initialize OLED** - `oled_init();`
   - Sets up I2C and OLED display

5. **Initialize GPIO** - `gpio_init();`
   - Sets up button pins and interrupts

6. **Create display task** - `xTaskCreate(display_task, "display_task", 4096, NULL, 1, NULL);`
   - Creates task to handle display updates
   - `"display_task"` - Task name
   - `4096` - Stack size (bytes)
   - `NULL` - No parameters
   - `1` - Priority (1 = low priority)
   - `NULL` - Don't save task handle

7. **Initial display** - `update_display(counter);`
   - Shows initial counter value (0)

8. **Log completion** - `ESP_LOGI(TAG, "System initialized");`
   - Prints initialization complete message

## How It All Works Together

### Flow Diagram

```
┌─────────────┐
│   Button    │
│   Pressed   │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────┐
│   GPIO Interrupt Triggered           │
│   (Falling Edge: HIGH → LOW)         │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│   ISR Handler Called                 │
│   (button1_isr_handler or            │
│    button2_isr_handler)              │
└──────┬──────────────────────────────┘
       │
       ├─► Increment/Decrement Counter
       │
       ├─► Create Event Structure
       │
       ├─► Send Event to Queue
       │   (xQueueSendFromISR)
       │
       └─► Yield if Higher Priority Task
           (portYIELD_FROM_ISR)
       
       │
       ▼
┌─────────────────────────────────────┐
│   Display Task Woken                │
│   (xQueueReceive returns)           │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│   Update Display Function Called    │
│   (update_display)                  │
└──────┬──────────────────────────────┘
       │
       ├─► Clear Screen
       │
       ├─► Draw "COUNTER:" Title
       │
       ├─► Draw Counter Value
       │
       ├─► Draw Button Instructions
       │
       └─► Refresh Display
           (ssd1306_refresh_gram)
       
       │
       ▼
┌─────────────────────────────────────┐
│   OLED Shows Updated Counter        │
└─────────────────────────────────────┘
```

### Key Concepts

#### 1. Interrupts
- **What:** Hardware interrupts trigger code execution when an event occurs
- **Why:** Allows immediate response to button presses
- **How:** GPIO configured to trigger ISR on falling edge

#### 2. ISRs (Interrupt Service Routines)
- **What:** Functions that run when interrupt occurs
- **Why:** Handle events quickly without polling
- **How:** `IRAM_ATTR` places function in fast memory

#### 3. Queues
- **What:** Data structure for passing messages between tasks
- **Why:** ISRs can't call display functions directly
- **How:** ISR sends event, task receives and processes

#### 4. Tasks
- **What:** Independent execution threads in FreeRTOS
- **Why:** Separate display logic from interrupt handling
- **How:** `xTaskCreate` creates new task

#### 5. I2C Communication
- **What:** Two-wire serial communication protocol
- **Why:** Connects ESP32 to OLED display
- **How:** SCL (clock) and SDA (data) pins

## Hardware Connections

```
ESP32                    OLED Display
─────────────────────────────────────
3.3V ───────────────────► VCC
GND  ───────────────────► GND
GPIO 21 ────────────────► SDA
GPIO 22 ────────────────► SCL

ESP32                    Buttons
─────────────────────────────────────
GPIO 7 ─────────────────► Button 1
GPIO 6 ─────────────────► Button 2
GND  ──────────────────► Button Common
```

**Note:** Buttons should have internal pullup enabled (already in code), so connect button between GPIO and GND.

## Common Issues and Solutions

### Issue 1: Display not showing anything
**Solution:** Check I2C connections (SDA/SCL) and address (0x3C)

### Issue 2: Buttons not working
**Solution:** Check GPIO pins (6 and 7) and ensure buttons connect to GND

### Issue 3: Counter increments/decrements multiple times
**Solution:** Add debouncing (hardware capacitor or software delay)

### Issue 4: Display flickers
**Solution:** Reduce refresh rate or use partial screen updates

## Next Steps

1. **Add debouncing** - Prevent multiple triggers from single press
2. **Add menu system** - Switch between different display modes
3. **Add WiFi** - Connect to network and display status
4. **Add sensors** - Read temperature, humidity, etc.
5. **Add OTA** - Enable over-the-air updates

---

**Questions?** Feel free to ask about any part of the code! 🚀
