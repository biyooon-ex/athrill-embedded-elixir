# Athrill3 で動かす Embedded Elixir

実機が手元になくても，公式の手順で作ったファームウェアを [Athrill3](https://github.com/toppers/athrill) で起動し，公式サンプルを試せるようにする．まず [Nerves](https://nerves.hexdocs.pm/)，次に [AtomVM](https://github.com/atomvm/AtomVM) に取り組む．

**[作業計画と進捗（Issue #1）](https://github.com/biyooon-ex/athrill-embedded-elixir/issues/1)**

## 当面の必達目標

Athrill3 にすでにあるボードモデルを使い，各環境で **デフォルトファームウェアの起動 → 公式サンプルの実行** までを確認する．実機向けのファームウェアやサンプルには手を加えず，必要な対応は Athrill 側で行う．Nerves や AtomVM の利用者が，びよ〜んのソフトウェアを導入せずに再現できることを目指す．

### 1. Nerves

`mix nerves.new hello_nerves` で生成したプロジェクトのソースと設定を変更せず，次の3機種向けにビルドした．いずれも Athrill3 上でシリアル IEx を起動し，式の評価と `poweroff` による終了を確認した．

| ボード | Nerves の `MIX_TARGET` | Athrill の `--board` | 検証に使った変更 |
| --- | --- | --- | --- |
| Raspberry Pi Zero 2 W | [`rpi0_2`](https://github.com/nerves-project/nerves_system_rpi0_2) | `zero2w` | [PR #72](https://github.com/hakoniwalab/athrill-target-armv8a/pull/72) |
| Raspberry Pi 4 Model B | [`rpi4`](https://github.com/nerves-project/nerves_system_rpi4) | `pi4` | [PR #72](https://github.com/hakoniwalab/athrill-target-armv8a/pull/72) |
| Raspberry Pi 5 | [`rpi5`](https://github.com/nerves-project/nerves_system_rpi5) | `pi5` | [PR #73](https://github.com/hakoniwalab/athrill-target-armv8a/pull/73) |

[検証時の手順と起動ログの見方](https://github.com/biyooon-ex/athrill-target-armv8a/blob/9876a274d72d82ff6e6c2b04f6ab45924a0e198b/docs/nerves.md)を参照．上流へのマージ後に，上流の手順だけで再現できることを改めて確認する．

次は [Nerves Examples の blinky](https://github.com/nerves-project/nerves_examples/tree/main/blinky) を無改造で実行し，仮想ボード上で ACT LED が点滅することを3機種それぞれで確認する．

### 2. AtomVM

びよ〜んの主対象である **ESP32-S3** から始め，次に **ESP32-C3** で同じ試験を行う．[ESP32-S3](https://github.com/hakoniwalab/athrill-target-xtensa/pull/4) と [ESP32-C3](https://github.com/hakoniwalab/athrill-target-riscv/pull/35) では，Athrill の開発者が [AtomVM v0.6.6 の公式配布イメージ](https://github.com/atomvm/AtomVM/releases/tag/v0.6.6) を無改造で起動し，Erlang 版の `hello_world` が正常終了することを確認している．

びよ〜んでも起動と [Erlang 版](https://github.com/atomvm/AtomVM/blob/v0.6.6/examples/erlang/hello_world.erl)の実行を再現する．続いて，同じファームウェアで公式の Elixir 版 [HelloWorld.ex](https://github.com/atomvm/AtomVM/blob/v0.6.6/examples/elixir/HelloWorld.ex) を実行し，UART 出力と戻り値を確認する．

[STM32](https://github.com/hakoniwalab/athrill-target-stm32) の NUCLEO-H743ZI は追加の検証対象とし，NUCLEO-F767ZI も候補に残す．

## 検証の基準にするバージョン

各タグをソースからビルドする際は，Athrill 本体や `athrill-device` などの依存先を，そのタグの `versions.txt` が指定するコミットにそろえる．

| 対象 | Athrill のターゲットとタグ | 依存リポジトリの指定 |
| --- | --- | --- |
| Raspberry Pi | [athrill-target-armv8a v0.2.0](https://github.com/hakoniwalab/athrill-target-armv8a/tree/v0.2.0) | [versions.txt](https://github.com/hakoniwalab/athrill-target-armv8a/blob/v0.2.0/versions.txt) |
| ESP32-S3 | [athrill-target-xtensa v0.1.0](https://github.com/hakoniwalab/athrill-target-xtensa/tree/v0.1.0) | [versions.txt](https://github.com/hakoniwalab/athrill-target-xtensa/blob/v0.1.0/versions.txt) |
| ESP32-C3 | [athrill-target-riscv v0.3.0](https://github.com/hakoniwalab/athrill-target-riscv/tree/v0.3.0) | [versions.txt](https://github.com/hakoniwalab/athrill-target-riscv/blob/v0.3.0/versions.txt) |

Pi 5 では v0.2.0 で Raspberry Pi OS が起動する．Nerves の `rpi5` には追加の [Cortex-A76 命令への対応](https://github.com/hakoniwalab/athrill-target-armv8a/issues/69) が必要で，検証には PR #73 のビルドを使った．Zero 2 W と Pi 4 では，PR #72 の起動スクリプトと v0.1.1 の配布バイナリの組み合わせでも動作を確認した．

## その後の計画

3. **ネットワーク**　パスワードなしの仮想 Wi-Fi で AtomVM の UDP・TCP 通信を再現する．Nerves では，Athrill3 のホストと同じ LAN 上の別の実機から `ssh nerves.local` で IEx を操作する．さらに，仮想ボード間で TCP の往復を確認する．
4. **びよ〜んの結合試験**　[ZenohexPico のビルド手順](https://github.com/biyooon-ex/zenohex_pico/blob/main/FOR_DEVELOPERS.md)に合わせ，まず ESP32-S3 で標準の AtomVM v0.7.0-beta.0 を検証する．次に zenoh-pico を組み込んだファームウェアを起動し，[ZenohexPico](https://github.com/biyooon-ex/zenohex_pico) から [Zenohex](https://github.com/biyooon-ex/zenohex) への配信と，[GiocciPico](https://github.com/biyooon-ex/giocci_pico_example) から [Giocci](https://github.com/biyooon-ex/giocci_platform) への処理要求・応答を確認する．
5. **CI への組み込み**　びよ〜んの各プロジェクトで起動から通信までの回帰試験を自動化する．電源投入からの試験を残しつつ，スナップショットからの再開による時間短縮も検討する．

## このリポジトリの役割

[びよ〜ん](https://github.com/biyooon-ex) での実験結果と，複数のプロジェクトにまたがる Issue・PR をここにまとめる．実装先を検討する間は試作コードを一時的に置くこともある．

- 起動機能，手順，スクリプト，テストは，対応する Athrill のターゲットや [athrill-device](https://github.com/hakoniwalab/athrill-device) にまとめて提案する．
- びよ〜ん固有の結合試験は，各ライブラリやアプリのリポジトリで保守する．
- 既存プロジェクトへの変更は，原則として `biyooon-ex` 配下の fork から PR を送る．取り込み後は，移管先の手順だけで再現できることを確かめ，試作コードを保守先へのリンクに置き換える．
