# [Unofficial] Sony Xperia XZ1 Compact (SO-02K) を Android 16 化するビルド設定・手順書（Project Sakura 16.3 / LineageOS 23.2 ベース / 国内VoLTE・SELinux Enforcing対応）

## これは何？
NTTドコモ版 Xperia XZ1 Compact (SO-02K) に **Android 16 (Project Sakura 16.3 / LineageOS 23.2 ベース / 非公式・Unofficial)** を導入し、日本国内の **VoLTE 通話・データ通信・カメラ（SELinux Enforcing 維持）を正常に利用可能とするための非公式デバイスツリー・ビルド手順書** です。

- **対象端末**: Xperia XZ1 Compact（NTTドコモ SO-02K）
- **ベースOS**: Project Sakura 16.3（LineageOS 23.2 / Android 16 ベース / Linux 4.4.302）
- **主な特徴**: ドコモ回線・au回線での国内 VoLTE 通話およびデータ通信の動作を維持、SO-02K 固有プロパティ群（`ro.semc.*` 等）の適用、SELinux Enforcing 対応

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
- **実機で確認されている正常値**:
  - ベースバンドバージョン: `8998-8998.gen.prodQ-00197-47`
    ```bash
    $ adb shell getprop gsm.version.baseband
    8998-8998.gen.prodQ-00197-47
    ```
- **動作確認済み SIM（実機検証実績）**:
  - **mineo（ドコモプラン / Dプラン）**: 物理 SIM にて通話（VoLTE）・データ通信の正常動作を確認
  - **IIJmio（タイプA / au回線）**: 物理 SIM にて通話（VoLTE）・データ通信の正常動作を確認
- **追記（Pie下層での動作）**:
  - ドコモ純正 Pie（`47.2.B.5.38` / ベースバンド `8998-8998.gen.prodQ-00278-47`）の下層ファームウェア環境でも、ROM側の修正なしに同様に動作（LTE通信・VoLTE通話・Wi-Fi・BT・Camera・NFC）することを確認済み。

### 3. ブートローダーとアンロック状態
- **アンロック状態**:
  - ブートローダーアンロック（BLU）済みであること。
    ```bash
    $ fastboot getvar unlocked
    unlocked: yes
    ```
  - Android 起動時のプロパティ値:
    - カーネル引数（`/proc/cmdline`）: `androidboot.verifiedbootstate=orange`
    - 起動時 `getprop`（`system/core/init/property_service.cpp` の `SetSafetyNetProps()` により上書き）: `ro.boot.flash.locked=1`、`ro.boot.verifiedbootstate=green`（`ro.debuggable=0` 等も同様）
- **プロダクト判定とアサート正規化**:
  - `lineage_lilac_dcm`（および `aicp_lilac_dcm`）分岐にて `TARGET_BOOTLOADER_BOARD_NAME := SO-02K`、`TARGET_OTA_ASSERT_DEVICE := lilac,SO-02K,so-02k,lilac_dcm,lilac_docomo` に設定しています（非 `_dcm` 分岐および `lineage_lilac.mk` の `BUILD_FINGERPRINT` には `G8441` が残存）。
- **起動時警告画面の描画乱れ対策（xfl 書き戻し）**:
  - アンロック作業時に流し込んだ改変イメージ（`xfl-o77.mbn` 等）をそのまま残していると、起動時のアンロック警告（鍵アイコン）の表示が化けて乱れます。アンロック完了後はバックアップしておいた元の純正 `xfl` を書き戻す必要があります。

---

## 主な改修・適用内容

1. **ドコモ（SO-02K）固有プロパティの分離と適用**:
   - `lineage_lilac_dcm` では `system_dcm.prop` を使用し、`ro.semc.version.*`、`ro.semc.product.*`、Kernel 4.4 互換プロパティ（`ro.bpf.kver_override=4.19.0`）、および既定 USB 構成（`persist.sys.usb.config=mtp`）等を配置（未使用の `ro.incremental.enable` は削除済み）。
   - `ro.somc.customerid`、`ro.cst.prm`、`ro.semc.version.cust*`、`ro.semc.spn.*`、`ro.com.nttdocomo.videocall` は共通の `vendor.prop` に配置。また `system.prop` にも Kernel 4.4 / RenderEngine 互換プロパティを追記済み。
2. **SELinux `Enforcing` モードでのカメラ動作対応**:
   - `AT_SECURE` 環境下で `LD_PRELOAD` / `LD_LIBRARY_PATH` が無効化されても動作するよう、`vendor.somc.hardware.camera.provider@1.0-service` に `RUNPATH=/vendor/lib/cama15` と `NEEDED`（`libsensorfix.so`）、`libcacao_process_ctrl_gateway.so` に `NEEDED`（`libsonypiecompat.so`）を `patchelf` で埋め込み（`cacaoserver` 本体バイナリには `RUNPATH` / `libsonypiecompat.so` なし）。
   - `cama15/libc++.so` は標準の `/vendor/lib/libc++.so` へ統一するため同梱および `LD_PRELOAD` から削除済み（`cama15/libutils.so`・`libui.so` は維持）。
   - `hal_camera_somc.te` / `lilac_enforcing.te` へ必要な権限（`fwk_sensor_service`、`hal_graphics_allocator` 等）を追加。
3. **SELinux ポリシーの修正（`yoshino-common` 側）**:
   - `vendor_init.te` を改修し、`/vendor/build.prop` からのプロパティ読み込み時に `semc_version_prop`、`semc_product_prop`、`somc_oem_prop` への `set_prop` 権限を付与して拒否（denial）を解消。
   - Project Sakura 16.3 の Enforcing 運用に必要な権限ルール（`lilac_enforcing.te`）を維持しつつ、不要な広範権限（`vendor_init` の `device:file create` 等）を削除。
4. **初期ブート時の ADB 無効化およびプロダクト設定整理**:
   - `yoshino-common` の `system.prop` におけるデフォルトブート時 ADB 有効化プロパティ（`persist.service.adb.enable=1` 等）をコメントアウトし、`system_dcm.prop` に `persist.sys.usb.config=mtp` を設定して、開発者向けオプションから明示的に有効化するまで ADB が立ち上がらない構成に変更。
   - `lineage_lilac_dcm.mk` に `WITH_GMS := false`（Vanilla 構成）を設定し、`lineage_lilac.mk` に Project Sakura 向けフラグ（`TARGET_SUPPORTS_BLUR := false`、`TARGET_FACE_UNLOCK_SUPPORTED := false`）を維持。未使用の `lineage.dependencies` は削除済み。
5. **アサートおよびターゲット名正規化**:
   - `lineage_lilac_dcm`（および `aicp_lilac_dcm`）分岐を `SO-02K` 向けターゲット・アサート 5 項目（`lilac`, `SO-02K`, `so-02k`, `lilac_dcm`, `lilac_docomo`）に設定（非 `_dcm` 分岐および `BUILD_FINGERPRINT` には `G8441` が残存）。
6. **モデム書き換え機能・サービスのオミット**:
   - 不意のベースバンド書き換えや競合を防ぐため、`sony-modem-switcher` サービスの自動起動停止および `OpenCustomizationSelector`（モデム切り替え機能）をオミット・無効化（※`XperiaParts` 側の `DeviceSettingsFragment.java` には `com.sonymobile.customizationselector` を参照する設定 UI の記述が残存）。
7. **KernelSU の非搭載**:
   - カーネルツリーから `drivers/kernelsu` の組み込みを削除し、標準のクリーンなカーネル状態を維持（※`BoardConfig.mk` 等に `WITH_KSU=true` 時の条件分岐は残存、`TARGET_KERNEL_ADDITIONAL_FLAGS +=` 追記形式へ修正済み、既定は無効）。
8. **カメラ HAL (`libsensorfix.so`) の HIDL 通信耐性強化（初回黒画面・SIGABRT 修正）**:
   - HIDL 呼び出し戻り値（`.isOk()`）を検証し、`getDefaultSensor` 等ではトランスポートエラー（`!ret.isOk()`）時に `ISensorManager` を再取得して再試行するよう修正（`enableSensor` では `!r.isOk()` 時に `-EIO` を返却）。初回起動時の黒画面や `vendor.somc.hardware.camera.provider@1.0-service` の `SIGABRT` 対策として適用。
9. **Adreno 540（MSM8998）向け Android 16 RenderEngine 描画安定化**:
   - `debug.renderengine.threaded=false`、`debug.renderengine.graphite=false`、`persist.sys.sf.disable_blurs=1`、`debug.hwui.use_gpu_pixel_buffers=false` および `SettingsProvider` でのアニメーションスケール 3 項目初期値 `0%` 固定により、`kgsl-3d0` の GPU フォールトや画面乱れの抑止・安定化を図る（※`init` の `SetSafetyNetProps()` により実機 `getprop ro.debuggable` は `0` となる一方、上記 `debug.*` の値自体は実機へ反映済み）。
10. **Linux 4.4 カーネル向け `epoll_pwait2` システムコールバックポート**:
    - Android 16 ユーザー空間（ART / bionic 等）が要求する `epoll_pwait2`（システムコール番号 441）を `kernel/sony/msm8998` へバックポートし、`tv_sec` オーバーフロー修正および arm64 compat（32bit）向け ABI 接続を適用。
11. **Project Sakura 固有設定・`XperiaParts` の日本語（`values-ja`）ローカライズおよび Android 16 Edge-to-Edge 表示崩れ修正**:
    - `packages/apps/SakuraSettings`（`sakura_strings.xml` / `sakura_arrays.xml` / `sakura_plurals.xml`）、`packages/apps/Settings`（Sakura 追加文字列・複数形）、および `XperiaParts`（`values` 25 件中 23 件）に日本語リソース（`values-ja`）を追加。
    - `XperiaParts`（`DeviceSettingsActivity`）に `WindowInsets`（`systemBars` / `displayCutout`）のパディング適用を追加し、Android 16 でのステータスバー・ナビゲーションバーとの重なり（表示崩れ）を解消。
12. **初期セットアップウィザード（`SetupWizard`）のコンパクト画面向けレイアウト最適化**:
    - SO-02K の論理画面高さ（640dp）でようこそ画面やジェスチャー設定が 1 画面に収まるよう、ロゴ・アニメーション表示上限と文字・余白寸法を最適化。
13. **Linux 4.4 カーネル向け eBPF 4.19 相当バックポート・BPF テザリング基盤および BTF 整理**:
    - `kernel/sony/msm8998` に `BPF_PROG_TYPE_CGROUP_SOCK_ADDR`、`BPF_MAP_TYPE_LPM_TRIE`、`BPF_MAP_TYPE_RINGBUF`、`BPF_MAP_FREEZE`、`BPF_PROG_QUERY`、各種 ID/FD API、`bpf_skb_adjust_room` / `bpf_skb_load_bytes_relative` / `bpf_ktime_get_boot_ns` ヘルパーおよびメモリ安全性・ABI 修正をバックポート。
    - BPF テザリングオフロード基盤として `clsact` qdisc / `NET_EGRESS` フック、`rmnet_data` の `mac_header` 修正、`ctnetlink` の `IPS_DYING` 設定を適用。
    - `CONFIG_DEBUG_INFO_BTF` は無効化し、`NetBpfLoad` 側の `BPF_BTF_LOAD` は `packages_modules_Connectivity` パッチ（`0005`）でバイパス。
14. **Linux 4.4 カーネル向け `cgroup v2 freezer`・`binderfs`・PSI 駆動 `lmkd`・TCP BBR のバックポートと安定化**:
    - Android 16 のアプリ凍結機構向けに `cgroup.freeze`、`BINDER_FREEZE` / `BINDER_GET_FROZEN_INFO`、`BR_TRANSACTION_PENDING_FROZEN`、`oneway` スパム検知（`BR_ONEWAY_SPAM_SUSPECT`）および Binder / `cgroup v2 freezer` の脆弱性・デッドロック修正をバックポート。
    - `CONFIG_ANDROID_BINDERFS`（`/dev/binderfs/binder_logs/stats` 出力）および SELinux `genfs`（`binder`）サポート、`memfd` の `F_SEAL_FUTURE_WRITE`、`ion_pages_cache_ops()` 境界検証を適用（`msm8998` カーネルテキストサイズ制限のため `CONFIG_FTRACE` は無効化）。
    - インカーネル LMK を無効化して **PSI 駆動 `lmkd`** へ移行し、PSI 各種修正および `/proc/vmstat`・`/proc/<pid>/status` 互換フィールドをバックポート。あわせて TCP BBR 輻輳制御（既定 qdisc: FQ）の統計・診断修正を適用。
15. **TA（Trim Area）パーティション権限設定と `ueventd.rc` 配置正規化（`yoshino-common` 側）**:
    - `ueventd.rc` にて `/dev/block/platform/soc/1da4000.ufshc/by-name/TA` に `0770`（`oem_2997`）を設定し、SELinux `Enforcing` 環境下で `tad` および `miscta` HAL が正常稼働するよう修正。
    - `ueventd.rc` の配置先を旧 `/vendor/ueventd.rc` から `/vendor/etc/ueventd.rc` へ移動。
16. **上流移植ツリー（sunplex07 氏）からのカーネル改善コミット取り込み**:
    - [sunplex07](https://github.com/sunplex07) 氏の Yoshino プラットフォーム向けカーネルツリーより、`clearpad` タッチパネルの復帰・ウェイクタッチ改善、`msm8998` GPU CPR 電圧・バス・OPP 調整、`mdss`、`qcacld-3.0` 等の改善コミットを取り込み（cherry-pick）適用。
17. **電源・サーマル・cpuset・ストレージ・Doze・基本安定性の改善**:
    - カーネル側ではストック CPU 電圧・CPR・mem-acc 閾値復元、`CONFIG_PM_WAKELOCKS_GC=y`、`CONFIG_DEBUG_ALIGN_RODATA` 無効化、`leds-qpnp` / `mmc/slot-gpio` ログ抑止、`cpuset_v2_mode` 補完を適用。
    - デバイス側では `/dev/cpuset` をサーマルホットプラグ順と整合（`foreground`/`foreground_window=0-5`、旧 `init.lilac-cpuset.{rc,sh}` および `lilac_cpuset.te` 削除）、`top-app/schedtune.boost=1`、`powerhint.json` / PowerHAL 整理（GPU 最小 180MHz、`LAUNCH` 2s、`AUDIO_STREAMING_LOW_LATENCY` / `LOW_POWER` 対応、PowerHAL rc の `vendor.audio-hal` 修正）、`ro.vendor.sensors.smd=true`（Deep Doze 用 SMD 有効化）、UFS `sysfs_path` 設定、`loglevel=4` / `printk.devkmsg=ratelimit` を適用。
18. **SELinux・DAC・カーネル設定ハードニング**:
    - カーネル: `CONFIG_MODULE_SIG_FORCE=y`、`CONFIG_BPF_UNPRIV_DEFAULT_OFF=y`、`CONFIG_ARCH_MMAP_RND_BITS=24`、`CONFIG_SECURITY_DMESG_RESTRICT=y`、`oops=panic`、`msm_poweroff.download_mode=0` を設定し、不要機能（BTF・KSM・F2FS・ECRYPT_FS・L2TP・PPP・CoreSight・USB QDSS・FIOPS/ZEN 等）を無効化。
    - SELinux / DAC / init RC: `binder_xperm.te`・`ion_xperm.te` による ioctl 制限、`untrusted_app_hardening.te` および `device/qcom/sepolicy-legacy-um` パッチによる FastRPC（`qdsp_device`/`npu_device`）制限、`/sys/kernel/debug` の `0750` 化、ToF/RGBC-IR ノードの `0660` 化、非標準 TCP 5555 ADB トリガや不要な RC・SEPolicy ルールの削除を実施。
19. **WPA3 SoftAP 対応・CPU バッテリー統計復旧・メディア修正**:
    - **WPA3 SoftAP**: `qcacld-3.0` での RSNXE（EID 244）保持・転送対応および `WifiOverlay` の `config_wifi_softap_sae_supported=true` を適用。
    - **CPU バッテリー統計**: `power_profile.xml` へ `cpu.scaling_step_power`（`policy0` / `policy4`）を追加し、`frameworks/base` の `CpuPowerStatsCollector` へ `/proc/uid_time_in_state` フォールバックを適用。
    - **メディア**: `hardware/qcom-caf/msm8998/media` に `OMX.qti.audio.decoder.alac.sw` 登録および linear HEVC dither オプトイン修正（`vendor.vidc.dec.dither_linear`）を追加。

---

## Project Sakura 16.3 ビルド再現手順

### 1. ワークスペースの初期化
```bash
mkdir -p ~/sakura16
cd ~/sakura16
repo init -u https://github.com/ProjectSakura/android.git -b 16.3 --git-lfs
```

### 2. ローカルマニフェストの配置
本リポジトリに含まれる再現用マニフェストを取得して配置します。
```bash
mkdir -p .repo/local_manifests
curl -sL https://raw.githubusercontent.com/sasaki-takuro/android_device_sony_lilac/sakura-16.3-dcm/lilac_manifest.xml -o .repo/local_manifests/lilac.xml
```

### 3. ソースコードの同期
```bash
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

### 4. ビルドシステムおよびフレームワークへのパッチ適用
`device/sony/lilac/patches/` 配下に格納されている 18 リポジトリ・計 36 個のパッチを適用します。
```bash
# bootable/recovery
git -C bootable/recovery am ${PWD}/device/sony/lilac/patches/bootable_recovery/*.patch

# build/make
git -C build/make am ${PWD}/device/sony/lilac/patches/build_make/*.patch

# build/soong
git -C build/soong am ${PWD}/device/sony/lilac/patches/build_soong/*.patch

# device/qcom/sepolicy-legacy-um
git -C device/qcom/sepolicy-legacy-um am ${PWD}/device/sony/lilac/patches/device_qcom_sepolicy-legacy-um/*.patch

# frameworks/base
git -C frameworks/base am ${PWD}/device/sony/lilac/patches/frameworks_base/*.patch

# frameworks/opt/telephony
git -C frameworks/opt/telephony am ${PWD}/device/sony/lilac/patches/frameworks_opt_telephony/*.patch

# hardware/interfaces
git -C hardware/interfaces am ${PWD}/device/sony/lilac/patches/hardware_interfaces/*.patch

# hardware/qcom-caf/msm8998/media
git -C hardware/qcom-caf/msm8998/media am ${PWD}/device/sony/lilac/patches/hardware_qcom-caf_msm8998_media/*.patch

# packages/apps/SakuraSettings
git -C packages/apps/SakuraSettings am ${PWD}/device/sony/lilac/patches/packages_apps_SakuraSettings/*.patch

# packages/apps/Settings
git -C packages/apps/Settings am ${PWD}/device/sony/lilac/patches/packages_apps_Settings/*.patch

# packages/apps/SetupWizard
git -C packages/apps/SetupWizard am ${PWD}/device/sony/lilac/patches/packages_apps_SetupWizard/*.patch

# packages/modules/CellBroadcastService
git -C packages/modules/CellBroadcastService am ${PWD}/device/sony/lilac/patches/packages_modules_CellBroadcastService/*.patch

# packages/modules/Connectivity
git -C packages/modules/Connectivity am ${PWD}/device/sony/lilac/patches/packages_modules_Connectivity/*.patch

# packages/modules/Wifi
git -C packages/modules/Wifi am ${PWD}/device/sony/lilac/patches/packages_modules_Wifi/*.patch

# prebuilts/build-tools (Arch Linux 等でホストの date / tar を使用する場合)
git -C prebuilts/build-tools am ${PWD}/device/sony/lilac/patches/prebuilts_build-tools/*.patch

# system/memory/libmeminfo
git -C system/memory/libmeminfo am ${PWD}/device/sony/lilac/patches/system_memory_libmeminfo/*.patch

# system/vold
git -C system/vold am ${PWD}/device/sony/lilac/patches/system_vold/*.patch

# vendor/lineage
git -C vendor/lineage am ${PWD}/device/sony/lilac/patches/vendor_lineage/*.patch
```

### 5. ビルド実行
```bash
source build/envsetup.sh
lunch lineage_lilac_dcm-bp4a-userdebug
m bacon
```

---

## 適用パッチ一覧（概要）
- **`bootable_recovery`** (1):
  - `0001`: リカバリ画面上のビルドバージョン表示で Sakura バージョンプロパティへフォールバックする修正。
- **`build_make`** (2):
  - `0001`: `avb_avbtool` が存在しない環境で `avbtool` へフォールバックさせる修正。
  - `0002`: `releasetools` における `ZipFile` の `partition_map` 参照およびシンボリックリンク OTA チェックの修正。
- **`build_soong`** (2):
  - `0001`: Soong 定義イメージを使用しない場合に `fsgen` の内部モジュール生成をスキップする修正。
  - `0002`: `gen_build_prop` にて `userdebug` バリアントの `Debuggable` フラグを適切に反映する修正。
- **`device_qcom_sepolicy-legacy-um`** (1):
  - `0001`: `untrusted_app_all`・`isolated_app_all` から `qdsp_device`（FastRPC）および `npu_device` への直接アクセスを制限する SELinux ハードニング修正。
- **`frameworks_base`** (10):
  - `0001`: 新規ストレージ利用不可時に proto フラグストレージへフォールバックする `AconfigFlags` 修正。
  - `0002`: `debug.hwui.wait_for_gpu_completion` プロパティの読み込みをサポート（描画完了同期待ちによる競合回避）。
  - `0003`: ウィンドウ、トランジション、および Animator アニメーションスケールの初期値を 0 倍（無効化）に設定。
  - `0004`: SystemUI における音量ダイアログ（ボリュームオーバーレイ）のセンタリング表示対応。
  - `0005`: `SettingsProvider` にて `def_animator_duration_scale` を含むアニメーションスケール 3 項目すべての初期値を `0%` に固定。
  - `0006`: SystemUI の `AxDynamicBar` における通知 `RemoteViews` アクション実行および通知削除イベント連携の修正。
  - `0007`: レガシーカーネルで `memfd` シーリング失敗時に `ashmem` へフォールバックする `Bitmap` 修正。
  - `0008`: `SettingsProvider` のマイグレーション処理（バージョン 231 → 232）にて、`ANIMATOR_DURATION_SCALE` が未設定（`isNull()`）の場合に `def_animator_duration_scale`（`0%`）を投入する修正。
  - `0009`: `CachedAppOptimizer` の `DEFAULT_USE_COMPACTION` を既定 `false` へ変更。
  - `0010`: `CpuPowerStatsCollector` で BPF 非対応時に `/proc/uid_time_in_state` へフォールバックして CPU 電力統計を算出する修正。
- **`frameworks_opt_telephony`** (2):
  - `0001`: シングル SIM 端末における不要な `setPreferredDataModem` 呼び出しをスキップ。
  - `0002`: レガシー HAL（HAL 1.0 / 1.4+）との互換性維持のための `RadioState` マッピング修正。
- **`hardware_interfaces`** (1):
  - `0001`: Audio HAL `StreamIn` の `setMicrophoneDirection` / `setMicrophoneFieldDimension` で `NOT_SUPPORTED` を返す修正。
- **`hardware_qcom-caf_msm8998_media`** (2):
  - `0001`: `yoshino-common` の `qcom-caf` 名前空間をインポートする `soong_namespace` 定義を追加。
  - `0002`: `OMX.qti.audio.decoder.alac.sw`（`libOmxAlacDecSw.so`）の OMX レジストリ登録および linear HEVC dither オプトイン修正（`vendor.vidc.dec.dither_linear`）を追加。
- **`packages_apps_SakuraSettings`** (1):
  - `0001`: Sakura 設定画面（`SakuraSettings`）の主要 UI 文字列・配列・複数形リソースの日本語翻訳（`values-ja`）を追加。
- **`packages_apps_Settings`** (1):
  - `0001`: 設定アプリ内の Sakura 追加項目（バージョン表示・スリープモード・アプリ別 GPU 合成等）の日本語翻訳（`values-ja`）を追加。
- **`packages_apps_SetupWizard`** (1):
  - `0001`: 高さ 640dp クラスのコンパクト画面向けにようこそ画面のロゴ・タイトルサイズおよびジェスチャー設定アニメーションの高さを最適化。
- **`packages_modules_CellBroadcastService`** (1):
  - `0001`: CBR 互換性のための 26Q1 UX/Map メトリクス定数を追加。
- **`packages_modules_Connectivity`** (5):
  - `0001`: `NetBpfLoad` の `runningAsRoot` eBPF チェックを 4.14+ カーネルバージョンでガード（4.14/4.19/5.4 チェック自体は Project Sakura 上流で警告化済み）。
  - `0002`: `BpfNetMaps` の `dump()` 内の `sLocalNetAccessMap` に対する null チェックを修正。
  - `0003`: `BpfNetMaps` でレガシー環境に存在しない `local_net` BPF マップを安全にスキップする修正。
  - `0004`: バックポート済みレガシーカーネルでの `BPF_MAP_TYPE_LPM_TRIE` 使用を許可。
  - `0005`: `BPF_BTF_LOAD` 非対応のレガシーカーネル向けに BTF ロードをバイパス。
- **`packages_modules_Wifi`** (1):
  - `0001`: レガシー Wi-Fi チップセット非対応による `getCachedScanData` の `ERROR_NOT_SUPPORTED` ログ出力を抑止。
- **`prebuilts_build-tools`** (1):
  - `0001`: 新しい Linux ディストリビューション（Arch Linux 等）環境でホスト側の `date` / `tar` を使用するため prebuilt シンボリックリンクを削除。
- **`system_memory_libmeminfo`** (1):
  - `0001`: `CONFIG_TRACE_GPU_MEM`（`gpu_mem_total` BPF マップ）が存在しないレガシーカーネル環境でマップ参照を安全にスキップする修正。
- **`system_vold`** (1):
  - `0001`: `is_metadata_wrapped_key_supported()` において `/metadata` fstab エントリが存在しない場合の null チェックを追加。
- **`vendor_lineage`** (2):
  - `0001`: `userdebug` ビルドでのデバッグ有効化および `adb_root` 許可設定を維持する修正。
  - `0002`: 非標準の `Pikachu.ogg` / `NuclearLaunch.ogg` 音声ファイルを削除し、デフォルト通知音を標準の `Argon.ogg` へ戻す修正。

---

## クレジット・謝辞 (Credits & Acknowledgments)

本環境およびビルド設定は、オープンソース開発者およびコミュニティの多大な成果に基づいています。素晴らしいベースを維持・公開してくださっている皆様に深く敬意と感謝を表します。

Special thanks to all the upstream developers and communities whose dedicated work made this project possible:

- **[Project Sakura](https://github.com/ProjectSakura)**
  - Project Sakura 16.3 ROM ベースシステムおよびカスタマイズ基盤の提供 / Providing the Project Sakura 16.3 ROM base and customization framework
- **[LineageOS Project](https://github.com/LineageOS)**
  - Android オープンソースカスタムROMの強固な基盤システムの提供 / Providing the solid foundation of the open-source Android platform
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
