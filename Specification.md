## システム概要図

TODO

## OpenCV

画像を解析して、ボールとゴールの座標、数をメインプログラムに送信する。

- 送信方式: UART, Serial3(19200)
- データ型: int[24]

| index |    Orange Ball     | index | Yellow Goal  | index |  Blue Goal   |
| ----: |    :----------:    | ----: | :----------: | :---- | :----------: |
|     0 |        254         |     8 |        253        | 16    |        252         |
|     1 |       exist        |     9 |       exist       | 17    |       exist        |
|     2 |  min(200, x 座標)  |    10 |  min(200, x 座標)  | 18    |  min(200, x 座標)  |
|     3 |max(0, x 座標 - 200)|    11 |max(0, x 座標 - 200)| 19    |max(0, x 座標 - 200)|
|     4 |  min(200, y 座標)  |    12 |  min(200, y 座標)  | 20    |  min(200, y 座標)  |
|     5 |max(0, y 座標 - 200)|    13 |max(0, y 座標 - 200)| 21    |max(0, y 座標 - 200)|
|     6 |         0          |    14 |  min(200, w 座標)  | 22    |  min(200, w 座標)  |
|     7 |         0          |    15 |max(0, w 座標 - 200)| 23    |max(0, w 座標 - 200)|


## VL6180X

赤外線近接距離センサモジュール 

## XBee

2つのロボット間で、自身とボールの距離を送受信し、attackerとkeeperの役割を判定するのに利用される。

- 送信方式: ??, Serial1(9600)
- データ型: int

## M1n(Cam)

- [デバイスが正しく選択されているか確認してください。 Maix Bit 2.0（M1nモジュールを含む）の場合、Maix Bit ( with Mic ) が選択されている必要があります。](https://wiki.sipeed.com/soft/maixpy/zh/get_started/upgrade_maixpy_firmware.html?highlight=M1n#:~:text=%E6%A3%80%E6%9F%A5%E8%AE%BE%E5%A4%87%E6%98%AF%E5%90%A6%E9%80%89%E6%8B%A9%E6%AD%A3%E7%A1%AE%EF%BC%8C%E5%AF%B9%E4%BA%8E%20Maix%20Bit2.0%EF%BC%88%E5%8C%85%E6%8B%ACM1n%E6%A8%A1%E5%9D%97%EF%BC%89%EF%BC%8C%E5%BA%94%E8%AF%A5%E9%80%89%E6%8B%A9%20Maix%20Bit%20(%20with%20Mic%20)%E3%80%82)

## RP2040 Stamp
- [購入先](https://shop.pimoroni.com/products/rp2040-stamp)
![image](https://user-images.githubusercontent.com/51017077/221398985-ca4cdea2-bf10-42aa-855f-a44e8e96c6e9.png)



