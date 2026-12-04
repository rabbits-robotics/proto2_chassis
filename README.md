# proto2_chassis

proto2_chassis 基板の後輪用マイコン（Nucleo F303K8）のファームウェア。
CAN で速度指令を受け、後右輪と後左輪のモータを制御する。

## システム構成

```
[ 上位 PC ]
  │ UART
  ▼
[ proto2_turret ]  ピッチ、装填、射出ローラー
  │ CAN
  ▼
[ proto2_yaw ]     Yaw 軸。各輪の速度を計算して前後へ分配
  ├── CAN → [ proto2_main ]     前右輪、前左輪
  └── CAN → [ proto2_chassis ]  後右輪、後左輪   ← このリポジトリ
```

## I/O

| 対象 | ペリフェラル | 内容 |
|---|---|---|
| CAN | PA11 / PA12 | 速度指令の受信 |
| 右輪モータ | TIM1 CH1（PA8）。回転方向は PB4 | JGA25-370（ギヤ比 34）、速度制御 |
| 左輪モータ | TIM1 CH2（PA9）。回転方向は PB5 | 同上 |
| 右輪エンコーダ | TIM2（PA0 / PA1） | |
| 左輪エンコーダ | TIM3（PA6 / PA4） | |
| LED | PB3 | CAN を受信するたびに反転 |
| デバッグ | USART2（PA2 / PA15） | |

### CAN ID 一覧

| 定数名 | TX ID | RX ID | 内容 |
|---|---|---|---|
| `CAN_CHASSIS_BACK_CMD` | | `0x716` | 後右輪、後左輪の速度指令 [rad/s] |

## 共通仕様

| 項目 | 値 |
|---|---|
| システムクロック | 8 MHz（HSI） |
| CAN ビットレート | 400 kbps |
| 制御周期 | 100 Hz |

## 依存ライブラリ

| ライブラリ | バージョン | 参照方法 |
|---|---|---|
| [rabcl](https://github.com/rabbits-robotics/rabcl) | - | git submodule |

```bash
git submodule update --init
```

## 開発環境

PlatformIO + stm32pio。STM32CubeMX でペリフェラルの設定（`proto2_chassis.ioc`）からコードを生成し、stm32pio で PlatformIO のプロジェクトに変換する。

`stm32pio.ini` の `cubemx_cmd` は、自分の環境の STM32CubeMX のパスに書き換える。

## ビルド・書き込み

Nucleo の USB を PC につなぐ。

```bash
pio run                    # ビルド
pio run --target upload    # 書き込み
```

## 運用上の注意

TBD

## 設計方針

- 車輪は 2 輪ずつ、前輪用と後輪用のマイコンに分ける。前輪用の [proto2_main](https://github.com/rabbits-robotics/proto2_main) と同じ構成にし、受ける CAN ID だけを変える

## ライセンス

MIT。[LICENSE](./LICENSE) を参照。
