# IoT and C Programming Learning Guide

## Table of Contents
1. [Introduction to IoT](#introduction-to-iot)
2. [C Programming Fundamentals](#c-programming-fundamentals)
3. [ESP32 and ESP-IDF](#esp32-and-esp-idf)
4. [Practical Learning Path](#practical-learning-path)
5. [Hands-On Exercises](#hands-on-exercises)
6. [Resources](#resources)

---

## Introduction to IoT

### What is IoT?

**IoT (Internet of Things)** refers to the network of physical objects—"things"—that are embedded with sensors, software, and other technologies for the purpose of connecting and exchanging data with other devices and systems over the internet.

### Key IoT Concepts

| Concept | Description |
|---------|-------------|
| **Sensors** | Devices that detect and measure physical properties (temperature, humidity, motion, etc.) |
| **Actuators** | Devices that perform actions based on signals (motors, LEDs, relays) |
| **Microcontrollers** | Small computers that control sensors and actuators (like ESP32) |
| **Connectivity** | Methods to communicate (WiFi, Bluetooth, LoRa, MQTT, HTTP) |
| **Cloud Services** | Platforms to store, process, and visualize IoT data |
| **Edge Computing** | Processing data locally on the device before sending to cloud |

### IoT Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Sensors   │────▶│   ESP32     │────▶│   Cloud     │────▶│   User      │
│  & Devices  │     │ (Edge Node) │     │  Platform   │     │  Interface  │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
       ▲                   │                   ▲
       │                   │                   │
       └───────────────────┴───────────────────┘
                    Feedback Loop
```

### Common IoT Protocols

| Protocol | Use Case | Characteristics |
|----------|----------|-----------------|
| **MQTT** | Machine-to-machine communication | Lightweight, publish/subscribe |
| **HTTP/HTTPS** | Web services | RESTful APIs, widely supported |
| **CoAP** | Constrained devices | UDP-based, similar to HTTP |
| **WebSocket** | Real-time communication | Full-duplex, low latency |
| **BLE** | Short-range communication | Low power, mobile-friendly |

---

## C Programming Fundamentals

### Why C for IoT?

C is the primary language for embedded systems and IoT because:
- **Efficiency**: Direct hardware access and minimal overhead
- **Portability**: Runs on virtually all microcontrollers
- **Control**: Precise memory and resource management
- **Industry Standard**: Most IoT frameworks use C

### Basic C Concepts

#### 1. Variables and Data Types

```c
// Integer types
int counter = 0;           // 32-bit signed integer
uint8_t pin = 2;           // 8-bit unsigned integer (0-255)
uint16_t value = 1000;     // 16-bit unsigned integer (0-65535)

// Floating point
float temperature = 23.5;  // 32-bit floating point
double precise = 3.14159;  // 64-bit floating point

// Characters and strings
char status = 'A';         // Single character
char message[] = "Hello";  // String (array of characters)
```

#### 2. Control Structures

```c
// If-else statement
if (temperature > 30) {
    ESP_LOGI("TEMP", "High temperature!");
} else if (temperature < 10) {
    ESP_LOGI("TEMP", "Low temperature!");
} else {
    ESP_LOGI("TEMP", "Normal temperature");
}

// For loop
for (int i = 0; i < 10; i++) {
    ESP_LOGI("LOOP", "Iteration %d", i);
}

// While loop
while (1) {
    // Infinite loop - common in embedded systems
    vTaskDelay(1000 / portTICK_PERIOD_MS);
}
```

#### 3. Functions

```c
// Function declaration
int add_numbers(int a, int b);

// Function definition
int add_numbers(int a, int b) {
    return a + b;
}

// Function with pointer parameter
void update_value(int *value) {
    *value = *value + 1;
}

// Using the function
int result = add_numbers(5, 3);  // result = 8
int counter = 10;
update_value(&counter);          // counter = 11
```

#### 4. Arrays and Pointers

```c
// Array declaration
int readings[5] = {10, 20, 30, 40, 50};

// Accessing array elements
int first = readings[0];    // 10
int last = readings[4];     // 50

// Pointer basics
int number = 42;
int *ptr = &number;         // ptr points to number
*ptr = 100;                 // number is now 100

// Array as pointer
int *array_ptr = readings;  // Points to first element
array_ptr[2] = 99;          // readings[2] = 99
```

#### 5. Structures

```c
// Define a structure
typedef struct {
    float temperature;
    float humidity;
    uint32_t timestamp;
} SensorData;

// Use structure
SensorData data;
data.temperature = 25.5;
data.humidity = 60.0;
data.timestamp = 1234567890;

// Pointer to structure
SensorData *data_ptr = &data;
data_ptr->temperature = 26.0;  // Access via pointer
```

#### 6. Memory Management

```c
// Stack allocation (automatic)
int stack_var = 10;  // Automatically freed when out of scope

// Heap allocation (manual)
int *heap_var = (int *)malloc(sizeof(int));
if (heap_var != NULL) {
    *heap_var = 20;
    free(heap_var);  // Must free manually
}

// Common in embedded: static allocation
static int persistent_var = 0;  // Retains value between calls
```

---

## ESP32 and ESP-IDF

### What is ESP32?

The **ESP32** is a low-cost, low-power system on a chip (SoC) with Wi-Fi and dual-mode Bluetooth capabilities.

**Key Features:**
- Dual-core Xtensa LX6 processor (240 MHz)
- 520 KB SRAM
- Integrated Wi-Fi (802.11 b/g/n)
- Bluetooth Classic and BLE
- Rich peripheral set (GPIO, ADC, DAC, I2C, SPI, etc.)

### What is ESP-IDF?

**ESP-IDF (Espressif IoT Development Framework)** is the official development framework for ESP32 chips.

**Components:**
- **FreeRTOS**: Real-time operating system
- **HAL (Hardware Abstraction Layer)**: Hardware drivers
- **TCP/IP Stack**: Network communication
- **Wi-Fi & Bluetooth**: Wireless connectivity
- **Logging System**: Debugging and monitoring

### ESP-IDF Project Structure

```
esp_project/
├── CMakeLists.txt          # Root build configuration
├── sdkconfig               # Project configuration
├── main/
│   ├── CMakeLists.txt      # Main component
│   ├── main.c              # Application code
│   └── include/            # Header files
├── components/             # Custom components
│   └── my_component/
│       ├── CMakeLists.txt
│       └── my_component.c
└── build/                  # Build artifacts
```

### Common ESP-IDF APIs

#### GPIO (General Purpose I/O)

```c
#include "driver/gpio.h"

// Configure GPIO pin
gpio_config_t io_conf = {
    .pin_bit_mask = (1ULL << GPIO_NUM_2),
    .mode = GPIO_MODE_OUTPUT,
    .pull_up_en = GPIO_PULLUP_DISABLE,
    .pull_down_en = GPIO_PULLDOWN_DISABLE,
    .intr_type = GPIO_INTR_DISABLE
};
gpio_config(&io_conf);

// Set GPIO level
gpio_set_level(GPIO_NUM_2, 1);  // High
gpio_set_level(GPIO_NUM_2, 0);  // Low
```

#### ADC (Analog-to-Digital Converter)

```c
#include "driver/adc.h"

// Configure ADC
adc1_config_width(ADC_WIDTH_BIT_12);
adc1_config_channel_atten(ADC1_CHANNEL_0, ADC_ATTEN_DB_11);

// Read ADC value
int adc_value = adc1_get_raw(ADC1_CHANNEL_0);
float voltage = adc_value * (3.3 / 4095.0);  // Convert to volts
```

#### I2C (Inter-Integrated Circuit)

```c
#include "driver/i2c.h"

// Initialize I2C
i2c_config_t conf = {
    .mode = I2C_MODE_MASTER,
    .sda_io_num = GPIO_NUM_21,
    .scl_io_num = GPIO_NUM_22,
    .sda_pullup_en = GPIO_PULLUP_ENABLE,
    .scl_pullup_en = GPIO_PULLUP_ENABLE,
    .master.clk_speed = 100000
};
i2c_param_config(I2C_NUM_0, &conf);
i2c_driver_install(I2C_NUM_0, conf.mode, 0, 0, 0);

// Write to I2C device
uint8_t data[] = {0x00, 0x01};
i2c_master_write_to_device(I2C_NUM_0, 0x48, data, 2, 1000 / portTICK_PERIOD_MS);
```

#### WiFi

```c
#include "esp_wifi.h"
#include "esp_event.h"

// WiFi configuration
wifi_config_t wifi_config = {
    .sta = {
        .ssid = "Your_SSID",
        .password = "Your_Password",
    },
};

// Initialize WiFi
esp_netif_init();
esp_event_loop_create_default();
esp_netif_create_default_wifi_sta();
esp_wifi_init(&cfg);
esp_wifi_set_mode(WIFI_MODE_STA);
esp_wifi_set_config(WIFI_IF_STA, &wifi_config);
esp_wifi_start();
esp_wifi_connect();
```

---

## Practical Learning Path

### Phase 1: C Fundamentals (Week 1-2)

**Goals:**
- Understand basic C syntax
- Learn variables, loops, and functions
- Practice with simple programs

**Exercises:**
1. Write a program that calculates the sum of numbers 1-100
2. Create a function to convert Celsius to Fahrenheit
3. Implement a simple state machine using switch-case
4. Practice with arrays and pointers

### Phase 2: ESP32 Basics (Week 3-4)

**Goals:**
- Understand ESP32 architecture
- Learn ESP-IDF project structure
- Master GPIO and basic peripherals

**Exercises:**
1. Blink an LED using GPIO
2. Read a button input
3. Use PWM to control LED brightness
4. Read analog values from a potentiometer

### Phase 3: Sensors and Communication (Week 5-6)

**Goals:**
- Interface with common sensors
- Learn I2C and SPI protocols
- Implement sensor data reading

**Exercises:**
1. Read temperature from DHT11/DHT22 sensor
2. Interface with I2C sensor (e.g., BMP280)
3. Read data from SPI sensor
4. Log sensor data to serial monitor

### Phase 4: Connectivity (Week 7-8)

**Goals:**
- Connect to WiFi network
- Implement HTTP client/server
- Learn MQTT protocol

**Exercises:**
1. Connect ESP32 to WiFi
2. Make HTTP GET request to an API
3. Create a simple web server
4. Publish sensor data via MQTT

### Phase 5: IoT Integration (Week 9-10)

**Goals:**
- Build complete IoT system
- Integrate with cloud platforms
- Implement data visualization

**Exercises:**
1. Send sensor data to ThingSpeak
2. Integrate with AWS IoT Core
3. Create a dashboard for data visualization
4. Implement OTA (Over-The-Air) updates

---

## Hands-On Exercises

### Exercise 1: LED Blinker

**Objective:** Blink an LED every second

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"

#define LED_PIN GPIO_NUM_2

void app_main(void)
{
    // Configure GPIO
    gpio_config_t io_conf = {
        .pin_bit_mask = (1ULL << LED_PIN),
        .mode = GPIO_MODE_OUTPUT,
        .pull_up_en = GPIO_PULLUP_DISABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_DISABLE
    };
    gpio_config(&io_conf);

    // Blink LED
    while (1) {
        gpio_set_level(LED_PIN, 1);
        vTaskDelay(1000 / portTICK_PERIOD_MS);
        gpio_set_level(LED_PIN, 0);
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}
```

### Exercise 2: Button Counter

**Objective:** Count button presses and display on serial

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"
#include "esp_log.h"

#define BUTTON_PIN GPIO_NUM_0
#define TAG "BUTTON"

void app_main(void)
{
    int counter = 0;
    int last_state = 1;

    // Configure button GPIO
    gpio_config_t io_conf = {
        .pin_bit_mask = (1ULL << BUTTON_PIN),
        .mode = GPIO_MODE_INPUT,
        .pull_up_en = GPIO_PULLUP_ENABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_DISABLE
    };
    gpio_config(&io_conf);

    ESP_LOGI(TAG, "Button counter started. Press button to count.");

    while (1) {
        int current_state = gpio_get_level(BUTTON_PIN);
        
        // Detect falling edge (button press)
        if (last_state == 1 && current_state == 0) {
            counter++;
            ESP_LOGI(TAG, "Button pressed! Count: %d", counter);
        }
        
        last_state = current_state;
        vTaskDelay(50 / portTICK_PERIOD_MS);  // Debounce delay
    }
}
```

### Exercise 3: Temperature Monitor

**Objective:** Read temperature and log periodically

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/adc.h"
#include "esp_log.h"

#define TAG "TEMP"
#define ADC_CHANNEL ADC1_CHANNEL_0
#define ADC_ATTEN ADC_ATTEN_DB_11

float read_temperature(void)
{
    // Read ADC value
    int adc_raw = adc1_get_raw(ADC_CHANNEL);
    
    // Convert to voltage (assuming 3.3V reference)
    float voltage = adc_raw * (3.3 / 4095.0);
    
    // Convert to temperature (example: TMP36 sensor)
    // TMP36: 10mV per degree, 500mV offset at 0°C
    float temperature = (voltage - 0.5) * 100.0;
    
    return temperature;
}

void app_main(void)
{
    // Configure ADC
    adc1_config_width(ADC_WIDTH_BIT_12);
    adc1_config_channel_atten(ADC_CHANNEL, ADC_ATTEN);

    ESP_LOGI(TAG, "Temperature monitor started");

    while (1) {
        float temp = read_temperature();
        ESP_LOGI(TAG, "Temperature: %.2f°C", temp);
        vTaskDelay(5000 / portTICK_PERIOD_MS);  // Read every 5 seconds
    }
}
```

### Exercise 4: WiFi Connection

**Objective:** Connect to WiFi network

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/event_groups.h"
#include "esp_wifi.h"
#include "esp_event.h"
#include "esp_log.h"
#include "nvs_flash.h"

#define TAG "WIFI"
#define WIFI_SSID "Your_SSID"
#define WIFI_PASS "Your_Password"

static EventGroupHandle_t s_wifi_event_group;
static int s_retry_num = 0;

static void wifi_event_handler(void* arg, esp_event_base_t event_base,
                                int32_t event_id, void* event_data)
{
    if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_START) {
        esp_wifi_connect();
    } else if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_DISCONNECTED) {
        if (s_retry_num < 5) {
            esp_wifi_connect();
            s_retry_num++;
            ESP_LOGI(TAG, "Retry connecting to AP");
        }
    } else if (event_base == IP_EVENT && event_id == IP_EVENT_STA_GOT_IP) {
        ip_event_got_ip_t* event = (ip_event_got_ip_t*) event_data;
        ESP_LOGI(TAG, "Got IP:" IPSTR, IP2STR(&event->ip_info.ip));
        s_retry_num = 0;
    }
}

void wifi_init(void)
{
    s_wifi_event_group = xEventGroupCreate();

    ESP_ERROR_CHECK(nvs_flash_init());
    ESP_ERROR_CHECK(esp_netif_init());
    ESP_ERROR_CHECK(esp_event_loop_create_default());
    esp_netif_create_default_wifi_sta();

    wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
    ESP_ERROR_CHECK(esp_wifi_init(&cfg));

    esp_event_handler_instance_t instance_any_id;
    esp_event_handler_instance_t instance_got_ip;
    ESP_ERROR_CHECK(esp_event_handler_instance_register(WIFI_EVENT,
                                                        ESP_EVENT_ANY_ID,
                                                        &wifi_event_handler,
                                                        NULL,
                                                        &instance_any_id));
    ESP_ERROR_CHECK(esp_event_handler_instance_register(IP_EVENT,
                                                        IP_EVENT_STA_GOT_IP,
                                                        &wifi_event_handler,
                                                        NULL,
                                                        &instance_got_ip));

    wifi_config_t wifi_config = {
        .sta = {
            .ssid = WIFI_SSID,
            .password = WIFI_PASS,
        },
    };
    ESP_ERROR_CHECK(esp_wifi_set_mode(WIFI_MODE_STA));
    ESP_ERROR_CHECK(esp_wifi_set_config(WIFI_IF_STA, &wifi_config));
    ESP_ERROR_CHECK(esp_wifi_start());
}

void app_main(void)
{
    ESP_LOGI(TAG, "WiFi connection example");
    wifi_init();
}
```

---

## Resources

### Official Documentation
- **ESP-IDF Programming Guide**: https://docs.espressif.com/projects/esp-idf/
- **ESP32 Datasheet**: https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf
- **FreeRTOS Documentation**: https://www.freertos.org/Documentation/

### Learning Platforms
- **Espressif Academy**: https://www.espressif.com/zh-hans/academy
- **ESP32 Learning Path**: https://randomnerdtutorials.com/esp32-tutorials/
- **Embedded Systems Course**: https://www.coursera.org/learn/embedded-systems

### Books
- "Programming Embedded Systems" by Michael Barr
- "Making Embedded Systems" by Elecia White
- "The C Programming Language" by Kernighan & Ritchie

### Online Communities
- **ESP32 Forum**: https://www.esp32.com/
- **Stack Overflow**: https://stackoverflow.com/questions/tagged/esp32
- **GitHub**: https://github.com/espressif/esp-idf

### Tools
- **VS Code**: Recommended IDE with ESP-IDF extension
- **PlatformIO**: Alternative development environment
- **ESP-IDF Monitor**: Serial monitor tool
- **Logic Analyzer**: For debugging protocols

---

## Next Steps

1. **Start Simple**: Begin with basic C programs
2. **Build Gradually**: Add complexity as you learn
3. **Experiment**: Try different sensors and protocols
4. **Document**: Keep notes on what you learn
5. **Join Community**: Ask questions and share projects

---

## Quick Reference

### Common ESP-IDF Functions

| Function | Purpose |
|----------|---------|
| `ESP_LOGI(TAG, "message")` | Log info message |
| `vTaskDelay(ms / portTICK_PERIOD_MS)` | Delay in milliseconds |
| `gpio_set_level(pin, level)` | Set GPIO output |
| `gpio_get_level(pin)` | Read GPIO input |
| `adc1_get_raw(channel)` | Read ADC value |
| `xTaskCreate(task, name, stack, param, priority, handle)` | Create FreeRTOS task |

### Build Commands

```bash
# Configure project
idf.py menuconfig

# Build project
idf.py build

# Flash to device
idf.py -p /dev/ttyUSB0 flash

# Monitor output
idf.py -p /dev/ttyUSB0 monitor

# Flash and monitor
idf.py -p /dev/ttyUSB0 flash monitor

# Clean build
idf.py fullclean
```

---

**Happy Learning!** 🚀
