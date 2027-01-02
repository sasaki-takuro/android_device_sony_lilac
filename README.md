# [Unofficial] [DEV] Sony Xperia XZ1 Compact (SO-02K) LineageOS 24.0 (Android 17)

## これは何？
NTTドコモ版 Xperia XZ1 Compact (SO-02K / `lilac_dcm`) 向けの、**LineageOS 24.0 (Android 17 / Unofficial) デバイスツリー・パッチ集** です。

- **対象端末**: Xperia XZ1 Compact（NTTドコモ SO-02K / `lilac_dcm`）
- **ベースOS**: LineageOS 24.0（Android 17 / 非公式・Unofficial）
- **開発ライン・方針**: **開発・実験ライン（`lineage-24.0-dcm`）**
  - `[Unofficial] [BETA] LineageOS 24.0 Android 17 for SO-02K (lilac_dcm) - 20261219` を起点に、安定版ライン **[`lineage-24.0-dcm-stable`](https://github.com/sasaki-takuro/android_device_sony_lilac/tree/lineage-24.0-dcm-stable)**（不要機能の削減・最小構成・安定化重視）を分離しました。
  - 本ブランチ（`lineage-24.0-dcm`）は、Linux `4.4` でのバックポート検証や `Connectivity` パッチ整理に加え、**Linux `4.19` カーネル（`kernel/sony/msm8998-4.19`）の移植・実機検証を行う開発ブランチ**として継続します。
  - 通常のビルド・利用には `lineage-24.0-dcm-stable` ブランチ（および [Releases](https://github.com/sasaki-takuro/android_device_sony_lilac/releases) で公開している最新の stable リリース）の利用を推奨します。
- **開発ステータス**: **開発環境（実験・検証用 / 常用非推奨）**
  - Linux `4.4` バックポート検証および Linux `4.19` カーネル移植実験を行う開発環境です（4.4 / 4.19 ともに SELinux `Enforcing` 起動および主要機能の実機動作を確認済み）。
  - 実験中の変更や未検証項目、長期安定性の未確認領域を含むため、**日常使用（Daily Driver）は非推奨** です。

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
※以下はベース環境（Android 16 検証時）の前提条件メモです。LineageOS 24.0（Android 17）での確認状況は後述の「動作確認状況（開発環境）」を参照してください。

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
  - `device/sony/lilac/lineage_lilac.mk` の `Sony/G8441/G8441:9/47.2.A.11.228/3311891731:user/release-keys` をそのまま継承（実機 `SO-02K` の `ro.build.fingerprint` でも同値を確認済み）。
- **`system_dcm.prop`**:
  - `ro.bpf.kver_override=4.19.0` を設定（実機 `SO-02K` の `getprop ro.bpf.kver_override` でも同値を確認済み）。

---

## 適用パッチ一覧（`patches/`）
レガシー Linux 4.4 カーネル環境で LineageOS 24.0（Android 17）を起動させるための最小限の互換パッチを `device/sony/lilac/patches/` 配下に格納しています（9 ディレクトリ・計 20 ファイル）。

- **`build_make`**: `sign_target_files_apks` 実行時に `avb_avbtool` が未定義の場合に `avbtool` へフォールバックする修正。
- **`frameworks_base`**: `hwui` の `debug.hwui.wait_for_gpu_completion` 読み込み・レガシーカーネル向け `ashmem` フォールバック、デフォルトアニメーション無効化（`SettingsProvider` 移行含む）、および `SystemUI` 中央音量オーバーレイ表示を追加（6 パッチ）。
- **`frameworks_opt_telephony`**: シングル SIM 端末での `setPreferredDataModem` スキップおよび HAL 1.0 / 1.4+ QCRIL 両対応の `RadioState` マッピング修正（2 パッチ）。
- **`hardware_interfaces`**: `libhealthloop` の `filterPowerSupplyEvents` BPF プログラムから `CRITICAL` フラグを除外、および `StreamIn`（`#if MAJOR_VERSION >= 5`）の `setMicrophoneDirection` / `setMicrophoneFieldDimension` を `Result::NOT_SUPPORTED` 固定に変更（2 パッチ）。
- **`packages_modules_Connectivity`**: Linux 4.4 カーネル向けに、5.4+ カーネルチェックおよび BTF ロードの初期バイパス（`0001`）、4.19 向け ingress/egress stats プログラムの上限 API の `MAXAPI` 拡張（`0002`）、不在の `localnet`・`loopback` BPF ringbuf コンシューマのガード（`0003`）、および `NetBpfLoad` の 4.19+ 向け BTF ロード・`btf_fd` チェックの再有効化（`0004`、`0001` の BTF バイパス解除）を適用（4 パッチ）。
- **`system_core`**: `init` のレガシーカーネル向けセッションキーリング処理を復元。
- **`system_memory_libmeminfo`**: GPU BPF マップ（`map_gpuMem_gpu_mem_total_map`）不在時の存在チェックガードを追加。
- **`system_vold`**: `is_metadata_wrapped_key_supported` の null チェック追加およびレガシーカーネル向けセッションキーリング処理を復元（2 パッチ）。
- **`system_zygote`**: レガシーカーネルで未対応の capability 境界チェック（`cap_within_bound`）が `EINVAL` を返した際にスキップする修正。

---

## カーネルバックポート・互換実装の詳細（Linux 4.4 / msm8998）
- **eBPF 4.19 相当バックポート・BTF 公開**:
  - `kernel/sony/msm8998/include/uapi/linux/bpf.h`: `BPF_PROG_GET_NEXT_ID` / `BPF_MAP_GET_NEXT_ID`、`BPF_PROG_GET_FD_BY_ID` / `BPF_MAP_GET_FD_BY_ID`、`BPF_OBJ_GET_INFO_BY_FD`、`BPF_PROG_QUERY`、`BPF_BTF_LOAD`（18）、`BPF_BTF_GET_FD_BY_ID`（19）、`BPF_MAP_FREEZE`（22、`23` から是正）、`BPF_BTF_GET_NEXT_ID`（23）、`BPF_MAP_TYPE_RINGBUF`、`BPF_F_RDONLY_PROG` / `BPF_F_WRONLY_PROG`、`BPF_CGROUP_INET4_BIND` / `BPF_CGROUP_INET4_CONNECT` / `BPF_CGROUP_UDP4_SENDMSG` / `BPF_CGROUP_UDP4_RECVMSG` を実装・確認済み（`BPF_RAW_TRACEPOINT_OPEN`=17 と `BPF_MAP_LOOKUP_AND_DELETE_ELEM`=21 は enum 定義のみでハンドラ未実装）。
  - 追加のカーネル修正・バックポート（`kernel/sony/msm8998` `lineage-24.0-dcm`）: preallocated `BPF_MAP_TYPE_LRU_HASH`（`4885e56c7f67`）、`bpf_ktime_get_boot_ns` ヘルパ ID `125`（`d0098e9985da`）、`clsact` qdisc・`NET_EGRESS` フック（`2a59f0627014`）、`ringbuf.c` の `struct bpf_ringbuf` vmap 先頭配置と 0 バイトレコード拒否（`45e5293217e6`）、最小 BTF ロード・照会（`kernel/bpf/btf.c`、`BTF_KIND_INT(1)..BTF_KIND_DATASEC(15)`）と `BPF_MAP_FREEZE` 採番是正（`fdcc2d34217c`）、および `struct bpf_btf_info` 32 バイト化と `bpf_map_get_info_by_fd()` / `bpf_prog_get_info_by_fd()` の未使用フィールドクリア（`5198ec6d8378`）。
  - `kernel/sony/msm8998/arch/arm64/configs/lineage-msm8998-yoshino-lilac_dcm_defconfig` で `CONFIG_DEBUG_INFO_BTF=y` を有効化し、`device/sony/yoshino-common/config/init/init.yoshino.rc` で `/system/etc/btf/vmlinux.btf` を `/sys/kernel/btf/vmlinux` へ bind マウント。`NetBpfLoad` 側の 4.19 以降向け BTF ロード・`btf_fd` チェックは `packages_modules_Connectivity/0004` パッチで再有効化済み（実機 `SO-02K` で `NetBpfLoad` 成功、`offload.o` マップ ID `1..9` の `btf_id 1` 付与、`bpftool btf dump id 1` の `rc: 0`、`dmesg` の BPF/BTF 異常なしを確認済み）。
  - `device/sony/lilac/system.prop`（L35）および `device/sony/lilac/system_dcm.prop`（L30）にて `ro.bpf.kver_override=4.19.0` を設定。
- **`cgroup v2 freezer`・Binder 拡張・`binderfs`**:
  - `CONFIG_CGROUP_FREEZER=y`、`cgroup.freeze`（`kernel/sony/msm8998/kernel/cgroup.c`）。
  - `BINDER_FREEZE`、`BINDER_GET_FROZEN_INFO`、`BR_ONEWAY_SPAM_SUSPECT`、`BR_TRANSACTION_PENDING_FROZEN`（`kernel/sony/msm8998/include/uapi/linux/android/binder.h`）。
  - `CONFIG_ANDROID_BINDERFS=y`、`kernel/sony/msm8998/security/selinux/hooks.c` で `"binder"` に `SE_SBGENFS` を付与、`system/sepolicy/private/system_server.te` で `binderfs_logs` / `binderfs_logs_stats` の読取許可を確認済み。`CachedAppOptimizer.java` では `mBinderMonitorEnabled` が `false` の場合に `BINDER_ERROR_MSG` → `binderErrorInternal()` 経路へ入る分岐（実機での発火実績は未確認）。
  - `defconfig` で `# CONFIG_FTRACE is not set`（無効化）。
- **PSI・TCP BBR・`epoll_pwait2`**:
  - `CONFIG_PSI=y`。
  - `CONFIG_TCP_CONG_BBR=y`、`CONFIG_DEFAULT_BBR=y`、`CONFIG_DEFAULT_TCP_CONG="bbr"`、`CONFIG_NET_SCH_FQ=y`（実機 `SO-02K` で `tcp_congestion_control=bbr` / `default_qdisc=fq` を確認済み）。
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
3. **パッチ適用（9 ディレクトリ・計 20 ファイル）**:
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
4. **通常ビルド（Linux 4.4 フルビルド）**:
   ```bash
   source build/envsetup.sh
   lunch lineage_lilac_dcm-cp2a-userdebug
   m bacon
   ```
5. **Linux 4.19 `boot.img` ビルド手順（実験用・オプション）**:
   - **手動取得運用とする理由**: 上流 4.19 ベースツリーの履歴更新や cherry-pick 運用と、Linux 4.4 側の `repo sync` 管理を分離するため、`kernel/sony/msm8998-4.19` は `lilac_manifest.xml` には含めず手動 `git clone` 運用としています。
   - **カーネルソースの手動取得**:
     ```bash
     git clone -b lineage-24.0-4.19-dcm https://github.com/sasaki-takuro/android_kernel_sony_msm8998-4.19.git kernel/sony/msm8998-4.19
     ```
   - **同一 `out/` で 4.4 と 4.19 を切り替える際の必須手順**:
     - `out/target/product/lilac/obj/KERNEL_OBJ` に別バージョンのビルド成果物が残っていると混在・不整合が起きるため、**必ず `KERNEL_OBJ` を削除または別名へ退避して空にしてから** `m bootimage YOSHINO_USE_KERNEL_4_19=true` を実行してください（4.19 ビルド後に再度 4.4 をビルドする際も同様に `KERNEL_OBJ` の削除または退避元の復元が必要です）。
     ```bash
     source build/envsetup.sh
     lunch lineage_lilac_dcm-cp2a-userdebug
     # 既存の 4.4 用 KERNEL_OBJ を削除（または別名退避）して空にしてからビルドする
     rm -rf out/target/product/lilac/obj/KERNEL_OBJ
     m bootimage YOSHINO_USE_KERNEL_4_19=true
     ```
   - **検証済み構成に関する注意**:
     - 現時点の実機検証済み構成は **「Linux 4.4 フルビルド ROM（`m bacon`）＋ Linux 4.19 `boot.img`（`fastboot boot` 起動）」** です。`m bacon YOSHINO_USE_KERNEL_4_19=true` によるフルビルドおよび 4.19 `recovery.img` は未検証です。

---

## 動作確認状況（開発環境）

### 1. Linux 4.4 カーネル構成（`kernel/sony/msm8998`）
- **動作確認済み**: 起動（SELinux `Enforcing`）、テレフォニー、Wi-Fi、Wi-Fi テザリング（IPv4）、Bluetooth、カメラ、オーディオ、センサー、GPS（許容範囲）、USB、充電・ディープスリープ
- **未確認**: USB テザリング、有線イヤホン、microSD、通知 LED 点滅、長期安定性
- **対象外**: IPv6 テザリング
- **既知の制限（BPF/eBPF 実機ログ確認結果・全項目現状維持）**: Linux 4.4 非対応・カーネル構成のため、実機（`SO-02K`）のログで以下の BPF オブジェクトのロード失敗を確認しています。確認時点ではいずれもクラッシュ・再起動ループ・高頻度ログスパムは確認されておらず、フォールバックや安全終了で収束しているため、緊急修正なし（現状維持）としています。
  - `BpfLoader-rs`（9 件）: いずれも `os error 22` / `3` / `2` でロード失敗（統計・計測系以外に FUSE-BPF やメモリイベント通知系を含む）。
    - `kernelWakelockDuration.bpf`（`os error 22`、`kernel_wakelock_duration` は `enabled (read-only)`）: 4.4 カーネルでは `BPF_RAW_TRACEPOINT_OPEN` / `BPF_PROG_TYPE_RAW_TRACEPOINT` が enum 定義のみでハンドラ未実装（`bpf_ktime_get_boot_ns` ID `125` は `d0098e9985da` でバックポート済み。本オブジェクトの最新カーネル上での再実測は未実施）。`StatsPullAtomService` 側は `RemoteException` のみ捕捉していますが、実機では `Atom 10253` の pull 実績は 0 回です（将来 pull された場合も `oneway` Binder 側で捕捉されるためクラッシュには至りにくく、警告スタックトレースと `statsd` の 1.5 秒タイムアウト待ちが発生する可能性あり）。
    - `dmabuf/dmabufIter.bpf`（`os error 3`）: sysfs フォールバック先の `/sys/kernel/dmabuf` も不在。各呼び出し元は `false` / `-1` / `nullptr` で安全復帰し、直近ログのエラーは 0 件です（高メモリ負荷で圧縮が多発した場合、`CachedAppOptimizer` 経路でログが増える可能性あり）。
    - `gpuWork.bpf`（`os error 22`）: 初期化失敗時に警告 1 回で終了し、`gpuservice` は通常稼働（`GPU work information is not available.` 表示のみ）。
    - `timeInState.bpf`（`os error 22`）: 未対応時はログ出力なしで `false` を返し、`procfs`/`sysfs` 経路へフォールバック。
    - `memevents/bpfMemEvents.bpf`（`os error 22`）: `lmkd` は `vmstats` 経路へフォールバック、`OomConnection` は例外捕捉後にスレッド終了。
    - `fuseMedia.bpf`（`os error 2`、`/sys/fs/fuse/bpf_prog_type_fuse` 不在）: `ro.fuse.bpf.is_running=false`、通常 FUSE で稼働。
    - `gpuMem.bpf`（`os error 22`）: `system_memory_libmeminfo` パッチで不在時ガードを適用済み。
    - テスト用 2 件（`memevents/bpfMemEventsTest.bpf`、`kernelWakelockDurationTest.bpf`、`os error 22`）: テスト専用参照のみで実運用への影響なし。
  - Platform `BpfLoader`（1 件）: `/vendor/etc/bpf/filterPowerSupplyEvents.o`（`back-edge from insn 7 to 8`、`hardware_interfaces/0001` で `CRITICAL` 指定を除外済み）。`HealthLoop::AttachFilter()` 失敗時は `KLOG_WARNING` 1 回のみで続行し、`RecvUevents()` のユーザー空間 `SUBSYSTEM=power_supply` フィルタで継続します（確認時点では起動遅延・負荷とも軽微）。
  - `UprobeStatsBpfLoad`（7 件）: `/apex/com.android.uprobestats/etc/bpf/uprobestats/` 配下の全 7 件（`BitmapAllocation.o`、`Binder.o`、`Accessibility.o`、`ArtTest.o`、`GenericInstrumentation.o`、`ProcessManagement.o`、`DisruptiveApp.o`）が `optional` として試行後に失敗。カーネルバージョン要件（`0x4130000 >= 0x5080000`）で計 13 マップがスキップ（`map_Binder_interfaces`・`map_BitmapAllocation_active_bitmaps` の 2 件のみ作成、`prog_*` は 0 件）され、`BPF_PROG_LOAD` は `-1 (Invalid argument)` を返します（末尾の `Operation not permitted` 表示は `strerror(-(-1))` 由来）。主因は `kern_version` 不一致と Linux 4.4 `arm64` における `ARCH_SUPPORTS_UPROBES` 不在です。失敗時も `/system/bin/bpfloader` へ継続し、サービス定義（`.rc`）も `disabled` / `oneshot`（`critical` なし）、`statsd` からの呼出も Alert 発火時のみ（リトライなし）です。
  - 注記: 実機確認時点の `init.svc.bpfloader` は `stopped`、`bpf.progs_loaded` は `1`（非 root `shell` では SELinux 拒否で空出力、`adb root` 下で確認）、`ro.fuse.bpf.is_running=false` です。今後の運用で `Atom 10253` のタイムアウトや `dmabuf` エラーの連発が確認された場合のみ、個別対処（`StatsPullAtomService.java` での `ServiceSpecificException` 捕捉など）を再検討します。

### 2. Linux 4.19 カーネル移植（実験・開発中：`kernel/sony/msm8998-4.19` / `01de75cecd2d` 時点）
- **移植概要**:
  - リポジトリ / ブランチ: [`sasaki-takuro/android_kernel_sony_msm8998-4.19`](https://github.com/sasaki-takuro/android_kernel_sony_msm8998-4.19)（`lineage-24.0-4.19-dcm` ブランチ）
  - ベースカーネル: [`ederevx/android_kernel_qcom_msm8998-4-19`](https://github.com/ederevx/android_kernel_qcom_msm8998-4-19) `f7d179b73c1c` ベース＋39 コミット（`01de75cecd2d` 時点、SO-02K / Yoshino デバイスツリー・各種ドライバ移植・BTF 整備・4.4 `vendor.img` 互換対応）
- **実機確認済み（SO-02K / 4.4 `vendor.img` 併用・`fastboot boot` 起動）**:
  - SELinux `Enforcing` 起動（4.4 からの PMIC Warm Reset `startup=0x00000005` 経由含む）・`adb reboot bootloader` 遷移
  - ディスプレイ（MDSS / WLED）・タッチ（ClearPad）・バイブレーション（LDO）・Hall IC（`bu520x1nvx` probe / sysfs）
  - Wi-Fi（WCN3990 `qcacld-3.0`、5GHz 802.11ac / `JP`）・TCP BBR / `fq`・BPF（`/sys/fs/bpf/` 125 オブジェクトロード）・PSI / `cgroup v2 freezer` / `binderfs`
  - Modem / RIL（`subsys6=ONLINE`、SIM 認識、LTE モバイルデータ通信、IMS 登録、VoLTE 発着信通話、SMS 送受信）
  - Bluetooth（WCN3990 UART3、ペアリング、A2DP 再生、HFP 通話）・指紋センサー（`fpc1145` 登録・ロック解除）・NFC（Carillon Type-B 検出）
  - オーディオ（ADSP / WCD9335 / WSA881x スピーカー再生・マイク録音・3.5mm 有線イヤホン挿抜／再生／通話・VoLTE 通話中切替）・通知 RGB LED（常時点灯／点滅）・Flash / Torch
  - カメラ（前後静止画・フラッシュ・1080p 動画撮影・ToF / RGBC-IR センサー probe / sysfs・KGSL OpenCL）
  - HW 動画エンコード／デコード（Venus / `vidc_3x` 14 コーデック登録確認、H.264 エンコード／デコード・VP9 デコード実測）
- **未確認（4.19）**:
  - FeliCa（Type-F）実カード検出、Wi-Fi テザリング（SoftAP）実通信、Hall IC 実磁石トグル、画面消灯時の指紋タッチ単独復帰、DRM（Widevine L1 `.secure` デコーダ）、microSD、GPS、ディープスリープ・長期安定性、USB 抜線時 `reboot -p`・panic 時 `pstore` 回収、`m bacon YOSHINO_USE_KERNEL_4_19=true` フルビルド／`recovery.img`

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
- **[ederevx](https://github.com/ederevx) 氏**
  - Qualcomm MSM8998 向け Linux 4.19 ベースカーネル（[`android_kernel_qcom_msm8998-4-19`](https://github.com/ederevx/android_kernel_qcom_msm8998-4-19)）の構築・公開およびメンテナンス / Building, publishing, and maintaining the Linux 4.19 base kernel ([`android_kernel_qcom_msm8998-4-19`](https://github.com/ederevx/android_kernel_qcom_msm8998-4-19)) for Qualcomm MSM8998
- **Sony Open Devices プロジェクトおよび Xperia 開発コミュニティの皆様**
  - Sony Open Devices Project and the Xperia development community
