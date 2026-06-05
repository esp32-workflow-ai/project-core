# 基于 ESP32 的智能健康提醒终端系统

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
| 后端 | 芋道 (RuoYi-Vue-Pro) / Spring Boot / MySQL / Redis |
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
- `Smart Health Terminal Configuration > WiFi SSID/Password`
- `Smart Health Terminal Configuration > MQTT Broker URL`

### 前端配置
- 开发时后端代理：`vite.config.ts` → `proxy['/api'].target`
- 运行时：`设置页面` → 修改服务器地址

## 引脚对照表

| 外设 | 引脚 |
|------|------|
| OLED MOSI | GPIO 11 |
| OLED CLK  | GPIO 12 |
| OLED CS   | GPIO 10 |
| OLED DC   | GPIO 13 |
| OLED RST  | GPIO 14 |
| MIC WS    | GPIO 5  |
| MIC SCK   | GPIO 6  |
| MIC SD    | GPIO 4  |
| 震动马达  | GPIO 7  |
| RGB R     | GPIO 38 |
| RGB G     | GPIO 39 |
| RGB B     | GPIO 40 |
| 光敏 ADC  | GPIO 1  |
| PIR       | GPIO 8  |
| 按键 A    | GPIO 0  |
| 按键 B    | GPIO 3  |
| 按键 C    | GPIO 46 |
