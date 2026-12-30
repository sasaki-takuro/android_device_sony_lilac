# [Unofficial] [BETA] Sony Xperia XZ1 Compact (SO-02K) LineageOS 24.0 (Android 17)

## これは何？
NTTドコモ版 Xperia XZ1 Compact (SO-02K / `lilac_dcm`) 向けの、**LineageOS 24.0 (Android 17 / Unofficial) デバイスツリー・パッチ集** です。

- **対象端末**: Xperia XZ1 Compact（NTTドコモ SO-02K / `lilac_dcm`）
- **ベースOS**: LineageOS 24.0（Android 17 / Build ID: `CP2A.260605.016` / 非公式・Unofficial）
- **カーネル**: Linux `4.4.302`（`msm8998` / 確認時点 HEAD: `2fdae3530609`）
- **最新リリース（Pre-release）**: [`lineage_lilac_dcm-signed-20261225-r3`](https://github.com/sasaki-takuro/android_device_sony_lilac/releases/tag/lineage_lilac_dcm-signed-20261225-r3)（target: `lineage-24.0-dcm-stable`）
- **構成ライン**: `[Unofficial] [BETA] LineageOS 24.0 Android 17 for SO-02K (lilac_dcm) - 20261219` をベースに、検証用の `lineage-24.0-dcm` から分離して立ち上げた安定版ライン（`lineage-24.0-dcm-stable` / 不要機能の削減・最小構成）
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
- **`yoshino-common` の互換方針**: 実機未所持であり検証できないため、本ツリーの `device/sony/yoshino-common`（MGLRU `min_ttl_ms=1000` 設定 `f075cb4b` や `/dev/cpuctl` + uclamp 移行 `0ab00025` など）は **本ツリーの `kernel/sony/msm8998` および `lilac_dcm`（SO-02K）前提** とし、非 DCM（`G8441` / `lilac_defconfig` 等）・他機種・他カーネルとの互換は対象外としています。
- `/oem` パーティションは使用しません。Sony 公式の SODP OEM バイナリのフラッシュは不要です（ROM ビルドに必要なプロプライエタリバイナリはベンダーツリーに含まれます。モデム等の下層パーティションは純正状態を維持する前提です）。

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
- **追記（Pie下層での動作 / ベース環境・Android 16 検証時点）**:
  - ベース環境（Android 16 検証時点）において、ドコモ純正 Pie（`47.2.B.5.38` / ベースバンド `8998-8998.gen.prodQ-00278-47`）の下層ファームウェア環境でも、ROM側の修正なしに同様に動作（LTE通信・VoLTE通話・Wi-Fi・BT・Camera・NFC）することを確認済み（LineageOS 24.0 では NFC Type B のリーダー読取を確認済み、FeliCa / Type F は未確認。詳細は [docs/verification.md](docs/verification.md) を参照）。

### 3. ターゲット定義・プロパティメモ
- **`BoardConfig.mk`（`lineage_lilac_dcm` / `aicp_lilac_dcm` 分岐）**:
  - `TARGET_BOOTLOADER_BOARD_NAME := SO-02K`
  - `TARGET_OTA_ASSERT_DEVICE := lilac,SO-02K,so-02k,lilac_dcm,lilac_docomo`
  - ※非 `_dcm` の `else` 分岐には `G8441`（`TARGET_BOOTLOADER_BOARD_NAME := G8441`、`TARGET_OTA_ASSERT_DEVICE := lilac,G8441`）が残存。
- **`BUILD_FINGERPRINT`**:
  - `device/sony/lilac/lineage_lilac.mk` の `Sony/G8441/G8441:9/47.2.A.11.228/3311891731:user/release-keys` をそのまま継承（実機 `SO-02K` の `ro.build.fingerprint` でも同値を確認済み）。
- **`system_dcm.prop` / `vendor.prop` / `lineage_lilac_dcm.mk`**:
  - `ro.bpf.kver_override=4.19.0` を設定（実機 `SO-02K` の `getprop ro.bpf.kver_override` でも同値を確認済み）。
  - `device/sony/lilac`（`1deb76e`）にて `lineage_lilac_dcm.mk` の `TARGET_BUILD_VANILLA := true`（Vanilla ビルド固定）および `system_dcm.prop` の `persist.sys.usb.config=mtp`（起動時 ADB 無効・MTP 既定）を設定。
  - `device/sony/lilac`（`2c32f6c`）にて検証用に `vendor.prop` の `debug.hwui.wait_for_gpu_completion=false` を設定（`patches/frameworks_base/0001` は維持）。
  - `device/sony/lilac`（`1282e7b`）および `device/sony/yoshino-common`（`2c41f462`）にて、Android 17 コード上で未参照・既定値重複・完全重複だった表示／EGL／HWUI 系プロパティを削除（`system_dcm.prop`: `debug.renderengine.threaded` / `debug.hwui.use_gpu_pixel_buffers`、`yoshino-common/vendor.prop`: `debug.sf.latch_unsignaled` / `debug.sf.enable_gl_backpressure` / `debug.egl.blobcache_invalid_dirty` / `vendor.gralloc.enable_ubwc` / `debug.gralloc.enable_ubwc`、`yoshino-common/system.prop`: `debug.egl.force_1_4` / `debug.egl.blobcache.invalid` / 重複していた `vendor.display.enable_default_color_mode=1`）。現役の UBWC 無効化（`vendor.gralloc.disable_ubwc=1` / `vendor.gralloc.enable_fb_ubwc=0` / `debug.gralloc.gfx_ubwc_disable=1`）・`ro.zygote.disable_gl_preload=1`・`debug.renderengine.backend=skiagl` は維持。
  - `device/sony/lilac`（`b5ff72f`）にて、`system_dcm.prop` から未参照・重複プロパティ（`sys.hwc_disable_hdr`、`android.hardware.configstore.1.0-service`、`persist.sys.sf.disable_blurs`、`debug.gralloc.enable_fb_ubwc`、および `yoshino-common/system.prop` と重複していた `debug.hwui.renderer`・`debug.renderengine.backend`）を削除。
  - `device/sony/lilac`（`0b718ba`）にて、`system_dcm.prop` に `persist.sys.fuse.passthrough.enable=true` を追加し、Android GKI V2 FUSE Passthrough を有効化。
  - `device/sony/lilac`（`6cad891`）にて、`system_dcm.prop` に `debug.hwui.use_hint_manager=true` および `debug.sf.enable_adpf_cpu_hint=true` を追加し、HWUI / SurfaceFlinger ADPF CPU ヒントセッションを有効化。
- **`overlay`（`power_profile.xml` / `config.xml`）**:
  - `device/sony/lilac`（`da7f053`）にて、`power_profile.xml` の重複していた `bluetooth.controller.voltage`（`3600`）を削除して `3300` に統一し、未参照の旧キー（`cpu.speeds.cluster0/1`、`cpu.active.cluster0/1`、`cpu.awake`）を削除。あわせて `config.xml` から未参照かつ要素数不整合の `config_autoBrightnessLcdBacklightValues` と未参照の `config_screenBrightnessDark` を削除（実機 RRO APK 反映および自動輝度スプライン・目視動作を確認済み）。
  - `device/sony/lilac`（`f439fda`）にて、`power_profile.xml` の旧キー `dsp.audio` / `dsp.video` を Android 17 準拠の `audio` / `video` へリネーム。
  - `device/sony/yoshino-common`（`356e1cf6`）にて、4 GiB RAM 向けに `config_defaultPinnerServiceFiles` から `framework.jar` / `services.jar` / `SystemUI.apk` を除外し、`core-oj.jar` / `core-libart.jar` / `surfaceflinger` のみピン留め維持（約 194 MB の mlock RAM を回収）。
  - `device/sony/lilac`（`982a2e5`）にて、SystemUI overlay から未使用の `quick_settings_*` キーを削除（`config_use_split_notification_shade` は維持）し、未使用の `SettingsGoogle` 静的 overlay と `device.mk` 参照を削除（実機 RRO APK 反映および QS / 設定画面の目視確認済み）。
  - `device/sony/yoshino-common`（`8f825bc7`, `866a18a8`）にて、未使用の `config_scrollBarrierVibePattern`・SystemUI overlay・`YoshinoSetupWizardOverlay` を削除（`8f825bc7`）し、`WifiOverlay` の `config_wifiHardwareSoftapMaxClientCount` をドライバ設定（`gSoftApMaxPeers=10`）と一致する `10` に統一（`866a18a8`、実機 RRO APK および `dumpsys wifi` の `MaximumSupportedClientNumber=10` を確認済み）。

---

## 適用パッチ一覧（`patches/`）
レガシー Linux 4.4 カーネル環境で LineageOS 24.0（Android 17）を起動させるための最小限の互換・ハードニングパッチを `device/sony/lilac/patches/` 配下に格納しています（必須 11 ディレクトリ・計 19 ファイル。個人 UI 好みなどの任意パッチは `patches/optional/` 配下に 1 ファイル分離）。

- **`build_make`**: `sign_target_files_apks` 実行時に `avb_avbtool` が未定義の場合に `avbtool` へフォールバックする修正。
- **`device_qcom_sepolicy-legacy-um`**: `untrusted_app_all` / `isolated_app_all` から `/dev/adsprpc-smd`（`qdsp_device`）および `/dev/msm_npu`（`npu_device`）への直接アクセスを制限する修正。
- **`frameworks_base`**: `hwui` の `debug.hwui.wait_for_gpu_completion` 読み込み、`SettingsProvider` への `def_animator_duration_scale` 追加および独自 `SETTINGS_VERSION` 237→236 無破壊正規化ガード（アニメーション 0% 既定値は overlay 側へ集約）、`CachedAppOptimizer` の `use_compaction` デフォルト無効化、および `CpuTimeInStateCollector` の `/proc/uid_time_in_state` フォールバックを追加（4 パッチ。番号は欠番維持のため `0001`, `0003`, `0007`, `0008`）。
  - **`optional/frameworks_base`**（任意）: `SystemUI` 中央音量オーバーレイ表示（`0006`、1 パッチ。4.4 互換には不要のため任意適用）。
- **`frameworks_native`**: `installd` の `copy_simple_file()` に `copy_file_range()` の `ENOSYS` 時 64 KiB `pread64`/`pwrite64` フォールバックを追加。
- **`frameworks_opt_telephony`**: シングル SIM 端末での `setPreferredDataModem` スキップ（1 パッチ）。
- **`hardware_interfaces`**: `libhealthloop` の `filterPowerSupplyEvents` BPF プログラムから `CRITICAL` フラグを除外、および `StreamIn`（`#if MAJOR_VERSION >= 5`）の `setMicrophoneDirection` / `setMicrophoneFieldDimension` を `Result::NOT_SUPPORTED` 固定に変更（2 パッチ）。
- **`packages_modules_Connectivity`**: Linux 4.4 カーネル向けに、5.4+ カーネルチェックおよび `NetBpfLoad` での BTF ロードのバイパス、`LRU_HASH` の `BPF_MAP_TYPE_HASH` フォールバック、4.19 向け ingress/egress stats プログラムの上限 API の `MAXAPI` 拡張、および `localnet` / `loopback` BPF ringbuf マップ不在時のガード（`0005`）を格納（4 パッチ。番号は欠番維持のため `0001`, `0003`, `0004`, `0005`）。
- **`system_core`**: `init` のレガシーカーネル向けセッションキーリング処理を復元。
- **`system_memory_libmeminfo`**: GPU BPF マップ（`map_gpuMem_gpu_mem_total_map`）不在時の存在チェックガードを追加。
- **`system_vold`**: `is_metadata_wrapped_key_supported` の null チェック追加およびレガシーカーネル向けセッションキーリング処理を復元（2 パッチ）。
- **`system_zygote`**: レガシーカーネルで未対応の capability 境界チェック（`cap_within_bound`）が `EINVAL` を返した際にスキップする修正。

---

## カーネルバックポート・互換実装の詳細（Linux 4.4 / msm8998）
詳細な実装メモ・コミット一覧・制約事項は [docs/kernel-backports.md](docs/kernel-backports.md) に分離しています。

---

## 再現手順（ソース取得・パッチ適用・ビルド）
1. **ベースソースの初期化**（確認時点の `.repo/manifests` `HEAD`: `8f999e2`）:
   ```bash
   repo init -u https://github.com/LineageOS/android.git -b lineage-24.0
   ```
2. **ローカルマニフェスト配置・同期**:
   - `https://github.com/sasaki-takuro/android_device_sony_lilac`（`lineage-24.0-dcm-stable` ブランチ）の `lilac_manifest.xml` を `.repo/local_manifests/lilac.xml` として配置してから `repo sync` を実行します（`github-sony` リモート・5 リポジトリすべて `revision="lineage-24.0-dcm-stable"`）。
   - ※LineageOS 24.0 の `roomservice.py` では `aosp-` 以外の `remote` が無視され `LineageOS/` 固定となるため、`lineage.dependencies` は削除済みです。`lilac_manifest.xml` を使用してください。
   ```bash
   mkdir -p .repo/local_manifests
   # lilac_manifest.xml を .repo/local_manifests/lilac.xml に配置
   repo sync
   ```
3. **パッチ適用（必須 11 ディレクトリ・計 19 ファイル）**:
   ```bash
   git -C build/make am "$PWD"/device/sony/lilac/patches/build_make/*.patch
   git -C device/qcom/sepolicy-legacy-um am "$PWD"/device/sony/lilac/patches/device_qcom_sepolicy-legacy-um/*.patch
   git -C frameworks/base am "$PWD"/device/sony/lilac/patches/frameworks_base/*.patch
   git -C frameworks/native am "$PWD"/device/sony/lilac/patches/frameworks_native/*.patch
   git -C frameworks/opt/telephony am "$PWD"/device/sony/lilac/patches/frameworks_opt_telephony/*.patch
   git -C hardware/interfaces am "$PWD"/device/sony/lilac/patches/hardware_interfaces/*.patch
   git -C packages/modules/Connectivity am "$PWD"/device/sony/lilac/patches/packages_modules_Connectivity/*.patch
   git -C system/core am "$PWD"/device/sony/lilac/patches/system_core/*.patch
   git -C system/memory/libmeminfo am "$PWD"/device/sony/lilac/patches/system_memory_libmeminfo/*.patch
   git -C system/vold am "$PWD"/device/sony/lilac/patches/system_vold/*.patch
   git -C system/zygote am "$PWD"/device/sony/lilac/patches/system_zygote/*.patch
   ```
   任意パッチ（個人 UI 好み・`SystemUI` 中央音量オーバーレイ）を適用する場合のみ:
   ```bash
   git -C frameworks/base am "$PWD"/device/sony/lilac/patches/optional/frameworks_base/*.patch
   ```
4. **ビルド（例）**:
   ```bash
   source build/envsetup.sh
   lunch lineage_lilac_dcm-cp2a-userdebug
   m bacon
   ```

---

## 動作確認状況（Beta）
実機検証ログ・未確認項目・BPF/eBPF 監査結果の詳細は [docs/verification.md](docs/verification.md) に分離しています。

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
  - Sony Yoshino プラットフォーム（`yoshino-common` / `lilac`）向けデバイスツリーおよびベンダーブロブのメンテナンス / Maintaining `yoshino-common` / `lilac` device trees and vendor blobs for the Sony Yoshino platform
- **[justinlin099 (Justin Lin)](https://github.com/justinlin099) 氏**
  - ベースカーネル `4.4.302-JustinLin099`、[`justinlin099/android_kernel_sony_msm8998`](https://github.com/justinlin099/android_kernel_sony_msm8998) の cherry-pick / 抽出元コミット、および Xperia XZ1 Compact (Lilac / SO-02K) 向けデバイスツリー・ベンダーブロブの構築と公開 / Base kernel `4.4.302-JustinLin099`, cherry-picked/extracted commits from `justinlin099/android_kernel_sony_msm8998`, and device/vendor trees for Xperia XZ1 Compact (Lilac / SO-02K)
- **Sony Open Devices プロジェクトおよび Xperia 開発コミュニティの皆様**
  - Sony Open Devices Project and the Xperia development community
