# 多功能桌面终端小帮手

## 项目结构

```
.
├── ruoyi-vue-pro/      # 后端 —— 芋道 (RuoYi-Vue-Pro) Spring Boot
├── frontend/           # 前端 —— Tauri 2 + Vue 3 + Vite + Element Plus
└── esp32/              # 固件 —— ESP32-S3 ESP-IDF v6.0
```

## 技术栈

| 层次 | 技术 |
|------|------|
| 前端 | Tauri 2 / Vue 3 / Vite / Element Plus / Pinia / Vue Router |
| 后端 | 芋道 (RuoYi-Vue-Pro) / Spring Boot / PostgreSQL / TimescaleDB / Redis |
| 固件 | ESP-IDF v6.0 / FreeRTOS / MQTT / cJSON |
| 通信 | HTTP REST / WebSocket / MQTT |

## 硬件清单

- ESP32-S3 DevKitC N8R2/N16R8
- INMP441 全向麦克风（I2S）
- SSD1306 0.96" OLED（SPI）
- 震动马达模块
- 全彩 RGB LED 模块
- 光敏电阻传感器（ADC）
- HC-SR501 人体红外传感器
- 3 位独立按键模块

## 快速开始

### 后端

```bash
cd ruoyi-vue-pro
# 配置数据库后
mvn spring-boot:run -pl yudao-server
```

### 前端

```bash
cd frontend
npm install
npm run tauri dev          # 桌面端开发
npm run dev                # 纯 Web 开发
```

### ESP32 固件

```bash
source ~/.espressif/v6.0/esp-idf/export.sh
cd esp32
idf.py menuconfig           # 配置 WiFi / MQTT
idf.py -p /dev/ttyUSB0 flash monitor
```

## 配置说明

### 固件配置（menuconfig）

- `Desktop Assistant Terminal Configuration > WiFi SSID/Password`
- `Desktop Assistant Terminal Configuration > MQTT Broker URL`

### 前端配置

- 开发时后端代理：`vite.config.ts` → `proxy['/api'].target`
- 运行时：`设置页面` → 修改服务器地址

## 接线说明

接线定义来源：[esp32/main/utils/config.h](esp32/main/utils/config.h)。
下表「模块引脚」为各模块板上的丝印，「ESP32-S3」为开发板上的 GPIO 编号。
电源统一用 **3.3V**（不要接 5V，S3 的 IO 为 3.3V 电平），GND 共地。

### OLED SSD1306（SPI，带 GT 中文字库）

本款 OLED 集成了 GT 字库芯片，与显示屏**共用同一条 SPI 总线**（共用 CLK/MOSI），但各自独立的 CS；字库数据从 MISO 读回。

| 模块引脚 | ESP32-S3 | 说明 |
|----------|----------|------|
| VCC      | 3.3V     | 电源 |
| GND      | GND      | 地   |
| D0 / SCL / CLK | GPIO 12 | SPI 时钟 |
| D1 / SDA / MOSI | GPIO 11 | SPI 数据（主→从）|
| RES / RST | GPIO 14 | 复位 |
| DC        | GPIO 13 | 数据/命令选择 |
| CS        | GPIO 10 | 屏幕片选 |
| FS / CS2  | GPIO 9  | 字库芯片片选（GT_PIN_CS）|
| MISO / FS0 | GPIO 2 | 字库数据回读（GT_PIN_MISO）|

### INMP441 麦克风（I2S）

| 模块引脚 | ESP32-S3 | 说明 |
|----------|----------|------|
| VDD | 3.3V | 电源 |
| GND | GND  | 地   |
| L/R | GND  | 选左声道（接地）|
| WS  | GPIO 5 | 字时钟 |
| SCK | GPIO 6 | 位时钟 |
| SD  | GPIO 4 | 数据输出 |

### 震动马达模块

| 模块引脚 | ESP32-S3 |
|----------|----------|
| VCC | 3.3V |
| GND | GND  |
| IN / SIG | GPIO 7（高电平触发）|

### 全彩 RGB LED 模块（共阴，3 路 PWM）

| 模块引脚 | ESP32-S3 |
|----------|----------|
| R   | GPIO 38 |
| G   | GPIO 39 |
| B   | GPIO 40 |
| GND / - | GND |

### 光敏电阻传感器（ADC）

| 模块引脚 | ESP32-S3 | 说明 |
|----------|----------|------|
| VCC | 3.3V | 电源 |
| GND | GND  | 地   |
| AO  | GPIO 1 | 模拟输出（ADC1_CH0）|

### HC-SR501 人体红外传感器

> SR501 多为 5V 供电；其 OUT 输出为 3.3V 高电平，可直接接 S3 的 IO。若用 3.3V 供电请确认模块支持。

| 模块引脚 | ESP32-S3 |
|----------|----------|
| VCC | 5V（或 3.3V，视模块而定）|
| GND | GND  |
| OUT | GPIO 8 |

### 独立按键（4 个，低电平触发）

按键一端接 GPIO，另一端接 GND；固件内部已开启上拉，按下读到低电平。

| 按键 | ESP32-S3 |
|------|----------|
| A | GPIO 0 |
| B | GPIO 3 |
| C | GPIO 46 |
| D | GPIO 15 |

### DHT11/20 温湿度传感器（暂未接线）

DATA / S / OUT	GPIO 16

> ⚠️ 引脚使用注意（ESP32-S3）：
> - GPIO 0 同时是 BOOT 键，按键 A 复用它时上电瞬间请勿长按，以免误入下载模式。
> - GPIO 19/20 为 USB（D-/D+），GPIO 26-32 接内部 PSRAM/Flash，均不要占用。
> - 所有外设公用同一组 3.3V 与 GND，面包板上先把电源轨连好再接各模块。