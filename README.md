# Athrill3 で動かす Embedded Elixir

実機が手元になくても，公式の手順で作ったファームウェアを [Athrill3](https://github.com/toppers/athrill) で起動し，公式サンプルを試せるようにする．まず [Nerves](https://nerves.hexdocs.pm/)，次に [AtomVM](https://github.com/atomvm/AtomVM) に取り組む．

**[作業計画と進捗（Issue #1）](https://github.com/biyooon-ex/athrill-embedded-elixir/issues/1)**

## 当面の必達目標

Athrill3 にすでにあるボードモデルを使い，各環境で **デフォルトファームウェアの起動 → 公式サンプルの実行** までを確認する．実機向けのファームウェアやサンプルには手を加えず，必要な対応は Athrill 側で行う．Nerves や AtomVM の利用者が，びよ〜んのソフトウェアを導入せずに再現できることを目指す．

### 1. Nerves

[athrill-target-armv8a](https://github.com/hakoniwalab/athrill-target-armv8a) の既存の2機種を対象にする．

| ボード | Nerves の `MIX_TARGET` | Athrill のボード名 |
| --- | --- | --- |
| Raspberry Pi Zero 2 W | [`rpi0_2`](https://github.com/nerves-project/nerves_system_rpi0_2) | `zero2w` |
| Raspberry Pi 4 Model B | [`rpi4`](https://github.com/nerves-project/nerves_system_rpi4) | `pi4` |

まず [公式ガイド](https://nerves.hexdocs.pm/) に沿って `mix nerves.new hello_nerves` で生成したプロジェクトを変更せず，それぞれの機種向けにビルドする．両機種で IEx の起動と式の評価を確認する．

次に [Nerves Examples](https://github.com/nerves-project/nerves_examples) のアプリを両機種で動かす．最初の候補は [blinky](https://github.com/nerves-project/nerves_examples/tree/main/blinky) で，仮想ボード上で ACT LED の点滅を確認する．

### 2. AtomVM

[athrill-target-stm32](https://github.com/hakoniwalab/athrill-target-stm32) の STM32 ボードを使う．試作実績のある **NUCLEO-H743ZI** から始める．同じく既存の **NUCLEO-F767ZI** も検証候補とする．

まず [公式の STM32 向け手順](https://github.com/atomvm/AtomVM/blob/v0.7.0-beta.0/doc/src/build-instructions.md#building-for-stm32) に従い，標準設定のファームウェアをビルドして UART で VM の起動を確認する．次に，同じファームウェアで公式サンプルの [HelloWorld.ex](https://github.com/atomvm/AtomVM/blob/v0.7.0-beta.0/examples/elixir/HelloWorld.ex) などを実行し，出力と戻り値を確かめる．

## その後の計画

1. **通信機能**　Athrill3 を動かすホストと同じ LAN 上の別の実機から `ssh nerves.local` で仮想の Nerves に接続し，IEx を操作できるようにする．続いて，仮想ボード間で [ZenohexPico](https://github.com/biyooon-ex/zenohex_pico) から [Zenohex](https://github.com/biyooon-ex/zenohex) への配信と，[Giocci](https://github.com/biyooon-ex/giocci_platform) の処理要求・応答を検証する．
2. **ターゲットの追加**　びよ〜んで使う ESP32-S3（AtomVM）と Raspberry Pi 5（Nerves）への対応を進める．
3. **CI への組み込み**　最後に，びよ〜んの各プロジェクトの CI で起動から通信までの回帰試験を自動実行する．

## このリポジトリの役割

[びよ〜ん](https://github.com/biyooon-ex) での実験結果と，複数のプロジェクトにまたがる Issue・PR をここにまとめる．実装先を検討する間は試作コードを一時的に置くこともある．

- 起動機能，手順，スクリプト，テストは，対応する Athrill のターゲットや [athrill-device](https://github.com/hakoniwalab/athrill-device) にまとめて提案する．
- びよ〜ん固有の結合試験は，各ライブラリやアプリのリポジトリで保守する．
- 既存プロジェクトへの変更は，原則として `biyooon-ex` 配下の fork から PR を送る．取り込み後は，移管先の手順だけで再現できることを確かめ，試作コードを保守先へのリンクに置き換える．
