# WiFi and Sensor Integration Plan for OLED Display

## Overview

This plan outlines how to extend the current button counter project to include:
1. WiFi connectivity
2. Sensor integration (temperature, humidity, etc.)
3. Data display on OLED
4. OTA (Over-The-Air) updates

## Current State

**Existing Features:**
- Two-button counter system (GPIO 7 increments, GPIO 6 decrements)
- OLED display using espressif__ssd1306 component
- I2C communication for OLED
- Queue-based button event handling

## Proposed Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                                                      │
│  ┌────────────┐    ┌────────────┐    ┌────────────┐    │
│  │   Sensors   │    │   WiFi      │    │   OLED      │    │
│  │   (ADC)     │    │   (ESP-IDF) │    │ (SSD1306)   │    │
│  │             │    │             │    │             │    │
│  │   ADC1      │────▶│   WiFi STA    │────▶│   I2C         │    │
│  │   ADC2      │    │             │    │             │    │
│  │   ADC3      │    │             │    │             │    │
│  │   ADC4      │    │             │    │             │    │
│  └────────────┘    └────────────┘    └────────────┘    │
│                                                      │
│  ┌────────────┐    ┌────────────┐    ┌────────────┐    │
│  │   Buttons   │    │   Queue     │    │   Display    │    │
│  │   (GPIO)    │    │   (FreeRTOS)│    │   (Task)     │    │
│  │             │    │             │    │             │    │
│  │   GPIO 7     │────▶│   Queue     │────▶│   Display Task │    │
│  │   GPIO 6     │    │             │    │             │    │
│  └────────────┘    └────────────┘    └────────────┘    │
│                                                      │
└─────────────────────────────────────────────────────────────┘
```

## Implementation Steps

### Phase 1: WiFi Integration

**Objective:** Connect to WiFi network and display connection status

**Steps:**
1. Configure WiFi in sdkconfig
2. Add WiFi initialization code
3. Implement WiFi event handler
4. Display WiFi status on OLED
5. Add WiFi connection/disconnection logic

**Components Needed:**
- `esp_wifi` - WiFi driver
- `esp_netif` - Network interface
- `esp_event` - Event handling

### Phase 2: Sensor Integration

**Objective:** Read sensor data and display on OLED

**Steps:**
1. Configure ADC channels
2. Add sensor reading functions
3. Implement sensor data structure
4. Update display with sensor readings
5. Add sensor calibration (optional)

**Sensors to Add:**
- Temperature sensor (DHT11/DHT22)
- Humidity sensor
- Light sensor (LDR/photocell)
- Motion sensor (PIR)
- Air quality sensor

### Phase 3: Data Management

**Objective:** Store and manage sensor data

**Steps:**
1. Create data structure for sensor readings
2. Implement data averaging/filtering
3. Add data logging to serial
4. Implement data storage (optional: NVS/SD card)
5. Add data export functionality

### Phase 4: Enhanced Display

**Objective:** Improve OLED display functionality

**Steps:**
1. Add menu system for display modes
2. Implement scrolling text
3. Add progress bars/graphs
4. Add icons/bitmaps
5. Implement display themes

### Phase 5: OTA Updates

**Objective:** Enable over-the-air firmware updates

**Steps:**
1. Configure OTA in sdkconfig
2. Implement OTA update handler
3. Add version display on OLED
4. Implement update progress indicator
5. Add rollback functionality

## Code Structure

### New Files to Create

```
esp1/
├── main/
│   ├── main.c              # Main application
│   └── CMakeLists.txt
├── components/
│   └── wifi_manager/      # WiFi management component
│       ├── CMakeLists.txt
│       ├── wifi_manager.c
│       └── include/wifi_manager.h
└── components/
    └── sensor_manager/     # Sensor management component
        ├── CMakeLists.txt
        ├── sensor_manager.c
        └── include/sensor_manager.h
```

### Main Application Structure

```c
// Main components
- WiFi manager
- Sensor manager
- Display manager
- Button handler
- OTA manager
- Data logger
```

## WiFi Integration Details

### Configuration

```c
// WiFi configuration
#define WIFI_SSID "YOUR_SSID"
#define WIFI_PASSWORD "YOUR_PASSWORD"
#define WIFI_MAXIMUM_RETRY 5

// WiFi event handler
static void wifi_event_handler(void* arg, esp_event_base_t event_base,
                                int32_t event_id, void* event_data)
{
    switch (event_base) {
        case WIFI_EVENT_STA_START:
            ESP_LOGI(TAG, "WiFi connecting...");
            break;
        case WIFI_EVENT_STA_CONNECTED:
            ESP_LOGI(TAG, "WiFi connected");
            update_display_wifi_status(true);
            break;
        case WIFI_EVENT_STA_DISCONNECTED:
            ESP_LOGI(TAG, "WiFi disconnected");
            update_display_wifi_status(false);
            break;
        case WIFI_EVENT_STA_GOT_IP:
            ESP_LOGI(TAG, "WiFi got IP");
            break;
    }
}
```

### Sensor Integration Details

```c
// Sensor data structure
typedef struct {
    float temperature;
    float humidity;
    float light_level;
    uint32_t timestamp;
} sensor_data_t;

// Sensor reading function
static sensor_data_t read_sensors(void)
{
    sensor_data_t data;
    
    // Read temperature from ADC
    data.temperature = read_temperature_adc();
    
    // Read humidity from DHT22 (I2C)
    data.humidity = read_humidity_dht22();
    
    // Read light from ADC
    data.light_level = read_light_adc();
    
    // Get timestamp
    data.timestamp = esp_timer_get_time();
    
    return data;
}
```

### Enhanced Display Functions

```c
// Display modes
typedef enum {
    DISPLAY_MODE_COUNTER,
    DISPLAY_MODE_SENSORS,
    DISPLAY_MODE_WIFI,
    DISPLAY_MODE_MENU
} display_mode_t;

// Menu system
static void display_menu(void)
{
    // Display menu options
    ssd1306_clear_screen(display, 0x00);
    ssd1306_draw_string(display, 0, 0, (uint8_t *)"1. COUNTER", 16, 1);
    ssd1306_draw_string(display, 0, 10, (uint8_t *)"2. SENSORS", 16, 1);
    ssd1306_draw_string(display, 0, 20, (uint8_t *)"3. WIFI", 16, 1);
    ssd1306_draw_string(display, 0, 30, (uint8_t *)"4. MENU", 16, 1);
    ssd1306_refresh_gram(display);
}

// Progress bar
static void draw_progress_bar(int x, int y, int width, int percentage)
{
    int filled_width = (width * percentage) / 100;
    
    // Draw bar outline
    ssd1306_draw_line(display, x, y, x + width, y);
    ssd1306_draw_line(display, x, y + 2, x + width, y + 2);
    
    // Fill bar
    ssd1306_fill_rectangle(display, x + 1, y + 1, filled_width - 2, 1);
}
```

## Component Dependencies

### CMakeLists.txt Updates

```cmake
idf_component_register(SRCS "main.c"
                    INCLUDE_DIRS "."
                    REQUIRES driver
                    esp_wifi
                    esp_netif
                    esp_event
                    driver/i2c
                    driver/gpio
                    driver/adc
                    ssd1306)
```

### sdkconfig Updates

```
# WiFi Configuration
CONFIG_ESP_WIFI_STA=y
CONFIG_ESP_WIFI_SCAN=y
CONFIG_ESP_WIFI_SSID="YOUR_SSID"
CONFIG_ESP_WIFI_PASSWORD="YOUR_PASSWORD"

# OTA Configuration
CONFIG_APP_UPDATE=y
CONFIG_APP_OTA_UPDATE=y
CONFIG_APP_OTA_ROLLBACK=y

# Sensor Configuration
CONFIG_ADC_ONESHOT=y
CONFIG_ADC_CALIBRATE=y
```

## Testing Plan

### Unit Tests

1. **WiFi Connection Test**
   - Test connection to known network
   - Test reconnection logic
   - Test error handling

2. **Sensor Reading Test**
   - Test ADC readings
   - Test I2C sensor communication
   - Test data validation

3. **Display Test**
   - Test all display modes
   - Test menu navigation
   - Test scrolling text

4. **Integration Test**
   - Test WiFi + sensors together
   - Test button + display + sensors
   - Test OTA update flow

### Integration Checklist

- [ ] WiFi connects to network
- [ ] WiFi status displays correctly
- [ ] Sensors read successfully
- [ ] Sensor data displays on OLED
- [ ] Buttons increment/decrement counter
- [ ] Menu system works
- [ ] OTA updates successfully
- [ ] Data logging works
- [ ] All components work together

## Next Steps

1. **Review Plan** - Confirm all requirements
2. **Create Components** - Implement WiFi and sensor managers
3. **Update Main** - Integrate new components
4. **Test** - Verify all functionality
5. **Document** - Add code comments and README
6. **Deploy** - Flash to hardware and test

## Estimated Complexity

| Component | Complexity |
|-----------|------------|
| WiFi Integration | Medium |
| Sensor Integration | Medium |
| Enhanced Display | Medium |
| OTA Updates | High |
| Data Management | Medium |
| Menu System | Low |

## Questions for User

1. **WiFi Network:** What network do you want to connect to?
   - Home WiFi
   - Mobile hotspot
   - Enterprise network
   - No WiFi (local mode only)

2. **Sensors:** What sensors do you want to add?
   - Temperature (DHT11/DHT22)
   - Humidity
   - Light (LDR)
   - Motion (PIR)
   - Air quality
   - Pressure (BMP280)

3. **Display Features:** What display features do you want?
   - Menu system
   - Scrolling text
   - Progress bars
   - Icons/bitmaps
   - Multiple pages

4. **Data Storage:** How do you want to store data?
   - In memory only
   - NVS (Non-Volatile Storage)
   - SD card
   - Send to cloud (MQTT/HTTP)

5. **OTA:** Do you need OTA updates?
   - Yes, enable OTA
   - No, local updates only

---

**Ready to proceed with implementation when you confirm requirements!** 🚀
