# Button Counter with OLED Display - Fixed Version

## Build Errors and Solutions

The original example had build errors. Here are the fixes:

### Error 1: xTaskCreate has too many arguments

**Problem:** Different FreeRTOS versions have different `xTaskCreate` signatures.

**Solution:** Use the correct signature for your ESP-IDF version.

### Error 2: ssd1306_create is deprecated

**Problem:** The espressif__ssd1306 component is marked as deprecated.

**Solution:** This is just a warning and won't prevent compilation. You can ignore it or use the newer ESP-IDF LCD driver.

### Error 3: No install step for 'bootloader'

**Problem:** Build system configuration issue.

**Solution:** Clean build and rebuild.

## Fixed Code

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
    
    // Create display task - Try different xTaskCreate signatures
    // Option 1: Minimal parameters
    xTaskCreate(display_task, "display_task", 4096, NULL, 1, NULL);
    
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

## Alternative xTaskCreate Signatures

If the above still doesn't work, try these alternatives:

### Option 1: Minimal Parameters
```c
xTaskCreate(display_task, "display_task", 4096, NULL, 1, NULL);
```

### Option 2: With Priority
```c
xTaskCreate(display_task, "display_task", 4096, NULL, 1, NULL, 1);
```

### Option 3: With Stack and Priority
```c
xTaskCreate(display_task, "display_task", 4096, NULL, 1, NULL, 1, NULL);
```

### Option 4: Full Parameters (if needed)
```c
xTaskCreate(
    display_task,           // Task function
    "display_task",          // Task name
    4096,                   // Stack size
    NULL,                    // Parameters
    1,                       // Priority
    NULL,                    // Task handle
    1,                       // Core ID (0 or 1)
    NULL                     // Tag
);
```

## Clean Build

```bash
# Clean build artifacts
idf.py fullclean

# Rebuild
idf.py build
```

## Troubleshooting

### If xTaskCreate Still Fails

Check your FreeRTOS version:
```bash
# Check FreeRTOS version in your ESP-IDF
grep "FREERTOS_VERSION" $IDF_PATH/components/freertos/FreeRTOS-Kernel/portable/esp32/include/FreeRTOSConfig.h
```

### If Build Still Fails

1. Check CMakeLists.txt:
```cmake
idf_component_register(SRCS "main.c"
                    INCLUDE_DIRS "."
                    REQUIRES driver)
```

2. Check sdkconfig for I2C:
```bash
grep "CONFIG_I2C_ENABLE" sdkconfig
```

3. Verify component is installed:
```bash
ls managed_components/espressif__ssd1306/
```

---

**Happy Coding!** 🚀
