*This project has been created as part of the 42 curriculum by tsugimot.*

[English](README.md) | **日本語**

# NetPractice

## Description
NetPractice は、ブラウザ上の 10 レベルの演習を通して TCP/IP ネットワークの基礎を学ぶ課題です。
各レベルで IP アドレス・サブネットマスク・ルーティングを設定し、すべてのホスト間で通信が成立する構成を作ります。

## Instructions
### 実行
```sh
tar -xzf net_practice.1.10.tgz
cd net_practice && ./run.sh
```
`run.sh` が `python3 -m http.server` でローカルサーバを起動し、ブラウザで演習画面を開きます（終了は `Ctrl-C`）。
開いた画面でログインを入力し、**Training** を選んで演習します（評価時は **Evaluation**）。

### 設定のエクスポート
各レベルをクリアした後、画面下部の **Get my config** を押すと `levelN.json` がダウンロードされます。

### 提出
10 個のエクスポート済み設定ファイル（`level1.json` 〜 `level10.json`、1 レベル 1 ファイル）をリポジトリのルートに置いて提出します。

### 解説
- 知識: [ネットワークの基礎](docs/network_basics_ja.md) / [OSI参照モデル](docs/OSI_reference_model_ja.md) / [物理層](docs/cables_and_network_equipment_ja.md) / [イーサネット](docs/ethernet_ja.md) / [インターネット層](docs/internet_ja.md) / [トランスポート層](docs/transport_ja.md)
- 各レベル: [1](docs/level1_ja.md) [2](docs/level2_ja.md) [3](docs/level3_ja.md) [4](docs/level4_ja.md) [5](docs/level5_ja.md) [6](docs/level6_ja.md) [7](docs/level7_ja.md) [8](docs/level8_ja.md) [9](docs/level9_ja.md) [10](docs/level10_ja.md)

## Resources
### 学習した概念
TCP/IP アドレッシング、サブネットマスク（CIDR）、デフォルトゲートウェイ、ルータとスイッチ、ルーティングテーブル、プライベート / グローバル IP、OSI 参照モデルの各層

### 参考文献
- [インフラエンジニアを目指すための「ネットワーク(CCNA)」学習 (YouTube)](https://youtube.com/playlist?list=PLXXalsdlzX-J7AUuw2zSHit5nRUZ3eDdz)
- [Web教材 − ネットワーク](http://www.kogures.com/hitoshi/webtext/index.html)
- [CCNA イージス](https://www.infraexpert.com/info/ccnaz7.html)

### AI の使用
- 概念理解の補助（サブネット計算やルーティングの考え方についての質問）
- README の構成・文章の作成補助
- 各レベルの設定値そのものは自分で計算・入力しています。
