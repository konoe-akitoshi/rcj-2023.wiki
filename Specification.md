## システム概要図

TODO

## RP2040 (sub)

### M1n との通信

- 送信方式: I2C (master), Wire
- データ型: `uint8_t`

| request id | 内容                         |      回数 | Return                                                             |
| ---------: | :--------------------------- | --------: | :----------------------------------------------------------------- |
|          1 | ホワイトバランス自動調整開始 |     min 3 | 終了 → 1 → (r, g, b) / 途中 → 2                                    |
|          2 | 画像要求                     | 320×240×2 | 画像の (`count%320`, `count/320`)ピクセルの RGB565(上位 8→ 下位 8) |
|        100 | ボール座標 x 要求            |         2 | min(200, x) → min(200, x - 200)                                      |
|        101 | ボール座標 y 要求            |         2 | min(200, y) → min(200, y - 200)                                      |
|        102 | ゴール黄座標 x 要求          |         2 | min(200, x) → min(200, x - 200)                                      |
|        103 | ゴール黄座標 y 要求          |         2 | min(200, y) → min(200, y - 200)                                      |
|        104 | ゴール黄座標 w 要求          |         2 | min(200, w) → min(200, w - 200)                                      |
|        105 | ゴール青座標 x 要求          |         2 | min(200, x) → min(200, x - 200)                                      |
|        106 | ゴール青座標 y 要求          |         2 | min(200, y) → min(200, y - 200)                                      |
|        107 | ゴール青座標 w 要求          |         2 | min(200, w) → min(200, w - 200)                                      |

### PR2040 (main) との通信

- 送信方式: I2C (slave), Wire1 (0x10)
- データ型: `uint8_t[16]`

| index |     Orange Ball     | index |     Yellow Goal     | index |      Blue Goal      |
| ----: | :-----------------: | ----: | :-----------------: | ----: | :-----------------: |
|     0 | x 座標上位 8 ビット |     4 | x 座標上位 8 ビット |    10 | x 座標上位 8 ビット |
|     1 | x 座標下位 8 ビット |     5 | x 座標下位 8 ビット |    11 | x 座標下位 8 ビット |
|     2 | y 座標上位 8 ビット |     6 | y 座標上位 8 ビット |    12 | y 座標上位 8 ビット |
|     3 | y 座標下位 8 ビット |     7 | y 座標下位 8 ビット |    13 | y 座標下位 8 ビット |
|     - |          -          |     8 | w 座標上位 8 ビット |    14 | w 座標上位 8 ビット |
|     - |          -          |     9 | w 座標下位 8 ビット |    15 | w 座標下位 8 ビット |

## VL6180X

赤外線近接距離センサモジュール

## XBee

2 つのロボット間で、自身とボールの距離を送受信し、attacker と keeper の役割を判定するのに利用される。

- 送信方式: ??, Serial1(9600)
- データ型: int

## M1n(Cam)

- [デバイスが正しく選択されているか確認してください。 Maix Bit 2.0（M1n モジュールを含む）の場合、Maix Bit ( with Mic ) が選択されている必要があります。](<https://wiki.sipeed.com/soft/maixpy/zh/get_started/upgrade_maixpy_firmware.html?highlight=M1n#:~:text=%E6%A3%80%E6%9F%A5%E8%AE%BE%E5%A4%87%E6%98%AF%E5%90%A6%E9%80%89%E6%8B%A9%E6%AD%A3%E7%A1%AE%EF%BC%8C%E5%AF%B9%E4%BA%8E%20Maix%20Bit2.0%EF%BC%88%E5%8C%85%E6%8B%ACM1n%E6%A8%A1%E5%9D%97%EF%BC%89%EF%BC%8C%E5%BA%94%E8%AF%A5%E9%80%89%E6%8B%A9%20Maix%20Bit%20(%20with%20Mic%20)%E3%80%82>)

## RP2040 Stamp

- [購入先](https://shop.pimoroni.com/products/rp2040-stamp)
  ![image](https://user-images.githubusercontent.com/51017077/221398985-ca4cdea2-bf10-42aa-855f-a44e8e96c6e9.png)
