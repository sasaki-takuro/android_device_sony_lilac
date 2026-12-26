# [Discontinued / Unofficial] Sony Xperia XZ1 Compact (SO-02K) を Android 15 化するビルド設定・手順書（BlissRoms 18.7 ベース / 国内VoLTE対応）

> **⚠️ Discontinued（開発終了）**
> 本ブランチ（`bliss-15-dcm`）はビルド記録としてのアーカイブ公開です。今後の更新予定はありません。

## これは何？
NTTドコモ版 Xperia XZ1 Compact (SO-02K) に **Android 15 (BlissRoms 18.7 / 非公式・Unofficial)** を導入し、日本国内の **VoLTE 通話やデータ通信を正常に利用可能とするための非公式デバイスツリー・ビルド手順書** です。

- **対象端末**: Xperia XZ1 Compact（NTTドコモ SO-02K）
- **ベースOS**: BlissRoms 18.7（`v18.7-stable-voyager` / Android 15）
- **主な特徴**: ドコモ回線・au回線での国内 VoLTE 通話およびデータ通信の動作を維持、SO-02K 固有プロパティ群（`ro.semc.*` 等）の完全復元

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
- **アンロック状態**:
  * ブートローダーアンロック（BLU）済みであること。
    ```bash
    $ fastboot getvar unlocked
    unlocked: yes
    ```
  * Android 起動時のプロパティ値:
    * `ro.boot.flash.locked`: `0`
    * `ro.boot.verifiedbootstate`: `orange`
- **プロダクト判定とアサート正規化**:
  * グローバル共通ツリーに引きずられた `G8441` の誤認を排除するため、`TARGET_BOOTLOADER_BOARD_NAME := SO-02K` に正規化し、インストールアサート対象を `lilac`, `SO-02K`, `so-02k`, `lilac_dcm`, `lilac_docomo` に統一しています。
- **起動時警告画面の描画乱れ対策（xfl 書き戻し）**:
  * アンロック作業時に流し込んだ改変イメージ（`xfl-o77.mbn` 等）をそのまま残していると、起動時のアンロック警告（鍵アイコン）の表示が化けて乱れます。アンロック完了後はバックアップしておいた元の純正 `xfl` を書き戻す必要があります。

---

## 主な改修・適用内容

1. **ドコモ（SO-02K）固有プロパティの分離と適用**:
   * グローバル用プロパティ（`system.prop`）を汚さず、ドコモ専用定義として `system_dcm.prop` を分離。
   * `ro.semc.version.*`、`ro.semc.product.*`、`ro.somc.*` などの実機パラメータを正確に投入。
2. **SELinux ポリシーの修正（yoshino-common 側）**:
   * `vendor_init.te` を改修し、`/vendor/build.prop` からのプロパティ読み込み時に `semc_version_prop`、`semc_product_prop`、`somc_oem_prop` への `set_prop` 権限を付与して拒否（denial）を解消。
   * `vold_prepare_subdirs.te` に `sys_admin` 権限を追加し、ユーザーデータサブディレクトリ作成時の権限拒否を解消。
3. **アサートおよびターゲット名正規化**:
   * 機種判定から `G8441` を排除し、`SO-02K` 向けターゲット（`bliss_lilac_dcm`）として統一。
4. **モデム書き換え機能・サービスのオミット**:
   * 不意のベースバンド書き換えや競合を防ぐため、`sony-modem-switcher` サービスの自動起動停止および `OpenCustomizationSelector`（モデム切り替え機能）をオミット・無効化。
5. **KernelSU（KernelSU Next）のデフォルト非搭載**:
   * ビルド時に `WITH_KSU=true` を明示しない限りカーネル組み込みを行わない構成とし、標準リリースではオミット（標準のクリーンなカーネル状態を維持）。
6. **カーネル 4.4 機能バックポート・ハードニング（`kernel/sony/msm8998`）**:
   * `cgroup v2 freezer`（`cgroup.freeze`）・`BINDER_FREEZE` / `BINDER_GET_FROZEN_INFO`・oneway spam 検出・`binderfs`（SELinux `genfs` 対応、`CONFIG_ANDROID_BINDERFS=y`）をバックポート。
   * PSI（Pressure Stall Information）有効化・in-kernel LMK 無効化および `lmkd` 向け `vmstat` / `/proc/<pid>/status` 出力拡張。
   * TCP BBR 輻輳制御・FQ qdisc デフォルト化、`clsact` qdisc / `NET_EGRESS`、`qcacld-3.0` WPA3 SoftAP（RSNXE EID 244）および PMF 修正。
   * ストック CPU/GPU 電圧・CPR・周波数テーブル復元、`clearpad` タッチ / `fpc1145` 指紋ウェイク修正、`pstore`/`pmsg` 拡張、`cpuset_v2_mode`、`memfd` future-write sealing、ION キャッシュ操作境界検証、defconfig ハードニング（`ARCH_MMAP_RND_BITS=24`、`MODULE_SIG_FORCE`、`BPF_UNPRIV_DEFAULT_OFF`、未使用 Netfilter / PPP / L2TP / CoreSight / F2FS / I/O スケジューラ無効化等）。
   * ※ eBPF 4.19 バックポート / `ro.bpf.kver_override=4.19.0` / `packages/modules/Connectivity` BPF 互換パッチ / BTF は、Android 15 の `NetBpfLoad` が Linux 4.4 のまま動作するため意図的に対象外としています。
7. **デバイス設定・電源・SELinux ハードニング（`yoshino-common` / `lilac`）**:
   * `ueventd.rc` による TA パーティション権限設定、`fstab.yoshino` UFS ストレージ寿命参照先指定、`WifiOverlay` の WPA3-SAE SoftAP 有効化、`ro.vendor.sensors.smd=true`（Deep Doze）、既定起動 ADB 無効化、`loglevel=4` / `oops=panic` / QCOM download mode 無効化、不要 init RC エントリ整理。
   * `cpuset` マスクのサーマルホットプラグ順整合・`schedtune.boost` 初期値同期、`powerhint.json` 整理（GPU 180MHz・`LAUNCH` 2s・`AUDIO_STREAMING_LOW_LATENCY`・`LOW_POWER` 追加・no-op 削除）、`power_profile.xml` への `cpu.scaling_step_power` 追加。
   * SELinux / 権限ハードニング（`hwbinder`/`vndbinder` および `ion_device` への `allowxperm` / `neverallowxperm` 制限、FastRPC `qdsp`/`xdsp`/`dsp` への `neverallow`、debugfs `0750`・センサノード `0660`・未使用 init/debugfs/kgsl ルール整理）。
   * ※ SoftAP 既定動作注記: `WifiOverlay` で `config_wifi_softap_sae_supported=true` を有効化したことにより、未構成・新規初期化時のテザリング既定セキュリティは WPA2-PSK から WPA2/WPA3 トランジションモード（`SECURITY_TYPE_WPA3_SAE_TRANSITION`）へ変更されます。既存の保存済み設定は維持され、設定画面から WPA2-Personal / WPA3-Personal / WPA2+WPA3 を引き続き選択可能です。

---

## BlissRoms 18.7 ビルド再現手順

### 1. ワークスペースの初期化
```bash
mkdir -p ~/bliss15
cd ~/bliss15
repo init -u https://github.com/BlissRoms/stable_releases.git -b refs/tags/v18.7-stable-voyager --git-lfs
```

### 2. ローカルマニフェストの配置
本リポジトリに含まれる再現用マニフェストを取得して配置します。
```bash
mkdir -p .repo/local_manifests
curl -sL https://raw.githubusercontent.com/sasaki-takuro/android_device_sony_lilac/bliss-15-dcm/lilac_manifest.xml -o .repo/local_manifests/lilac.xml
```

### 3. ソースコードの同期
```bash
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

### 4. ビルドシステムおよびフレームワークへのパッチ適用
`device/sony/lilac/patches/` 配下に格納されている 19 個の必須パッチ（12 リポジトリ）を適用します。
```bash
# build/make
git -C build/make am ${PWD}/device/sony/lilac/patches/build_make/*.patch

# build/soong
git -C build/soong am ${PWD}/device/sony/lilac/patches/build_soong/*.patch

# device/qcom/sepolicy-legacy-um
git -C device/qcom/sepolicy-legacy-um am ${PWD}/device/sony/lilac/patches/device_qcom_sepolicy-legacy-um/*.patch

# frameworks/base
git -C frameworks/base am ${PWD}/device/sony/lilac/patches/frameworks_base/*.patch

# frameworks/native
git -C frameworks/native am ${PWD}/device/sony/lilac/patches/frameworks_native/*.patch

# frameworks/opt/telephony
git -C frameworks/opt/telephony am ${PWD}/device/sony/lilac/patches/frameworks_opt_telephony/*.patch

# hardware/interfaces
git -C hardware/interfaces am ${PWD}/device/sony/lilac/patches/hardware_interfaces/*.patch

# hardware/qcom-caf/msm8998/media
git -C hardware/qcom-caf/msm8998/media am ${PWD}/device/sony/lilac/patches/hardware_qcom-caf_msm8998_media/*.patch

# packages/modules/Wifi
git -C packages/modules/Wifi am ${PWD}/device/sony/lilac/patches/packages_modules_Wifi/*.patch

# system/core
git -C system/core am ${PWD}/device/sony/lilac/patches/system_core/*.patch

# system/memory/libmeminfo
git -C system/memory/libmeminfo am ${PWD}/device/sony/lilac/patches/system_memory_libmeminfo/*.patch

# system/vold
git -C system/vold am ${PWD}/device/sony/lilac/patches/system_vold/*.patch
```

### 5. ビルド実行
Vanilla ビルド（GApps なし）を生成する手順は以下の通りです。
```bash
source build/envsetup.sh
lunch bliss_lilac_dcm-bp1a-userdebug
m blissify
```

※ `blissify` ラッパーコマンドを使用する場合は `blissify -v lilac_dcm` でも同等の Vanilla ビルドを実行できます。

---

## 適用パッチ一覧（概要）
- **`build_make`**:
  * `avb_avbtool` が存在しない環境で `avbtool` へフォールバックさせる修正。
- **`build_soong`**:
  * Soong 定義イメージを使用しない場合に `fsgen` の内部モジュール生成をスキップする修正。
  * `gen_build_prop.py` による `ro.bliss.device` プロパティ出力を抑止する修正。
- **`device_qcom_sepolicy-legacy-um`**:
  * `untrusted_app` / `isolated_app` からの `qdsp_device` / `npu_device` 直接アクセスを制限する修正（`lilac` 側 `untrusted_app_hardening.te` の `neverallow` と対）。
- **`frameworks_base`**:
  * `debug.hwui.wait_for_gpu_completion` プロパティの読み込みをサポート（描画完了同期待ちによる競合回避）。
  * ウィンドウ、トランジション、および Animator アニメーションスケールの初期値を 0 倍（無効化）に設定。
  * SystemUI における音量ダイアログ（ボリュームオーバーレイ）のセンタリング表示対応。
  * `Start dispatching broadcast to app when it's really ready` コミットのリバート（ブロードキャスト配送の待機デッドロックによる起動ループ回避）。
  * `CachedAppOptimizer` の `use_compaction` 既定値を無効化。
  * `CpuPowerStatsCollector` で BPF 非対応環境向けに `/proc/uid_time_in_state` フォールバックを追加。
- **`frameworks_native`**:
  * `SurfaceFlinger` の `captureScreenshot` における `RenderArea` 参照の解放後使用（Use-After-Free）を修正。
- **`frameworks_opt_telephony`**:
  * シングル SIM 端末における不要な `setPreferredDataModem` 呼び出しをスキップ。
  * レガシー HAL との互換性維持のための `RadioState` マッピング修正。
- **`hardware_interfaces`**:
  * Audio HAL `StreamIn` の microphone direction / field dimension で `NOT_SUPPORTED` を返却。
- **`hardware_qcom-caf_msm8998_media`**:
  * `OMX.qti.audio.decoder.alac.sw` 登録および linear HEVC 10bit->8bit dither オプション追加。
- **`packages_modules_Wifi`**:
  * レガシー Wi-Fi チップセット非対応による `getCachedScanData failed (code 4)` の頻回なログ出力を抑止。
- **`system_core`**:
  * `init` における `SPOOF_SAFETYNET` を無効化（`-DSPOOF_SAFETYNET=0`）し、ブートローダー状態プロパティの改変を防止。
- **`system_memory_libmeminfo`**:
  * `/sys/fs/bpf/map_gpuMem_gpu_mem_total_map` 不在時の事前スキップ（Linux 4.4 環境での不要な BPF エラー抑止）。
- **`system_vold`**:
  * `is_metadata_wrapped_key_supported()` における `metadata` fstab エントリの NULL チェック追加。

---

## クレジット・謝辞 (Credits & Acknowledgments)

本環境およびビルド設定は、オープンソース開発者およびコミュニティの多大な成果に基づいています。素晴らしいベースを維持・公開してくださっている皆様に深く敬意と感謝を表します。

Special thanks to all the upstream developers and communities whose dedicated work made this project possible:

- **[BlissRoms Project](https://github.com/BlissRoms)**
  * カスタマイズ性に優れた Android 15 ベース ROM 本体の提供 / Providing the feature-rich Android 15 ROM base
- **[LineageOS Project](https://github.com/LineageOS)**
  * Android オープンソースカスタムROMの強固な基盤システムの提供 / Providing the solid foundation of the open-source Android platform
- **[AICP (Android Ice Cold Project)](https://github.com/AICP)**
  * カスタマイズ機能および各種パッチの提供 / Providing customization features and patches
- **[justinlin099 (Justin Lin)](https://github.com/justinlin099) 氏**
  * Xperia XZ1 Compact (Lilac / SO-02K) 向けデバイスツリーの構築・メンテナンスおよび成果の公開 / Maintaining and sharing device trees for Xperia XZ1 Compact (Lilac / SO-02K)
- **[sunplex07](https://github.com/sunplex07) 氏**
  * msm8998 / Xperia XZ1 Compact (Lilac) 向けカーネルバックポート・DTS/ドライバ修正の公開 / Publishing msm8998 / lilac kernel backports and DTS/driver fixes
- **Sony Open Devices プロジェクトおよび Xperia 開発コミュニティの皆様**
  * Sony Open Devices Project and the Xperia development community
