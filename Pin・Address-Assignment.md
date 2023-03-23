## I2C Address

| Address | Device                   |
| :------ | :----------------------- |
| 0x0A    | Motor Driver (Atmega328) |
| 0x10    | Camera Master (RP2040)   |
| 0x11    | Terminal  (wio-termianl) |
| 0x21    | Camera 1 (M1n)           |
| 0x22    | Camera 2 (M1n)           |
| 0x23    | Camera 3 (M1n)           |
| 0x24    | Camera 4 (M1n)           |
| 0x27    | I/O EXP (PCF8574)        |
| 0x28    | IMU (BNO055)             |
| 0x29    | ToF (VL6180)             |
| 0x3C    | OLED (SSD1306)           |
| 0x3E    | LCD (ST7032)             |

## RP2040 (main)

| Pin | Port | Mode     | Function    |             |              |
| --: | :--- | :------- | :---------- | :---------- | :----------- |
|   1 | GP0  | UART0_TX | Serial_OUT  | Serial1.TX  | 未使用(1)    |
|   2 | GP1  | UART0_RX | Serial_IN   | Serial1.RX  | 未使用(2)    |
|   4 | GP2  |          | Digital_IN  | SW.Start    |              |
|   5 | GP3  |          | Digital_IN  | SW.Goal     |              |
|   6 | GP4  | I2C0_SDA | I2C0        | SDA         | Wio          |
|   7 | GP5  | I2C0_SCL | I2C0        | SCL         | Wio          |
|   9 | GP6  |          | Digital_IN  |             | 未使用(3)    |
|  10 | GP7  |          | Digital_IN  | SW.IMUset   |              |
|  11 | GP8  | UART1_TX | Serial_OUT  | Serial2.TX  | IMU          |
|  12 | GP9  | UART1_RX | Serial_IN   | Serial2.RX  | IMU          |
|  14 | GP10 | I2C1_SDA | I2C1        | SDA         | MD           |
|  15 | GP11 | I2C1_SCL | I2C1        | SCL         | MD           |
|  16 | GP12 |          | Digital_OUT | Kicker      |              |
|  17 | GP13 |          | Digital_OUT | Dribbler    |              |
|  19 | GP14 |          | Digital_OUT | LED.SWR     | スイッチ LED |
|  20 | GP15 |          | Digital_OUT | LED.SWG     | スイッチ LED |
|  21 | GP16 |          | Digital_IN  | Line1d      |              |
|  22 | GP17 |          | Digital_IN  | Line2d      |              |
|  24 | GP18 |          | Digital_IN  | Line3d      |              |
|  25 | GP19 |          | Digital_IN  | Line4d      |              |
|  26 | GP20 |          | Digital_IN  | Line5d      |              |
|  27 | GP21 |          | Digital_OUT | Line_LED    |              |
|  29 | GP22 |          | Digital_IN  |             | 未使用(4)    |
|  \* | GP25 |          | Digital_OUT | LED_BUILTIN |              |
|  31 | GP26 |          | Digital_IN  |             | 未使用(5)    |
|  32 | GP27 | ADC1     | Analog_IN   | Vbatt       | Battery      |
|  34 | GP28 |          | Digital_IN  | Interrupt   | 割込み       |

### PCF8574

| Port | Mode | Function |             |         |        |
| :--- | :--- | :------- | :---------- | :------ | ------ |
| EX00 | 0    | 拡張     | Digital_IN  | SW.AUX1 | DIP-SW |
| EX01 | 1    | 拡張     | Digital_IN  | SW.AUX2 | DIP-SW |
| EX02 | 2    | 拡張     | Digital_IN  |         | 未使用 |
| EX03 | 3    | 拡張     | Digital_IN  |         | 未使用 |
| EX04 | 4    | 拡張     | Digital_OUT | LED.B   |        |
| EX05 | 5    | 拡張     | Digital_OUT | LED.Y   |        |
| EX06 | 6    | 拡張     | Digital_OUT | LED.G   |        |
| EX07 | 7    | 拡張     | Digital_OUT | LED.R   |        |

## RP2040 (sub)

| Pin | Port |          | Mode        | Function    |              |
| --: | :--- | :------- | :---------- | ----------- | ------------ |
|   1 | GP0  | UART0_TX | Serial_OUT  | Serial1.TX  | 未使用(1)    |
|   2 | GP1  | UART0_RX | Serial_IN   | Serial1.RX  | 未使用(2)    |
|   4 | GP2  |          | Digital_IN  |             | 未使用(3)    |
|   5 | GP3  |          | Digital_IN  |             | 未使用(4)    |
|   6 | GP4  | I2C0_SDA | I2C0        | SDA         | Camera       |
|   7 | GP5  | I2C0_SCL | I2C0        | SCL         | Camera       |
|   9 | GP6  |          | Digital_IN  |             | 未使用       |
|  10 | GP7  |          | Digital_IN  |             | 未使用       |
|  11 | GP8  | UART1_TX | Serial_OUT  | Serial2.TX  | Wio Terminal |
|  12 | GP9  | UART1_RX | Serial_IN   | Serial2.RX  | Wio Terminal |
|  14 | GP10 | I2C1_SDA | I2C1        | SDA         | Pico         |
|  15 | GP11 | I2C1_SCL | I2C1        | SCL         | Pico         |
|  16 | GP12 |          | Digital_IN  |             | 未使用       |
|  17 | GP13 |          | Digital_IN  |             | 未使用       |
|  19 | GP14 |          | Digital_IN  |             | 未使用       |
|  20 | GP15 |          | Digital_IN  |             | 未使用       |
|  21 | GP16 |          | Digital_IN  |             | 未使用       |
|  22 | GP17 |          | Digital_IN  |             | 未使用       |
|  24 | GP18 |          | Digital_IN  |             | 未使用       |
|  25 | GP19 |          | Digital_IN  |             | 未使用       |
|  26 | GP20 |          | Digital_IN  |             | 未使用       |
|  27 | GP21 |          | Digital_IN  |             | 未使用       |
|  29 | GP22 |          | Digital_IN  |             | 未使用       |
|  \* | GP25 |          | Digital_OUT | LED_BUILTIN |              |
|  31 | GP26 |          | Digital_IN  |             | 未使用       |
|  32 | GP27 |          | Digital_IN  |             | 未使用       |
|  34 | GP28 |          | Digital_IN  |             | 未使用       |

## Wio Terminal

| Pin | Port  |           | Mode        | Function |        |
| --: | :---- | :-------- | :---------- | -------- | ------ |
|  27 | BCM0  | I2C0_SDA  | I2C0        | SDA      | 未使用 |
|  28 | BCM1  | I2C0_SCL  | I2C0        | SCL      | 未使用 |
|   3 | BCM2  | I2C1_SDA  | I2C1        | SDA      | Pico   |
|   5 | BCM3  | I2C1_SCL  | I2C1        | SCL      | Pico   |
|   7 | BCM4  |           | Digital_IN  |          | 未使用 |
|  29 | BCM5  |           | Digital_IN  |          | 未使用 |
|  31 | BCM6  |           | Digital_IN  |          | 未使用 |
|  26 | BCM7  |           | Digital_IN  |          | 未使用 |
|  24 | BCM8  | SPI_CS    | Digital_IN  |          | 未使用 |
|  21 | BCM9  | SPI_MISO  | Digital_IN  |          | 未使用 |
|  19 | BCM10 | SPI_MOSI  | Digital_IN  |          | 未使用 |
|  23 | BCM11 | SPI_SCLK  | Digital_IN  |          | 未使用 |
|  32 | BCM12 |           | Digital_IN  |          | 未使用 |
|  33 | BCM13 |           | Digital_IN  |          | 未使用 |
|   8 | BCM14 | TXD       | Digital_OUT | Serial   | Pico   |
|  10 | BCM15 | RXD       | Digital_IN  | Serial   | Pico   |
|  36 | BCM16 |           | Digital_IN  |          | 未使用 |
|  11 | BCM17 |           | Digital_IN  |          | 未使用 |
|  12 | BCM18 | I2S_BCLK  | Digital_IN  |          | 未使用 |
|  35 | BCM19 | I2S_LRCK  | Digital_IN  |          | 未使用 |
|  38 | BCM20 | I2S_SDIN  | Digital_IN  |          | 未使用 |
|  40 | BCM21 | I2S_SDOUT | Digital_IN  |          | 未使用 |
|  15 | BCM22 |           | Digital_IN  |          | 未使用 |
|  16 | BCM23 |           | Digital_IN  |          | 未使用 |
|  18 | BCM24 |           | Digital_IN  |          | 未使用 |
|  22 | BCM25 |           | Digital_IN  |          | 未使用 |
|  37 | BCM26 |           | Digital_IN  |          | 未使用 |
|  13 | BCM27 |           | Digital_IN  |          | 未使用 |

## ATmega328

|  Pin | Port |          | Mode        | Function      |      |
| ---: | :--- | :------- | :---------- | ------------- | ---- |
|  PC0 | A0   |          | Analog_IN   | Line1a/Front  |      |
|  PC1 | A1   |          | Analog_IN   | Line2a/Right  |      |
|  PC2 | A2   |          | Analog_IN   | Line3a/Back   |      |
|  PC3 | A3   |          | Analog_IN   | Line4a/Left   |      |
| ADC6 | A6   |          | Analog_IN   | Line5a/Center |      |
|  PC4 | D18  | I2C0_SDA | I2C0        | SDA           | I2C0 |
|  PC5 | D19  | I2C0_SCL | I2C0        | SCL           | I2C0 |
|  PD0 | D0   |          | Digital_IN  | Line1d/Front  |      |
|  PD1 | D1   |          | Digital_IN  | Line2d/Right  |      |
|  PD2 | D2   |          | Digital_IN  | Line3d/Back   |      |
|  PD3 | D3   |          | Digital_IN  | Line4d/Left   |      |
|  PD4 | D4   |          | Digital_IN  | Line5d/Center |      |
|  PD5 | D5   |          | Digital_IN  | Line6d/Int18  |      |
|  PD6 | D10  |          | Digital_OUT | LED           |      |
