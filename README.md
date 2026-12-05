# [Discontinued / Unofficial] Sony Xperia XZ1 Compact (SO-02K) を Android 16 化するビルド設定・手順書（YAAP 16 / 国内VoLTE・充電制限対応）

> **⚠️ Discontinued（開発終了）**
> 本ブランチ（`yaap-16-dcm`）はビルド記録としてのアーカイブ公開です。今後の更新予定はありません。

## これは何？
NTTドコモ版 Xperia XZ1 Compact (SO-02K) に **Android 16 (YAAP 16 / Vanilla / 非公式・Unofficial)** を導入し、日本国内の **VoLTE 通話やデータ通信を正常に利用可能とするための非公式デバイスツリー・ビルド手順書** です。

* **対象端末**: Xperia XZ1 Compact（NTTドコモ SO-02K）
* **ベースOS**: YAAP 16（Android 16 / LineageOS 23.2 デバイスツリーベース / Vanilla 構成）
* **主な特徴**: ドコモ回線・au回線での国内 VoLTE 通話およびデータ通信の動作を維持、SO-02K 固有プロパティ群（`ro.semc.*` 等）の完全復元

---

## 免責事項（Disclaimer / 注意事項）
* **完全自己責任**: 本リポジトリに記載されている手順・設定・パッチの利用によって生じたいかなる損害（端末の文鎮化、通信不能、データ消失、ハードウェア破損等）についても、作成者は一切の責任を負いません。
* **動作の保証外**: 記載内容はあくまで**作成者の個人環境（SO-02K 実機）において動作を確認した記録**です。当時の作業メモや検証結果に基づき整理していますが、記憶違いや見落とし、環境の違い等が含まれる可能性があります。作業を行う際は必ず事前に完全なバックアップ（TA、モデム領域等）を取得し、自身の判断で実施してください。

---

## 対象端末と動作前提条件

### 1. 対象ハードウェア
* **NTTドコモ SO-02K のみ** を対象としています。
* `/oem` パーティションは使用しません。Sony 公式の SODP OEM バイナリのフラッシュは不要です（必要なバイナリは全てベンダーツリーに含まれます）。

### 2. モデム・通信周りの検証メモと動作確認条件
- **ベースファームウェア**: `SO-02K_47.1.F.1.105_1311-8845_R14B`（初期 Oreo）
- **アンロック前の事前バックアップ（強く推奨）**:
  * 何かトラブルがあった際にいつでも元の状態へ復旧できるよう、ブートローダーアンロック（BLU）実施前に一時 root 等を用いて **TA（Trim Area）** やモデム関連領域（**`modemst1`, `modemst2`, `fsg`** 等）を含め、全パーティションのバックアップを取得しておくことを強く推奨します。
- **モデムイメージと MBN に関する調査結果**:
  * グローバル版（G8441）ツリーではキャリアごとの MBN ファイル（`amss_fsg_...`）が用意されていますが、SO-02K の純正モデムイメージ（`modem.img` / `NON-HLOS.bin`）および FTF 内部を走査・確認した限りでは、日本キャリア向けの独立した MBN ファイルは存在しませんでした。
  * そのため、キャリブレーション値や通信パラメータはパーティション側に直接保持されていると考えられます。
- **実機で動作確認が取れている環境・条件**:
  * 設定の不整合を避けるため、作成者の実機検証ではモデムおよび調整領域をドコモ純正状態のまま維持（またはアンロック前バックアップから復元）した環境でテストを実施しています。
    1. **`modem` パーティション**: ドコモ純正 `47.1.F.1.105` の **`NON-HLOS.bin`** を維持。
    2. **`fsg`, `modemst1`, `modemst2` パーティション**: ドコモ純正の初期調整状態を維持（または事前バックアップから復元）。
    3. **TA（Trim Area）**: アンロック前に取得したドコモ純正 TA バックアップを正しくリストア。
  * ※海外ファームの上書きやパーティション破損時の挙動、他キャリアでの網羅的な動作については未検証です。
- **実機で確認されている正常値**:
  * ベースバンドバージョン: `8998-8998.gen.prodQ-00197-47`
    ```bash
    $ adb shell getprop gsm.version.baseband
    8998-8998.gen.prodQ-00197-47
    ```
- **動作確認済み SIM（実機検証実績）**:
  * **mineo（ドコモプラン / Dプラン）**: 物理 SIM にて通話（VoLTE）・データ通信の正常動作を確認
  * **IIJmio（タイプA / au回線）**: 物理 SIM にて通話（VoLTE）・データ通信の正常動作を確認
- **追記（Pie下層での動作）**:
  * ドコモ純正 Pie（`47.2.B.5.38` / ベースバンド `8998-8998.gen.prodQ-00278-47`）の下層ファームウェア環境でも、ROM側の修正なしに同様に動作（LTE通信・VoLTE通話・Wi-Fi・BT・Camera・NFC）することを確認済み。

### 3. ブートローダーとアンロック状態
* **アンロック状態**:
  * ブートローダーアンロック（BLU）済みであること。
    ```bash
    $ fastboot getvar unlocked
    unlocked: yes
    ```
  * Android 起動時のプロパティ値:
    * `ro.boot.flash.locked`: `0`
    * `ro.boot.verifiedbootstate`: `orange`
* **プロダクト判定とアサート正規化**:
  * グローバル共通ツリーに引きずられた `G8441` の誤認を排除するため、`TARGET_BOOTLOADER_BOARD_NAME := lilac` に正規化し、インストールアサート対象を `SO-02K`, `lilac`, `lilac_dcm` に統一しています。
* **起動時警告画面の描画乱れ対策（xfl 書き戻し）**:
  * アンロック作業時に流し込んだ改変イメージ（`xfl-o77.mbn` 等）をそのまま残していると、起動時のアンロック警告（鍵アイコン）の表示が化けて乱れます。アンロック完了後はバックアップしておいた元の純正 `xfl` を書き戻す必要があります。

---

## 主な改修・適用内容

1. **ドコモ（SO-02K）固有プロパティの分離と適用**:
   * グローバル用プロパティ（`system.prop`）を汚さず、ドコモ専用定義として `system_dcm.prop` を分離。
   * `ro.semc.version.*`、`ro.semc.product.*`、`ro.somc.*` などの実機パラメータを正確に投入。
2. **SELinux ポリシーの修正（yoshino-common 側）**:
   * `vendor_init.te` を改修し、`/vendor/build.prop` からのプロパティ読み込み時に `semc_version_prop`、`semc_product_prop`、`somc_oem_prop` への `set_prop` 権限を付与して拒否（denial）を解消。
3. **アサートおよびターゲット名正規化**:
   * 機種判定から `G8441` を排除し、`SO-02K` 向けターゲットとして統一。
4. **モデム書き換え機能・サービスのオミット**:
   * 不意のベースバンド書き換えや競合を防ぐため、`sony-modem-switcher` サービスの自動起動停止および `OpenCustomizationSelector`（モデム切り替え機能）をオミット・無効化。
5. **KernelSU（KernelSU Next）のデフォルト非搭載**:
   * ビルド時に `WITH_KSU=true` を明示しない限りカーネル組み込みを行わない構成とし、標準リリースではオミット（標準のクリーンなカーネル状態を維持）。

6. **Vanilla ビルド構成とバッテリー充電上限制限の実装**:
  - `TARGET_BUILD_VANILLA := true` により GApps および microG / F-Droid を除外した純粋な Vanilla 構成に対応。
  - `vendor.lineage.health` AIDL HAL・SELinux ポリシー・`BatteryService`・設定画面（`Settings` / 日本語翻訳含む）を統合し、任意のバッテリー充電上限％での充電停止制御に対応。
7. **XperiaParts の日本語化および Android 16 Edge-to-Edge 表示対応**:
  - `XperiaParts`（`yoshino-common`）に日本語リソース（`values-ja`）を追加するとともに、`DeviceSettingsActivity` へシステムバーおよびディスプレイカットアウトの `WindowInsets` 適用を追加し、Android 16 の強制 Edge-to-Edge 描画による画面上下の見切れを解消。

---

## YAAP 16 ビルド再現手順

### 1. ワークスペースの初期化
```bash
mkdir -p ~/yaap-16
cd ~/yaap-16
repo init -u https://github.com/yaap/manifest.git -b sixteen --git-lfs
```

### 2. ローカルマニフェストの配置
本リポジトリに含まれる再現用マニフェストを取得して配置します。
```bash
mkdir -p .repo/local_manifests
curl -sL https://raw.githubusercontent.com/sasaki-takuro/android_device_sony_lilac/yaap-16-dcm/lilac_manifest.xml -o .repo/local_manifests/lilac.xml
```

### 3. ソースコードの同期
```bash
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

### 4. ビルドシステムおよびフレームワークへのパッチ適用
`device/sony/lilac/patches/` 配下に格納されている 21 個の必須パッチを適用します。
```bash
# build/make
git -C build/make am ${PWD}/device/sony/lilac/patches/build_make/*.patch

# build/soong
git -C build/soong am ${PWD}/device/sony/lilac/patches/build_soong/*.patch

# device/lineage/sepolicy
git -C device/lineage/sepolicy am ${PWD}/device/sony/lilac/patches/device_lineage_sepolicy/*.patch

# frameworks/base
git -C frameworks/base am ${PWD}/device/sony/lilac/patches/frameworks_base/*.patch

# frameworks/opt/telephony
git -C frameworks/opt/telephony am ${PWD}/device/sony/lilac/patches/frameworks_opt_telephony/*.patch

# hardware/lineage/interfaces
git -C hardware/lineage/interfaces am ${PWD}/device/sony/lilac/patches/hardware_lineage_interfaces/*.patch

# hardware/qcom-caf/msm8998/media
git -C hardware/qcom-caf/msm8998/media am ${PWD}/device/sony/lilac/patches/hardware_qcom-caf_msm8998_media/*.patch

# packages/apps/Settings
git -C packages/apps/Settings am ${PWD}/device/sony/lilac/patches/packages_apps_Settings/*.patch

# packages/apps/SetupWizard
git -C packages/apps/SetupWizard am ${PWD}/device/sony/lilac/patches/packages_apps_SetupWizard/*.patch

# packages/modules/Connectivity
git -C packages/modules/Connectivity am ${PWD}/device/sony/lilac/patches/packages_modules_Connectivity/*.patch

# packages/modules/Wifi
git -C packages/modules/Wifi am ${PWD}/device/sony/lilac/patches/packages_modules_Wifi/*.patch

# vendor/yaap
git -C vendor/yaap am ${PWD}/device/sony/lilac/patches/vendor_yaap/*.patch
```

### 5. ビルド実行
```bash
source build/envsetup.sh
lunch yaap_lilac_dcm-userdebug
m yaap
```

---

## 適用パッチ一覧（全 21 パッチ）
- **`build_make`（1件）**: `avb_avbtool` が存在しない環境で `avbtool` へフォールバックさせる修正。
- **`build_soong`（1件）**: Soong 定義イメージを使用しない場合に `fsgen` の内部モジュール生成をスキップする修正。
- **`device_lineage_sepolicy`（1件）**: バッテリー充電上限制御向けの LineageOS health HAL SELinux ポリシーを追加。
- **`frameworks_base`（6件）**:
  - 新規ストレージ利用不可時に proto フラグストレージへフォールバックする `AconfigFlags` 修正。
  - `debug.hwui.wait_for_gpu_completion` プロパティの読み込みをサポート（描画完了同期待ちによる競合回避）。
  - SystemUI における音量ダイアログ（ボリュームオーバーレイ）のセンタリング表示対応。
  - レガシーカーネルで `memfd` シーリング失敗時に `ashmem` へフォールバックする `Bitmap` 修正。
  - ウィンドウ、トランジション、および Animator アニメーションスケールの初期値を 0 倍（無効化）に設定。
  - `BatteryService` へ LineageOS health 充電制御の統合を追加。
- **`frameworks_opt_telephony`（2件）**:
  - シングル SIM 端末における不要な `setPreferredDataModem` 呼び出しをスキップ。
  - レガシー HAL（HAL 1.0 / 1.4+）との互換性維持のための `RadioState` マッピング修正。
- **`hardware_lineage_interfaces`（1件）**: バッテリー充電上限制御向けの LineageOS health AIDL HAL を導入。
- **`hardware_qcom-caf_msm8998_media`（1件）**: `yoshino-common` の `qcom-caf` 名前空間をインポートする `soong_namespace` 定義を追加。
- **`packages_apps_Settings`（1件）**: バッテリー充電上限制御の設定 UI（日本語翻訳含む）を追加。
- **`packages_apps_SetupWizard`（1件）**: 高さ 640dp クラスのコンパクト画面向けにようこそ画面のロゴ・タイトルサイズおよびジェスチャー設定アニメーションの高さを最適化。
- **`packages_modules_Connectivity`（3件）**:
  - レガシー Linux 4.4 カーネル向けに BPF の 4.14+ バージョンチェックをバイパス。
  - `dump()` 内の `sLocalNetAccessMap` に対する null チェックを修正。
  - レガシー環境で存在しない `local_net` BPF マップを安全にスキップする修正。
- **`packages_modules_Wifi`（1件）**: レガシー Wi-Fi チップセット非対応による `getCachedScanData` の `ERROR_NOT_SUPPORTED` ログ出力を抑止。
- **`vendor_yaap`（2件）**:
  - スタンドアロン Vanadium 向けに `TrichromeLibraryDualArch` を除外。
  - `TARGET_BUILD_VANILLA` による microG なし Vanilla ビルドに対応。

---

## クレジット・謝辞 (Credits & Acknowledgments)

本環境およびビルド設定は、オープンソース開発者およびコミュニティの多大な成果に基づいています。素晴らしいベースを維持・公開してくださっている皆様に深く敬意と感謝を表します。

Special thanks to all the upstream developers and communities whose dedicated work made this project possible:

- **[LineageOS Project](https://github.com/LineageOS)**
  - Android オープンソースカスタムROMの強固な基盤システムの提供 / Providing the solid foundation of the open-source Android platform
- **[LineageOS-UL](https://github.com/LineageOS-UL)**
  - レガシーデバイス向け LineageOS ツリーおよび互換基盤の維持 / Maintaining LineageOS trees and compatibility layers for legacy devices
- **[YAAP (Yet Another AOSP Project)](https://github.com/yaap)**
  - 軽量かつ洗練された AOSP ベース ROM 本体の提供 / Providing a clean and refined AOSP-based ROM
- **[sunplex07](https://github.com/sunplex07) 氏**
  - Sony Yoshino プラットフォーム（msm8998 / Lilac）向け LineageOS 23.2（Android 16）カーネル・デバイス・ベンダーツリーの移植およびメンテナンス / Porting and maintaining LineageOS 23.2 (Android 16) kernel, device, and vendor trees for Sony Yoshino (msm8998 / Lilac)
- **[derfelot](https://github.com/derfelot) 氏**
  - Sony Yoshino プラットフォーム向けベンダーブロブおよびプロプライエタリ構成のメンテナンス / Maintaining vendor blobs and proprietary configurations for the Sony Yoshino platform
- **[justinlin099 (Justin Lin)](https://github.com/justinlin099) 氏**
  - Xperia XZ1 Compact (Lilac / SO-02K) 向けデバイスツリー・ベンダーブロブの構築および成果の公開 / Maintaining and sharing device trees and vendor blobs for Xperia XZ1 Compact (Lilac / SO-02K)
- **Sony Open Devices プロジェクトおよび Xperia 開発コミュニティの皆様**
  - Sony Open Devices Project and the Xperia development community
