## システム概要図

TODO

## RP2040 (sub)

### M1n <-> RP2040 (sub)

- 送信方式: I2C (master), Wire
- データ型: `uint8_t`

| request id | 内容                          |
| ---------: | :---------------------------- |
|          1 | ホワイトバランス UP           |
|          2 | ホワイトバランス DOWN         |
|          3 | ホワイトバランス 自動調整開始 |
|          4 | 画像要求                      |
|        100 | ボール座標 x 要求             |
|        101 | ボール座標 y 要求             |
|        102 | ゴール黄座標 x 要求           |
|        103 | ゴール黄座標 y 要求           |
|        104 | ゴール黄座標 w 要求           |
|        105 | ゴール青座標 x 要求           |
|        106 | ゴール青座標 y 要求           |
|        107 | ゴール青座標 w 要求           |

### PR2040 (main) <-> RP2040 (sub)

各カメラのデータを収集、データの加工を行い、ボールとゴールの座標をメインプログラムからのリスエストに従って送信する。

- 送信方式: I2C (slave), Wire1 (0x10)
- データ型: `uint8_t[20]`

| index |     Orange Ball      | index |     Yellow Goal      | index |      Blue Goal       |
| ----: | :------------------: | ----: | :------------------: | :---- | :------------------: |
|     0 |         254          |     7 |         253          | 14    |         252          |
|     1 |   min(250, x 座標)   |     8 |   min(250, x 座標)   | 15    |   min(250, x 座標)   |
|     2 | max(0, x 座標 - 250) |     9 | max(0, x 座標 - 250) | 16    | max(0, x 座標 - 250) |
|     3 |   min(250, y 座標)   |    10 |   min(250, y 座標)   | 17    |   min(250, y 座標)   |
|     4 | max(0, y 座標 - 250) |    11 | max(0, y 座標 - 250) | 18    | max(0, y 座標 - 250) |
|     5 |          0           |    12 |   min(200, w 座標)   | 19    |   min(250, w 座標)   |
|     6 |          0           |    13 | max(0, w 座標 - 250) | 20    | max(0, w 座標 - 250) |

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
