# Athrill3 で動かす Embedded Elixir

実機に書き込むファームウェアをそのまま [Athrill3](https://github.com/toppers/athrill) で起動し，ボードが手元になくても起動や通信のテストを繰り返せるようにする．[びよ〜ん](https://github.com/biyooon-ex) では，**ESP32-S3 上の [AtomVM](https://github.com/atomvm/AtomVM)** と **Raspberry Pi Zero 2 W 上の [Nerves](https://nerves-project.org/)** を対象に実験を進めている．

**[作業計画と進捗（Issue #1）](https://github.com/biyooon-ex/athrill-embedded-elixir/issues/1)**

## 何を確かめるか

1. **公式ファームウェアの起動**　配布イメージを改変せずに起動する．AtomVM では仮想フラッシュのアプリ領域に Erlang または Elixir の公式サンプルを追加し，Nerves では IEx から [VintageNet の公式サンプル](https://github.com/nerves-livebook/nerves_livebook/blob/v0.19.7/priv/samples/networking/vintage_net.livemd) の式を実行する．
2. **別の実機からの SSH 接続**　Athrill3 を動かすホストと同じ LAN 上の別の PC から `ssh nerves.local` を実行し，仮想の Raspberry Pi 上で IEx を操作する．
3. **ボード間の通信**　Athrill3 上の ESP32-S3 から [ZenohexPico](https://github.com/biyooon-ex/zenohex_pico) でメッセージを送信し，同じく Athrill3 上の Raspberry Pi で [Zenohex](https://github.com/biyooon-ex/zenohex) を使って受信する．その後，[GiocciPico](https://github.com/biyooon-ex/giocci_pico_example) から処理を依頼し，結果が返るところまで検証する．

通信に必要な NIF（ネイティブコード）を組み込む場合は，通信用のビルドを別に用意し，公式配布イメージの起動試験も継続する．

## 試作で確認できたこと

| 対象 | 確認済みの範囲 | 次の検証 |
| --- | --- | --- |
| ESP32-S3 | AtomVM 公式イメージ4本のハッシュとフラッシュ配置を確認した．Athrill3 での起動は未確認． | Xtensa LX7 の CPU ターゲットを試作し，UART から文字列を出力する． |
| Raspberry Pi Zero 2 W（`rpi0_2`） | 公式の [Nerves Livebook v0.19.7](https://github.com/nerves-livebook/nerves_livebook/releases/tag/v0.19.7) を起動し，別の Athrill3 Linux ゲストから `ssh nerves.local` で IEx に接続した． | 物理 LAN 上の別の PC から同じ操作を再現する． |

参考として，ESP32-C3 向けの試作では AtomVM の公式 Hello World が動作した．C3 は RISC-V，S3 はデュアルコアの Xtensa LX7 を搭載するため，S3 の起動は独立に検証する．

## このリポジトリに残すもの

ここでは，複数のプロジェクトにまたがる作業計画，実験記録，関連する Issue・PR へのリンクを管理する．試作コードや比較用のスクリプトは，実装先を検討する間，一時的に置くことがある．

| 成果物 | 提案先 |
| --- | --- |
| Nerves の起動機能，実行手順，回帰試験 | [athrill-target-armv8a](https://github.com/hakoniwalab/athrill-target-armv8a) |
| Xtensa の命令実行，ESP32-S3 の起動処理，AtomVM の実行例 | Xtensa 専用ターゲット（新設先は上流と相談） |
| ボード定義，共用できる周辺機器モデル | [athrill-device](https://github.com/hakoniwalab/athrill-device) |
| ライブラリやアプリの結合試験と CI | [zenohex_pico](https://github.com/biyooon-ex/zenohex_pico)，[zenohex](https://github.com/biyooon-ex/zenohex)，[giocci_platform](https://github.com/biyooon-ex/giocci_platform) など |

既存プロジェクトへの変更は，原則として `biyooon-ex` 配下の fork から PR を送る．実装と一緒に，手順，スクリプト，テストも提案する．取り込み後は，各プロジェクトの利用者がそのリポジトリだけで再現できることを確認し，ここにある一時的な実装を保守先へのリンクに置き換える．

実験を記録するときは，対象機種，ファームウェアの版とハッシュ，Athrill のコミット，実行手順，期待値と実測結果を記載する．通信試験では，接続元が仮想ゲストか別の実機かも明記する．
