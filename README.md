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

### 3. ターゲット定義・プロパティメモ
- **`BoardConfig.mk`（`lineage_lilac_dcm` / `aicp_lilac_dcm` 分岐）**:
  - `TARGET_BOOTLOADER_BOARD_NAME := SO-02K`
  - `TARGET_OTA_ASSERT_DEVICE := lilac,SO-02K,so-02k,lilac_dcm,lilac_docomo`
  - ※非 `_dcm` の `else` 分岐には `G8441`（`TARGET_BOOTLOADER_BOARD_NAME := G8441`、`TARGET_OTA_ASSERT_DEVICE := lilac,G8441`）が残存。
- **`BUILD_FINGERPRINT`**:
  - `device/sony/lilac/lineage_lilac.mk` の `Sony/G8441/G8441:9/47.2.A.11.228/3311891731:user/release-keys` をそのまま継承（実機 `BH901UJ89G` の `ro.build.fingerprint` でも同値を確認済み）。
- **`system_dcm.prop`**:
  - `ro.bpf.kver_override=4.19.0` を設定（実機 `BH901UJ89G` の `getprop ro.bpf.kver_override` でも同値を確認済み）。

---

## 適用パッチ一覧（`patches/`）
レガシー Linux 4.4 カーネル環境で LineageOS 24.0（Android 17）を起動させるための最小限の互換パッチを `device/sony/lilac/patches/` 配下に格納しています（9 ディレクトリ・計 21 ファイル）。

- **`build_make`**: `sign_target_files_apks` 実行時に `avb_avbtool` が未定義の場合に `avbtool` へフォールバックする修正。
- **`frameworks_base`**: `hwui` の `debug.hwui.wait_for_gpu_completion` 読み込み・レガシーカーネル向け `ashmem` フォールバック、デフォルトアニメーション無効化（`SettingsProvider` 移行含む）、および `SystemUI` 中央音量オーバーレイ表示を追加（6 パッチ）。
- **`frameworks_opt_telephony`**: シングル SIM 端末での `setPreferredDataModem` スキップおよび HAL 1.0 / 1.4+ QCRIL 両対応の `RadioState` マッピング修正（2 パッチ）。
- **`hardware_interfaces`**: `libhealthloop` の `filterPowerSupplyEvents` BPF プログラムから `CRITICAL` フラグを除外、および `StreamIn`（`#if MAJOR_VERSION >= 5`）の `setMicrophoneDirection` / `setMicrophoneFieldDimension` を `Result::NOT_SUPPORTED` 固定に変更（2 パッチ）。
- **`packages_modules_Connectivity`**: Linux 4.4 カーネル向けに、5.4+ カーネルチェックおよび `NetBpfLoad` での BTF ロードのバイパス、不在の `local_net` / `localnet`・`loopback` BPF マップ参照等のガード・スキップ、`LRU_HASH` の `BPF_MAP_TYPE_HASH` フォールバック、および 4.19 向け ingress/egress stats プログラムの上限 API の `MAXAPI` 拡張（5 パッチ）。
- **`system_core`**: `init` のレガシーカーネル向けセッションキーリング処理を復元。
- **`system_memory_libmeminfo`**: GPU BPF マップ（`map_gpuMem_gpu_mem_total_map`）不在時の存在チェックガードを追加。
- **`system_vold`**: `is_metadata_wrapped_key_supported` の null チェック追加およびレガシーカーネル向けセッションキーリング処理を復元（2 パッチ）。
- **`system_zygote`**: レガシーカーネルで未対応の capability 境界チェック（`cap_within_bound`）が `EINVAL` を返した際にスキップする修正。

---

## カーネルバックポート・互換実装の詳細（Linux 4.4 / msm8998）
- **eBPF 4.19 相当バックポート・BTF 公開**:
  - `kernel/sony/msm8998/include/uapi/linux/bpf.h`: `BPF_PROG_GET_NEXT_ID` / `BPF_MAP_GET_NEXT_ID`、`BPF_PROG_GET_FD_BY_ID` / `BPF_MAP_GET_FD_BY_ID`、`BPF_OBJ_GET_INFO_BY_FD`、`BPF_PROG_QUERY`、`BPF_MAP_FREEZE`、`BPF_MAP_TYPE_RINGBUF`、`BPF_F_RDONLY_PROG` / `BPF_F_WRONLY_PROG`、`BPF_CGROUP_INET4_BIND` / `BPF_CGROUP_INET4_CONNECT` / `BPF_CGROUP_UDP4_SENDMSG` / `BPF_CGROUP_UDP4_RECVMSG` を確認済み（`BPF_BTF_LOAD` は未定義）。
  - `kernel/sony/msm8998/arch/arm64/configs/lineage-msm8998-yoshino-lilac_dcm_defconfig` で `CONFIG_DEBUG_INFO_BTF=y` を有効化し、`device/sony/yoshino-common/config/init/init.yoshino.rc` で `/system/etc/btf/vmlinux.btf` を `/sys/kernel/btf/vmlinux` へ bind マウント。一方、`NetBpfLoad` 側の 4.19 以降向け BTF ロード・チェックは `packages_modules_Connectivity/0001` パッチ（`if (false && ...)`）でバイパス。
  - `device/sony/lilac/system_dcm.prop` にて `ro.bpf.kver_override=4.19.0` を設定。
- **`cgroup v2 freezer`・Binder 拡張・`binderfs`**:
  - `CONFIG_CGROUP_FREEZER=y`、`cgroup.freeze`（`kernel/sony/msm8998/kernel/cgroup.c`）。
  - `BINDER_FREEZE`、`BINDER_GET_FROZEN_INFO`、`BR_ONEWAY_SPAM_SUSPECT`、`BR_TRANSACTION_PENDING_FROZEN`（`kernel/sony/msm8998/include/uapi/linux/android/binder.h`）。
  - `CONFIG_ANDROID_BINDERFS=y`、`kernel/sony/msm8998/security/selinux/hooks.c` で `"binder"` に `SE_SBGENFS` を付与、`system/sepolicy/private/system_server.te` で `binderfs_logs` / `binderfs_logs_stats` の読取許可を確認済み。`CachedAppOptimizer.java` では `mBinderMonitorEnabled` が `false` の場合に `BINDER_ERROR_MSG` → `binderErrorInternal()` 経路へ入る分岐（実機での発火実績は未確認）。
  - `defconfig` で `# CONFIG_FTRACE is not set`（無効化）。
- **PSI・TCP BBR・`epoll_pwait2`**:
  - `CONFIG_PSI=y`。
  - `CONFIG_TCP_CONG_BBR=y`、`CONFIG_DEFAULT_BBR=y`、`CONFIG_DEFAULT_TCP_CONG="bbr"`、`CONFIG_NET_SCH_FQ=y`（実機 `BH901UJ89G` で `tcp_congestion_control=bbr` / `default_qdisc=fq` を確認済み）。
  - `__NR_epoll_pwait2`（441、`kernel/sony/msm8998/include/uapi/asm-generic/unistd.h`）。

---

## 再現手順（ソース取得・パッチ適用・ビルド）
1. **ベースソースの初期化**（確認時点の `.repo/manifests` `HEAD`: `a2588e7`）:
   ```bash
   repo init -u https://github.com/LineageOS/android.git -b lineage-24.0
   ```
2. **ローカルマニフェスト配置・同期**:
   - `https://github.com/sasaki-takuro/android_device_sony_lilac`（`lineage-24.0-dcm` ブランチ）の `lilac_manifest.xml` を `.repo/local_manifests/lilac.xml` として配置してから `repo sync` を実行します（`github-sony` リモート・5 リポジトリすべて `revision="lineage-24.0-dcm"`）。
   - ※LineageOS 24.0 の `roomservice.py` では `aosp-` 以外の `remote` が無視され `LineageOS/` 固定となるため、`lineage.dependencies` は削除済みです。`lilac_manifest.xml` を使用してください。
   ```bash
   mkdir -p .repo/local_manifests
   # lilac_manifest.xml を .repo/local_manifests/lilac.xml に配置
   repo sync
   ```
3. **パッチ適用（9 ディレクトリ・計 21 ファイル）**:
   ```bash
   git -C build/make am "$PWD"/device/sony/lilac/patches/build_make/*.patch
   git -C frameworks/base am "$PWD"/device/sony/lilac/patches/frameworks_base/*.patch
   git -C frameworks/opt/telephony am "$PWD"/device/sony/lilac/patches/frameworks_opt_telephony/*.patch
   git -C hardware/interfaces am "$PWD"/device/sony/lilac/patches/hardware_interfaces/*.patch
   git -C packages/modules/Connectivity am "$PWD"/device/sony/lilac/patches/packages_modules_Connectivity/*.patch
   git -C system/core am "$PWD"/device/sony/lilac/patches/system_core/*.patch
   git -C system/memory/libmeminfo am "$PWD"/device/sony/lilac/patches/system_memory_libmeminfo/*.patch
   git -C system/vold am "$PWD"/device/sony/lilac/patches/system_vold/*.patch
   git -C system/zygote am "$PWD"/device/sony/lilac/patches/system_zygote/*.patch
   ```
4. **ビルド（例）**:
   ```bash
   source build/envsetup.sh
   lunch lineage_lilac_dcm-cp2a-userdebug
   m bacon
   ```

---

## 動作確認状況（Beta）
- **動作確認済み**: 起動（SELinux `Enforcing`）、テレフォニー、Wi-Fi、Bluetooth、カメラ、オーディオ、センサー、GPS（許容範囲）、USB、充電・ディープスリープ
- **未確認**: USB テザリング、有線イヤホン、microSD、通知 LED 点滅、長期安定性
- **対象外**: IPv6 テザリング
- **既知の制限**: Linux 4.4 非対応・カーネル構成のため、実機（`BH901UJ89G`）のログで以下の BPF オブジェクトのロード失敗を確認しています（各機能への実測影響は未確認）。
  - `BpfLoader-rs`（9 件）: `timeInState.bpf`、`fuseMedia.bpf`、`gpuMem.bpf`、`gpuWork.bpf`、`memevents/bpfMemEvents.bpf`、`memevents/bpfMemEventsTest.bpf`、`kernelWakelockDuration.bpf`、`kernelWakelockDurationTest.bpf`、`dmabuf/dmabufIter.bpf`（統計・計測系以外に FUSE-BPF やメモリイベント通知系も含む）
  - Platform `BpfLoader`（1 件）: `/vendor/etc/bpf/filterPowerSupplyEvents.o`（`back-edge from insn 7 to 8`、`hardware_interfaces/0001` で `CRITICAL` 指定を除外済み。`HealthLoop` 側にも読込失敗の警告あり）
  - `UprobeStatsBpfLoad`: ログ確認範囲で `BitmapAllocation.o`、`Binder.o`、`Accessibility.o` が失敗（カーネルバージョン要件による `output_buf` スキップおよび `BPF_PROG_LOAD` 失敗）
  - 注記: 実機取得時の `init.svc.bpfloader` は `stopped` でした。非 root `shell` からの `getprop bpf.progs_loaded` は SELinux 拒否により空出力になりますが、`init` ログ上では `"1"` がセット済みです（`ro.fuse.bpf.is_running=false`）。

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
