# [Unofficial] [BETA] Sony Xperia XZ1 Compact (SO-02K) LineageOS 24.0 (Android 17)

## これは何？
NTTドコモ版 Xperia XZ1 Compact (SO-02K / `lilac_dcm`) 向けの、**LineageOS 24.0 (Android 17 / Unofficial) デバイスツリー・パッチ集** です。

- **対象端末**: Xperia XZ1 Compact（NTTドコモ SO-02K / `lilac_dcm`）
- **ベースOS**: LineageOS 24.0（Android 17 / 非公式・Unofficial）
- **開発ステータス**: **Beta（未検証項目あり / 常用非推奨）**
  - SELinux `Enforcing` での起動、`binderfs`・eBPF 4.19 基盤の稼働、主要機能の実機確認まで進んでいます。
  - 未確認項目や長期安定性の検証が残っているため、**日常使用（Daily Driver）前の検証ビルド** として扱ってください。

---

## 免責事項（Disclaimer / 注意事項）
- **完全自己責任**: 本リポジトリに記載されている手順・設定・パッチの利用によって生じたいかなる損害（端末の文鎮化、通信不能、データ消失、ハードウェア破損等）についても、作成者は一切の責任を負いません。
- **動作の保証外**: 記載内容はあくまで**作成者の個人環境（SO-02K 実機）において動作を確認した記録**です。当時の作業メモや検証結果に基づき整理していますが、記憶違いや見落とし、環境の違い等が含まれる可能性があります。作業を行う際は必ず事前に完全なバックアップ（TA、モデム領域等）を取得し、自身の判断で実施してください。

---

## 対象端末と動作前提条件

### 1. 対象ハードウェア
- **NTTドコモ SO-02K のみ** を対象としています。
- `/oem` パーティションは使用しません。Sony 公式の SODP OEM バイナリのフラッシュは不要です（必要なバイナリは全てベンダーツリーに含まれます）。

### 2. モデム・通信周りの検証メモと動作確認条件
※以下はベース環境（Android 16 検証時）の前提条件メモです。LineageOS 24.0（Android 17）での確認状況は後述の「動作確認状況（Beta）」を参照してください。

- **ベースファームウェア**: `SO-02K_47.1.F.1.105_1311-8845_R14B`（初期 Oreo）
- **アンロック前の事前バックアップ（強く推奨）**:
  - 何かトラブルがあった際にいつでも元の状態へ復旧できるよう、ブートローダーアンロック（BLU）実施前に一時 root 等を用いて **TA（Trim Area）** やモデム関連領域（**`modemst1`, `modemst2`, `fsg`** 等）を含め、全パーティションのバックアップを取得しておくことを強く推奨します。
- **モデムイメージと MBN に関する調査結果**:
  - グローバル版（G8441）ツリーではキャリアごとの MBN ファイル（`amss_fsg_...`）が用意されていますが、SO-02K の純正モデムイメージ（`modem.img` / `NON-HLOS.bin`）および FTF 内部を走査・確認した限りでは、日本キャリア向けの独立した MBN ファイルは存在しませんでした。
  - そのため、キャリブレーション値や通信パラメータはパーティション側に直接保持されていると考えられます。
- **実機で動作確認が取れている環境・条件**:
  - 設定の不整合を避けるため、作成者の実機検証ではモデムおよび調整領域をドコモ純正状態のまま維持（またはアンロック前バックアップから復元）した環境でテストを実施しています。
    1. **`modem` パーティション**: ドコモ純正 `47.1.F.1.105` の **`NON-HLOS.bin`** を維持。
    2. **`fsg`, `modemst1`, `modemst2` パーティション**: ドコモ純正の初期調整状態を維持（または事前バックアップから復元）。
    3. **TA（Trim Area）**: アンロック前に取得したドコモ純正 TA バックアップを正しくリストア。
  - ※海外ファームの上書きやパーティション破損時の挙動、他キャリアでの網羅的な動作については未検証です。
- **実機で確認されている正常値（ベース環境）**:
  - ベースバンドバージョン: `8998-8998.gen.prodQ-00197-47`
    ```bash
    $ adb shell getprop gsm.version.baseband
    8998-8998.gen.prodQ-00197-47
    ```
- **動作確認済み SIM（ベース環境での実機検証実績）**:
  - **mineo（ドコモプラン / Dプラン）**: 物理 SIM にて通話（VoLTE）・データ通信の正常動作を確認
  - **IIJmio（タイプA / au回線）**: 物理 SIM にて通話（VoLTE）・データ通信の正常動作を確認
- **追記（Pie下層での動作）**:
  - ドコモ純正 Pie（`47.2.B.5.38` / ベースバンド `8998-8998.gen.prodQ-00278-47`）の下層ファームウェア環境でも、ROM側の修正なしに同様に動作（LTE通信・VoLTE通話・Wi-Fi・BT・Camera・NFC）することを確認済み。

---

## 適用パッチ一覧（`patches/`）
レガシー Linux 4.4 カーネル環境で LineageOS 24.0（Android 17）を起動させるための最小限の互換パッチを `patches/` 配下に格納しています。

- **`build_make`**: `sign_target_files_apks` 実行時に `avb_avbtool` が未定義の場合に `avbtool` へフォールバックする修正。
- **`frameworks_base`**: `hwui` の `debug.hwui.wait_for_gpu_completion` 読み込み・レガシーカーネル向け `ashmem` フォールバック、デフォルトアニメーション無効化（`SettingsProvider` 移行含む）、および `SystemUI` 中央音量オーバーレイ表示を追加（6 パッチ）。
- **`frameworks_opt_telephony`**: シングル SIM 端末での `setPreferredDataModem` スキップおよび HAL 1.0 / 1.4+ QCRIL 両対応の `RadioState` マッピング修正（2 パッチ）。
- **`hardware_interfaces`**: `libhealthloop` の `filterPowerSupplyEvents` BPF プログラムから `CRITICAL` フラグを除外。
- **`packages_modules_Connectivity`**: Linux 4.4 カーネル向けに BPF バージョンチェック・BTF ロード・`LRU_HASH` および不在の BPF マップ／リングバッファ参照をバイパス・フォールバックする修正（5 パッチ）。
- **`system_core`**: `init` のレガシーカーネル向けセッションキーリング処理を復元。
- **`system_memory_libmeminfo`**: GPU BPF マップ（`map_gpuMem_gpu_mem_total_map`）不在時の存在チェックガードを追加。
- **`system_vold`**: `is_metadata_wrapped_key_supported` の null チェック追加およびレガシーカーネル向けセッションキーリング処理を復元（2 パッチ）。
- **`system_zygote`**: レガシーカーネルで未対応の capability 境界チェック（`cap_within_bound`）が `EINVAL` を返した際にスキップする修正。

---

## 動作確認状況（Beta）
- **動作確認済み**: 起動（SELinux `Enforcing`）、テレフォニー、Wi-Fi、Bluetooth、カメラ、オーディオ、センサー、GPS（許容範囲）、USB、充電・ディープスリープ
- **未確認**: USB テザリング、有線イヤホン、microSD、通知 LED 点滅、長期安定性
- **対象外**: IPv6 テザリング
- **既知の制限**: Linux 4.4 非対応・カーネル構成のため、統計系 BPF の一部はロードされません（`critical: false` のため通常利用への影響はありません）。

---

## クレジット・謝辞 (Credits & Acknowledgments)

本環境およびビルド設定は、オープンソース開発者およびコミュニティの多大な成果に基づいています。素晴らしいベースを維持・公開してくださっている皆様に深く敬意と感謝を表します。

Special thanks to all the upstream developers and communities whose dedicated work made this project possible:

- **[LineageOS Project](https://github.com/LineageOS)**
  - Android オープンソースカスタムROMの強固な基盤システムの提供 / Providing the solid foundation of the open-source Android platform
- **[WitAqua Project](https://github.com/WitAqua)**
  - ベースツリーの分岐元となった WitAqua 16.2 ROM 基盤の提供 / Providing the WitAqua 16.2 ROM base from which the device trees were branched
- **[LineageOS-UL](https://github.com/LineageOS-UL)**
  - レガシーデバイス向け LineageOS ツリーおよび互換基盤の維持 / Maintaining LineageOS trees and compatibility layers for legacy devices
- **[sunplex07](https://github.com/sunplex07) 氏**
  - Sony Yoshino プラットフォーム（msm8998 / Lilac）向け LineageOS 23.2（Android 16）カーネル・デバイス・ベンダーツリーの移植およびメンテナンス / Porting and maintaining LineageOS 23.2 (Android 16) kernel, device, and vendor trees for Sony Yoshino (msm8998 / Lilac)
- **[derfelot](https://github.com/derfelot) 氏**
  - Sony Yoshino プラットフォーム向けベンダーブロブおよびプロプライエタリ構成のメンテナンス / Maintaining vendor blobs and proprietary configurations for the Sony Yoshino platform
- **[justinlin099 (Justin Lin)](https://github.com/justinlin099) 氏**
  - Xperia XZ1 Compact (Lilac / SO-02K) 向けデバイスツリー・ベンダーブロブの構築および成果の公開 / Maintaining and sharing device trees and vendor blobs for Xperia XZ1 Compact (Lilac / SO-02K)
- **Sony Open Devices プロジェクトおよび Xperia 開発コミュニティの皆様**
  - Sony Open Devices Project and the Xperia development community
