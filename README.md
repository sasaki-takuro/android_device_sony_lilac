# [Unofficial] [BETA] Sony Xperia XZ1 Compact (SO-02K) LineageOS 24.0 (Android 17)

## これは何？
NTTドコモ版 Xperia XZ1 Compact (SO-02K / `lilac_dcm`) 向けの、**LineageOS 24.0 (Android 17 / Unofficial) デバイスツリー・パッチ集** です。

- **対象端末**: Xperia XZ1 Compact（NTTドコモ SO-02K / `lilac_dcm`）
- **ベースOS**: LineageOS 24.0（Android 17 / Build ID: `CP2A.260605.016` / 非公式・Unofficial）
- **カーネル**: Linux `4.4.302`（`msm8998` / 確認時点 HEAD: `bdbf0f9a9665`）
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
  - ベース環境（Android 16 検証時点）において、ドコモ純正 Pie（`47.2.B.5.38` / ベースバンド `8998-8998.gen.prodQ-00278-47`）の下層ファームウェア環境でも、ROM側の修正なしに同様に動作（LTE通信・VoLTE通話・Wi-Fi・BT・Camera・NFC）することを確認済み（LineageOS 24.0 での NFC / FeliCa 動作は後述の通り未確認）。

### 3. ターゲット定義・プロパティメモ
- **`BoardConfig.mk`（`lineage_lilac_dcm` / `aicp_lilac_dcm` 分岐）**:
  - `TARGET_BOOTLOADER_BOARD_NAME := SO-02K`
  - `TARGET_OTA_ASSERT_DEVICE := lilac,SO-02K,so-02k,lilac_dcm,lilac_docomo`
  - ※非 `_dcm` の `else` 分岐には `G8441`（`TARGET_BOOTLOADER_BOARD_NAME := G8441`、`TARGET_OTA_ASSERT_DEVICE := lilac,G8441`）が残存。
- **`BUILD_FINGERPRINT`**:
  - `device/sony/lilac/lineage_lilac.mk` の `Sony/G8441/G8441:9/47.2.A.11.228/3311891731:user/release-keys` をそのまま継承（実機 `SO-02K` の `ro.build.fingerprint` でも同値を確認済み）。
- **`system_dcm.prop` / `vendor.prop` / `lineage_lilac_dcm.mk`**:
  - `ro.bpf.kver_override=4.19.0` を設定（実機 `SO-02K` の `getprop ro.bpf.kver_override` でも同値を確認済み）。
  - `device/sony/lilac`（`fce9b86`）にて `lineage_lilac_dcm.mk` の `TARGET_BUILD_VANILLA := true`（Vanilla ビルド固定）および `system_dcm.prop` の `persist.sys.usb.config=mtp`（起動時 ADB 無効・MTP 既定）を設定。
  - `device/sony/lilac`（`0fbeb54`）にて検証用に `vendor.prop` の `debug.hwui.wait_for_gpu_completion=false` を設定（`patches/frameworks_base/0001` は維持）。
  - `device/sony/lilac`（`56e8555`）および `device/sony/yoshino-common`（`2c41f462`）にて、Android 17 コード上で未参照・既定値重複・完全重複だった表示／EGL／HWUI 系プロパティを削除（`system_dcm.prop`: `debug.renderengine.threaded` / `debug.hwui.use_gpu_pixel_buffers`、`yoshino-common/vendor.prop`: `debug.sf.latch_unsignaled` / `debug.sf.enable_gl_backpressure` / `debug.egl.blobcache_invalid_dirty` / `vendor.gralloc.enable_ubwc` / `debug.gralloc.enable_ubwc`、`yoshino-common/system.prop`: `debug.egl.force_1_4` / `debug.egl.blobcache.invalid` / 重複していた `vendor.display.enable_default_color_mode=1`）。現役の UBWC 無効化（`vendor.gralloc.disable_ubwc=1` / `vendor.gralloc.enable_fb_ubwc=0` / `debug.gralloc.gfx_ubwc_disable=1`）・`ro.zygote.disable_gl_preload=1`・`debug.renderengine.backend=skiagl` は維持。
  - `device/sony/lilac`（`5b84cf3`）にて、`system_dcm.prop` から未参照・重複プロパティ（`sys.hwc_disable_hdr`、`android.hardware.configstore.1.0-service`、`persist.sys.sf.disable_blurs`、`debug.gralloc.enable_fb_ubwc`、および `yoshino-common/system.prop` と重複していた `debug.hwui.renderer`・`debug.renderengine.backend`）を削除。
  - `device/sony/lilac`（`4677739`）にて、`system_dcm.prop` に `persist.sys.fuse.passthrough.enable=true` を追加し、Android GKI V2 FUSE Passthrough を有効化。
- **`overlay`（`power_profile.xml` / `config.xml`）**:
  - `device/sony/lilac`（`3c21e28`）にて、`power_profile.xml` の重複していた `bluetooth.controller.voltage`（`3600`）を削除して `3300` に統一し、未参照の旧キー（`cpu.speeds.cluster0/1`、`cpu.active.cluster0/1`、`cpu.awake`）を削除。あわせて `config.xml` から未参照かつ要素数不整合の `config_autoBrightnessLcdBacklightValues` と未参照の `config_screenBrightnessDark` を削除（ビルド・実機確認は未実施）。
  - `device/sony/lilac`（`91ba907`）にて、`power_profile.xml` の旧キー `dsp.audio` / `dsp.video` を Android 17 準拠の `audio` / `video` へリネーム。
  - `device/sony/yoshino-common`（`356e1cf6`）にて、4 GiB RAM 向けに `config_defaultPinnerServiceFiles` から `framework.jar` / `services.jar` / `SystemUI.apk` を除外し、`core-oj.jar` / `core-libart.jar` / `surfaceflinger` のみピン留め維持（約 194 MB の mlock RAM を回収）。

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
- **eBPF 4.19 相当バックポート・`clsact` qdisc・BTF 無効化**:
  - `kernel/sony/msm8998/include/uapi/linux/bpf.h`: `BPF_PROG_GET_NEXT_ID` / `BPF_MAP_GET_NEXT_ID`、`BPF_PROG_GET_FD_BY_ID` / `BPF_MAP_GET_FD_BY_ID`、`BPF_OBJ_GET_INFO_BY_FD`、`BPF_PROG_QUERY`、`BPF_MAP_FREEZE`、`BPF_MAP_TYPE_RINGBUF`、`BPF_F_RDONLY_PROG` / `BPF_F_WRONLY_PROG`、`BPF_CGROUP_INET4_BIND` / `BPF_CGROUP_INET4_CONNECT` / `BPF_CGROUP_UDP4_SENDMSG` / `BPF_CGROUP_UDP4_RECVMSG` を確認済み（`BPF_BTF_LOAD` は未定義）。
  - `clsact` qdisc / `NET_EGRESS` フック（`CONFIG_NET_SCH_INGRESS=y` / `CONFIG_NET_CLS_ACT=y`）、`bpf_ktime_get_boot_ns` ヘルパー（ID 125）、`bpf_ringbuf` の vmap・ゼロサイズ拒否修正、`rmnet_data` の `mac_header` オフセット修正、`ctnetlink` の `IPS_DYING` 設定を適用。
  - 追加修正（`SO-02K` 実機確認済み、`0c1f5bd58fe8`）: `bpf_helper_changes_skb_data()` に `bpf_skb_adjust_room` を追加、`BPF_PROG_TYPE_CGROUP_SOCK` 専用の `cg_sock_func_proto()` を分離して `sk_buff` 前提ヘルパーを除外、`__cgroup_bpf_run_filter_sk()` を `BPF_PROG_RUN_ARRAY` へ統一。`BPF_MAP_TYPE_LRU_HASH` 実実装（LNP / Loopback 用）は現時点の 4.19.0 実機検証の範囲では支障が確認されていないため様子見。
  - `CONFIG_DEBUG_INFO_BTF` は無効化し、`device/sony/yoshino-common` 側の `/system/etc/btf/vmlinux.btf` コピーおよび `/sys/kernel/btf/vmlinux` bind マウントも削除済み。`NetBpfLoad` 側の 4.19 以降向け BTF ロード・チェックは `packages_modules_Connectivity/0001` パッチ（`if (false && ...)`）でバイパス。
  - `device/sony/lilac/system_dcm.prop` にて `ro.bpf.kver_override=4.19.0` を設定。
- **`cgroup v2 freezer`・Binder 拡張・`binderfs`**:
  - `CONFIG_CGROUP_FREEZER=y`、`cgroup.freeze`（`kernel/sony/msm8998/kernel/cgroup.c`）。
  - 監査結果（`SO-02K` 実機確認済み）: `cgroup.freeze`・`cgroup.events`（`populated`/`frozen`）・`POLLPRI` 通知・SELinux ラベル（`u:object_r:cgroup_v2:s0`）とも整合。`SIGSTOP`/`ptrace` 時の `frozen` 未計上および `cgroup_destroy_locked()` 後の親 `cgroup_update_frozen()` は現時点の実機検証の範囲では支障が確認されていないため様子見。
  - セキュリティハードニング（`SO-02K` 実機確認済み、`01230903eb1f` / `device/sony/lilac` `2409a74`）: Binder（`BINDER_FREEZE` 権限/コンテキスト分離・UAF/リーク・`freeze_lock` 直列化等）、`cgroup v2 freezer`（`spin_lock_irq` 統一・`JOBCTL_TRAP_FREEZE` 整理・`cgroup_fork()` の `child->frozen = false` 初期化・`e_freeze` 直列化）、eBPF（IDR 先行公開 UAF・`lpm_trie`/`ringbuf`/`bpf_skb_adjust_room` 境界検査・`bpf_trace_printk` TOCTOU・`BPF_F_RDONLY_PROG`/`WRONLY_PROG` verifier 強制）の計 18 コミットと、`sepolicy/private/binder_xperm.te`（`hwbinder`/`vndbinder` の `allowxperm` 制限・`neverallowxperm`）を適用済み。`01afc29b917f` にてモジュールロード強化（`CONFIG_MODULE_SIG_FORCE=y`、`# CONFIG_MODULE_FORCE_UNLOAD is not set`）と `CONFIG_BPF_UNPRIV_DEFAULT_OFF=y` も適用しているが、起動完了後は `NetBpfLoad` が `/proc/sys/kernel/unprivileged_bpf_disabled` を `0` へ戻すため、起動後の非特権 `bpf()` 遮断は SELinux 依存。
  - `BINDER_FREEZE`、`BINDER_GET_FROZEN_INFO`、`BR_ONEWAY_SPAM_SUSPECT`、`BR_TRANSACTION_PENDING_FROZEN`（`kernel/sony/msm8998/include/uapi/linux/android/binder.h`）。
  - `CONFIG_ANDROID_BINDERFS=y`、`kernel/sony/msm8998/security/selinux/hooks.c` で `"binder"` に `SE_SBGENFS` を付与、`system/sepolicy/private/system_server.te` で `binderfs_logs` / `binderfs_logs_stats` の読取許可を確認済み。`CachedAppOptimizer.java` では `mBinderMonitorEnabled` が `false` の場合に `BINDER_ERROR_MSG` → `binderErrorInternal()` 経路へ入る分岐（実機での発火実績は未確認）。
  - 追加修正（`SO-02K` 実機確認済み、`c95839c39a15`）: `BINDER_GET_FROZEN_INFO` の `info->sync_recv` bit 1（`TXNS_PENDING_WHILE_FROZEN`）返却を追加し、`BINDER_WORK_RETURN_ERROR` の `binder_stat_br()` 集計を `e->cmd = BR_OK` 代入前の `cmd` に修正（`binder_logs/*_hashed` / `binder_logs/proc/` は様子見）。
  - 追加バックポート（`9aae599e6f38`, `916bb7ce1f33`）: `BC_REQUEST_FREEZE_NOTIFICATION` / `BC_CLEAR_FREEZE_NOTIFICATION` / `BC_FREEZE_NOTIFICATION_DONE` / `BR_FROZEN_BINDER` / `BR_CLEAR_FREEZE_NOTIFICATION_DONE` および `/dev/binderfs/features/freeze_notification` をバックポートし、`is_frozen` 中に `proc->todo` 待機をブロックしないよう修正。
  - 追加バックポート（`32c3fcb69111`, `7c2611ad5539`）: `/dev/binderfs/features/oneway_spam_detection` ノードを公開（`32c3fcb69111`）し、`BINDER_GET_EXTENDED_ERROR`（`_IOWR('b', 17, struct binder_extended_error)`）および `/dev/binderfs/features/extended_error` をバックポート（`7c2611ad5539`：`proc->inner_lock` 下の `thread->ee` 追跡・取得時 `BR_OK` リセット、`extra_buffers_size` オーバーフロー時の `-EINVAL` 修正、dead/frozen 返信時の `-ESRCH`/`-EAGAIN` 設定）。
  - `defconfig` で `CONFIG_DEBUG_ALIGN_RODATA`、`CONFIG_KSM`、`CONFIG_F2FS_FS`、`CONFIG_IOSCHED_MAPLE` 等の不要・デバッグ系設定を無効化（※当初 `# CONFIG_FTRACE is not set` としていたが、後述の `b792796e15e7` にて `CONFIG_IPC_LOGGING` 無効化とあわせて `CONFIG_FTRACE=y` + `CONFIG_ENABLE_DEFAULT_TRACERS=y` へ変更）。
  - 監査結果（`SO-02K` 実機確認済み）: `rmnet_data` の `mac_header` 補正・`ctnetlink` の `IPS_DYING` / `ENOENT`・`tracefs` / `traced` / `vold` / `lmkd` の動作は整合。重複していた `# CONFIG_KSM is not set` を削除（`b87b67f61a5f`）。`clsact` egress（`ffff:fff3` / 464XLAT 等）の実パケット転送は未検証。`init.yoshino.rc` の旧 LMK sysfs 書き込み残存は後述の P3-A で削除済み。
- **PSI・TCP BBR・`epoll_pwait2`**:
  - `CONFIG_PSI=y`（`psi_poll_work` 等の修正を含む）を有効化し、in-kernel LMK（`CONFIG_ANDROID_LOW_MEMORY_KILLER`）を無効化。`mm/vmstat` の合算カウンタ（`pgrefill`・`pgscan_*`）および `/proc/<pid>/status` の `RssAnon`・`RssFile`・`RssShmem` 出力を追加。
  - 追加修正（`SO-02K` 実機確認済み）: `window_update()` / `update_triggers()` の旧 stall 持ち越し修正および `PSI_CPU_FULL` トリガ拒否（`EINVAL`、`ccce6fffdf7f`）、`__alloc_pages_direct_compact()` / `try_to_free_mem_cgroup_pages()` の `psi_memstall` 計上（`8569bc4db20d`）。
  - 追加拡張（`06581640b8f8` / `SO-02K` 短時間スモーク確認済み）: `NR_MEMSTALL_RUNNING` / `TSK_MEMSTALL_RUNNING` を追加して `PSI_MEM_FULL` 判定（`tasks[NR_RUNNING] == tasks[NR_MEMSTALL_RUNNING]`）を修正し、`do_swap_page()`（`mm/memory.c`、swapin）および `workingset_refault()`（`mm/workingset.c`、`SetPageWorkingset`）・ページロック待機（`mm/filemap.c`、`!PageUptodate && PageWorkingset`）の `psi_memstall` フックを追加。`SO-02K`（SELinux `Enforcing`）にて `/proc/pressure/memory` の 2 行出力、`lmkd` の PSI 2 系統（`EPOLLPRI`）登録、ユーザー空間トリガ（`some 5000 500000`）の `POLLPRI` 発火、および軽負荷テスト（160 MiB 確保・解放）と通常バックグラウンド稼働での直接回収・`pswpin`・`workingset_refault` に伴う `some` / `full`（`total`・`avg10`/`avg60`）更新を確認済み（`psi: task underflow!` / `Oops` / `WARNING` / `avc: denied` 0 件）。未確認: `CONFIG_FUNCTION_TRACER` 無効のため `mm/filemap.c`（`PageWorkingset` 待機）単独の計測寄与分離、高負荷・スラッシング継続時の `lmkd` キル判定精度、長期稼働時の安定性。
  - `CONFIG_TCP_CONG_BBR=y`、`CONFIG_DEFAULT_BBR=y`、`CONFIG_DEFAULT_TCP_CONG="bbr"`、`CONFIG_NET_SCH_FQ=y`（実機 `SO-02K` で `tcp_congestion_control=bbr` / `default_qdisc=fq` を確認済み）。重複 `CONFIG_TCP_CONG_ADVANCED` 指定と未使用の `BIC` / `HTCP` を削除・無効化し、BBR / `tcp_info` 互換修正を適用。
  - `__NR_epoll_pwait2`（441、`kernel/sony/msm8998/include/uapi/asm-generic/unistd.h`）。
  - 追加修正・監査結果（`SO-02K` 実機確認済み）: `do_epoll_pwait2()` の極大 `tv_sec` オーバーフロー防止クランプ（`749cae45e3c9`）、32-bit compat の 64-bit `timespec`（16B）ABI 修正および `arch/arm64/include/asm/unistd32.h` への 441 番登録（`5437599f3403`、arm64/arm32 スモークテスト各 11 項目 PASS）。`epoll_pwait2` の ms 粒度丸めおよび `/proc/<pid>/status` の `RssShmem` 固定 `0 kB`（`RssFile` 合算）は 4.4 制約として現状維持（モバイルデータ `rmnet_data*` 側で `htb` qdisc と `rmnet_vnd_start_xmit()` の `skb_orphan()` により下層 `rmnet_ipa0` の `fq` ペーシングが非稼働だった制約は、下記 TCP Internal Pacing バックポートで解消済み）。
  - **TCP Internal Pacing バックポート（`5e4dccdee1cf`, `38041dc83283` / `kernel/sony/msm8998` `github-sony/lineage-24.0-dcm-stable` へ push 済み・`SO-02K` 実機検証済み）**:
    - `5e4dccdee1cf`（`net: tcp: backport internal pacing infrastructure (Linux 4.13)`、8 files / `+105/-3`）: `struct sock` の 4B アライメント穴へ `sk_pacing_status` を配置（arm64 でサイズ増加 0B）、`struct tcp_sock` 末尾に `pacing_timer` を追加、`tcp_tasklet_func()` の `TSQ_QUEUED` クリア順序修正、`sk_wmem_alloc` ベースの `tcp_pace_kick()`、`tcp_clear_xmit_timers()` での `hrtimer_cancel()` 同期停止、`fq_classify()` での `SK_PACING_FQ` 通知、`tcp_disconnect()` リセット、および `SO_MAX_PACING_RATE` 連携を実装。
    - `38041dc83283`（`net: tcp_bbr: enable internal pacing when fq qdisc is not used`）: `net/ipv4/tcp_bbr.c` の `bbr_init()` で `cmpxchg(&sk->sk_pacing_status, SK_PACING_NONE, SK_PACING_NEEDED)` を追加し、`fq` qdisc 非使用インターフェース（`rmnet_data0` 等）でも BBR ペーシングを有効化。
    - 実機検証結果（`SO-02K`、`4.4.302-JustinLin099 #34 SMP PREEMPT Mon Dec 28 06:25:36 JST 2026`、SELinux `Enforcing`、`net.ipv4.tcp_congestion_control=bbr`・`net.core.default_qdisc=fq`、`wlan0` は `mq`+`fq`、`rmnet_data0` は `htb 1: root`・`generic-segmentation-offload: on`）:
      - `wlan0`（`fq`）非発火確認: 1MB UP/DN で `fq` +1,431 pkt・`qdisc_watchdog` 415 回に対し `tcp_pace_kick` = 0 回（tracepoint 欠損 0）。
      - `rmnet_data0`（IPv4 / `htb`）発火確認: 2MB UP で `tcp_pace_kick` = 917 回（`qdisc_watchdog` = 0 回、`%si` 約 0.045%）。256KB UP/DN および `ss -ti` で低速制限回線（約 369〜463 kbps）への BBR 収束を確認。
      - `lo`（`SO_MAX_PACING_RATE` 10 Mbps）: IPv4 9.82 Mbps / Retr 0 / 47 回、IPv6 10.1 Mbps / Retr 0 / 46 回。
      - 短命・強制切断接続（計 100 本）後の `/proc/net/sockstat` でリーク 0（`orphan=0`, `inuse=1`, `mem=2`）、`dmesg` の異常ログ 0 件。
    - 注記（未測定項目）: `rmnet_data1`（IPv6）は一般インターネット向けではない PDN（IMS 側とみられる）のため外部接続未実施（IPv6 内部ペーシング経路自体は `lo` で確認済み）。検証 SIM は上下約 450 kbps の低速制限回線のため、高速 LTE（数十 Mbps 以上）での実負荷時割込数は未測定。
- **ユーザー空間・設定側の Linux 4.4 互換修正（`SO-02K` 実機確認済み）**:
  - `frameworks/base`（`24d502720eee`）: `CpuTimeInStateCollector` に `/proc/uid_time_in_state` フォールバック（43 ステップ・`10ms/tick`）を追加。
  - `device/sony/lilac`（`f9f2cd7`）: `power_profile.xml` に実機 `cpufreq` 準拠の `cpu.scaling_step_power.policy0`（19 要素: 518400〜1900800kHz）および `policy4`（24 要素: 806400〜2457600kHz）を追加（自動生成 RRO として `/vendor/overlay/` に配置）。`dumpsys batterystats` で全 43 ステップ（23.0〜128.0 mA / 3 ブラケット）および `Estimated power use (mAh)` の Global `cpu:`・UID 別 `cpu=` 出現を確認済み。
  - `frameworks/native`（`6cebc2d9ee`）: `cmds/installd/utils.cpp` の `copy_simple_file()` に `copy_file_range()` の `ENOSYS` 時 64 KiB `pread64`/`pwrite64` フォールバックを追加。実機で `installd` 正常起動・クラッシュなし、および `/data/local/tmp` 単体検証（`copy_file_range()` の `errno=38 (ENOSYS)`、空ファイル / 1,234 B / 200,000 B 複数チャンク / EOF / `size` 切り詰め）で全ケース PASS を確認済み（`copyAppDataPath` の Binder 経由直接実行自体は未実施）。
  - `device/sony/yoshino-common`（`be6f1ad1`）: `system.prop` で `ro.vendor.sensors.smd=true` を有効化し、`Significant Motion Detector`（QTI / `type=17`, `wakeUp`）が `DeviceIdleController` の `mMotionSensor` として登録されるように修正。2 時間静止放置テストで Deep Doze 遷移（`deep-idle` -> `deep-maint` -> `deep-idle`）を確認済み（移動時の SMD 発火による解除および長期消費電力は未確認）。
  - `device/sony/yoshino-common`（`43eccced`、A-2 Wi-Fi Deep Doze 切断対策）: `config/wifi/WCNSS_qcom_cfg.ini` で `gEnablePowerSaveOffload=2` を `gEnablePowerSaveOffload=1` へ変更（QPower 無効化、`gEnableBmps=1` は維持）。
    - 実測結果（`SO-02K`、クリーンフラッシュ、SIM なし、画面オフ放置）:
      - 計測: バッテリー駆動 `4h 17m 29s`、Deep Doze `4h 13m 49s`（98.6%・3回・最長 `2h 0m 0s`）
      - 切断（`reason=7`）: `0` 回（変更前は `6h51m` で 44 回以上）
      - `Wifi kernel active time`: `67.4%`（`2h 53m 31s`、初期同期の約 250MB 超通信込み / `gEnableBmps=0` 時は `97.66%`）
      - `WiFi Scan time`: `0.1%`（`10s 901ms`）
      - 消費電力: `Computed drain` `74.0` mAh（約 `17.2` mA）/ 下側集計 `97.2` mAh（約 `22.6` mA）、`Screen off discharge` `140` mAh（約 `32.6` mA）（`gEnableBmps=0` 時は `85.2` mA）
- **追加セキュリティハードニング・攻撃面削減・設定整理（P1〜P3-B / `SO-02K` 実機確認済み）**:
  - **SELinux / DAC / cmdline（P1・P2）**:
    - `device/sony/yoshino-common`（`ad827398`〜`0e391114`）: `init` の未使用 `module_load`・`vendor_init` の広範権限・kgsl/BTF 旧 sepolicy・`hal_power_default` / `rmt_storage` の未使用 `debugfs_*` ルール・`corefile` トリガーを削除。`/sys/kernel/debug` を `0750 root system` に縮小し、cmdline を `oops=panic` 化および `msm_poweroff.download_mode=0` を追加。
    - `device/sony/lilac`（`ae8e2b7`, `14b2318`）＋ `device/qcom/sepolicy-legacy-um`（`0b841f32` / `patches/device_qcom_sepolicy-legacy-um/0001`）: `untrusted_app_all` / `isolated_app_all` の `/dev/adsprpc-smd`（`qdsp_device`）・`/dev/msm_npu`（`npu_device`）直接アクセスを制限（`neverallow` ガード付き）。あわせて `sepolicy/private/lilac_display_ion.te` にて `{ untrusted_app_all ephemeral_app }` の `/dev/ion`（`ion_device`）ioctl を gralloc 実使用の 6 種（`ION_IOC_{ALLOC,FREE,MAP,SHARE,IMPORT,CUSTOM}`: `0x4900-0x4902, 0x4904-0x4906`）のみ `allowxperm` 許可＋補集合 `neverallowxperm` を適用。
    - ※`PRODUCT_SET_DEBUGFS_RESTRICTIONS := true` は見送り（Linux 4.4 に `/sys/class/wakeup` がなく `KernelWakelockReader` が `/d/wakeup_sources` に依存するため、および `init-debug.rc` による `0755` 上書き・`tracefs` 配下の `umount /sys/kernel/debug` 競合を回避するため。代わりに `init.yoshino.rc` の `0750 root system` と個別 sepolicy 削減で対応）。
  - **カーネル `defconfig` ハードニング・攻撃面削減（P1・P3-A・P3-B）**:
    - `kernel/sony/msm8998`（`16a36d20baab` / `c597892faea8` / `42ff8e13891a`）: `ARCH_MMAP_RND_BITS=24`、`DEBUG_LIST`、`BUG_ON_DATA_CORRUPTION`、`SCHED_STACK_END_CHECK`、`SECURITY_DMESG_RESTRICT`、`SYN_COOKIES`、`PANIC_ON_OOPS`、`DEBUG_SET_MODULE_RONX` を有効化。未使用デバッグ・サブシステム（`REGMAP_ALLOW_WRITE_DEBUGFS`, `VIDEO_ADV_DEBUG`, `MMC_TEST`, `USB_EHSET_TEST_FIXTURE`, `BT_DEBUGFS`, `CMA_DEBUGFS`, `SDFAT_DEBUG`, `SECURITY_SMACK`, `ECRYPT_FS`, `MEDIA_DIGITAL_TV_SUPPORT`, `IP_PNP`）、L2TP / PPP（17 項目）、未使用 Netfilter ALG・旧プロトコル・`BRIDGE_NF_EBTABLES`・`IP_NF_ARPTABLES`・未使用 XT Target（`HARDIDLETIMER`/`NETMAP`/`NOTRACK`/`TEE`/`TRACE`）、および `CORESIGHT` 配下 12 項目＋`USB_F_QDSS` / `USB_CONFIGFS_F_QDSS`（計 14 項目）を無効化。
    - ※`netd` テザリング（`TetherController`）必須の 7 項目（`NETFILTER_XT_TARGET_CT`, `NF_CONNTRACK_{FTP,PPTP}`, `NF_NAT_{FTP,PPTP}`, `NF_CT_PROTO_GRE`, `NF_NAT_PROTO_GRE`）および `ARM_AMBA` は維持し、Wi-Fi テザリング（`wlan2`・BPF オフロード）・GPU（`kgsl`）・USB（MTP/ADB）・ディープスリープの正常動作を実機確認済み。
    - 電源・安定性関連の既適用設定: `965fd61bc7d6` にて `msm8998` の CPU 電圧・CPR・mem-acc しきい値を純正値へ復元、`30b21e24e083` にて `CONFIG_PM_WAKELOCKS_GC=y`（解放済みユーザー空間 wakelock の GC）を有効化。
  - **Power HAL / `init` RC 清掃（P3-A）**:
    - `device/sony/lilac`（`2a6f5ec`）: `config/power/powerhint.json` からデッド定義（`ThermalMode` / `VIDEO_ENCODE` / `CAMERA_STREAMING` / `AUDIO_STREAMING`）を削除し、`VR_MODE` を `Power.cpp` 整合の `VR` へリネーム、さらに `LOW_POWER` ヒントを追加（バッテリーセーバー時の Little max `1478400` / Big max `1574400` / GPU max `414000000` クランプと復帰を実機確認済み）。なお `/dev/stune/top-app/schedtune.boost` が常に `1` を示す挙動はカーネル既存コミット `56c713115382`（`kernel/sched/tune.c` `boost_write()` の `top-app` 向けハードコード `boost = 1`）による仕様であり、後述の監査整理で `powerhint.json` 側の空振り定義（`TASchedtuneBoost`）を削除。
    - `device/sony/yoshino-common`（`fade603c`）: `init.yoshino.{qcom,srv,}.rc` から `/sys/kernel/debug/msm_core/{enable,ptable}` の `chown`、非標準 TCP 5555 ADB トリガー（`adb.network.port.es`）、不在の `qbcharger`・`lowmemorykiller`・`msm_sdcc`・`MPU6050`/`apds9930`・`hci_smd`/`hci_uart`/`radio_iris_transport`・重複 `mkdir`/`wake_lock` を削除（`chmod 440 /proc/net/unix` はコメント整理のうえ維持）。
- **追加取り込み・WPA3 SoftAP 対応（`lineage_lilac_dcm-signed-20261225-r2` / `SO-02K` 実機確認済み）**:
  - **カーネル取り込み（`kernel/sony/msm8998` / [`justinlin099/android_kernel_sony_msm8998`](https://github.com/justinlin099/android_kernel_sony_msm8998) `lineage-24.0-evox-lilac` からの cherry-pick・抽出取り込み / Author: `JustinLin099`）**:
    - `a06672e31493`（`136c99423608` ベース、既存 `98cc05eee424` と統合）: `kernel/cpuset.c` の残り 8 箇所の `cgroup_subsys_on_dfl(cpuset_cgrp_subsys)` を `is_in_v2_mode()` へ補完し、`cpuset_bind()` で `WRITE_ONCE`/`READ_ONCE` キャッシュ化。
    - `05da503c0b92`（`118738c55f68` を `cherry-pick -x`）: `memfd` の `F_SEAL_FUTURE_WRITE` バックポート（upstream `ab3948f58ff84` 由来）。
    - `32106b030a35`（`74adadefc6db` から一部抽出）: `drivers/staging/android/ion/msm/msm_ion.c` の `ion_pages_cache_ops()` 境界チェック・`NULL` チェック・`sg->offset` 加算修正のみ適用。
    - `d618ec7d1138`（`74adadefc6db` から一部抽出）: `qcacld-3.0` の WPA3 SoftAP 向け RSNXE（EID 244）保持・転送修正（重複 `#include "cfg_api.h"` は除外）。
  - **Wi-Fi Overlay（`device/sony/yoshino-common` `5360e48d0b54`）**: `rro_overlays/WifiOverlay/res/values/config.xml` に `config_wifi_softap_sae_supported=true` を追加し、`SoftApCapability` の `SOFTAP_FEATURE_WPA3_SAE` を有効化（既存の `hostapd` AIDL v2 `CONFIG_SAE=y` および `qcacld-3.0` SAE/RSNXE 対応と整合）。
    - ※注意点: 本設定により、未設定（初期生成）時の既定 SoftAP セキュリティが従来の WPA2-PSK から **WPA2/WPA3 移行モード（`SECURITY_TYPE_WPA3_SAE_TRANSITION`）** に変わります（既存保存済み設定は維持、設定画面から WPA2 / WPA3 / WPA2+WPA3 を選択可能）。
- **監査反映・追加整理（`lineage-24.0-dcm-stable` / `SO-02K` 実機確認済み）**:
  - **UFS 寿命クエリ・`hidl/light` ガード**: `device/sony/yoshino-common`（`969ebc58`）で `config/init/fstab.yoshino` の `/data` へ `sysfs_path=/sys/devices/soc/1da4000.ufshc` を追加（`SO-02K` 実機 `/vendor/etc/fstab.lilac` 反映・`health_descriptor/life_time_estimation_a` 存在確認済み）。`device/sony/lilac`（`96d836e`）で ROM 側が `hardware/interfaces/light/2.0/Android.bp` を提供する場合に `hidl/light` を除外するガードを追加。
  - **`/dev/cpuset` 整理・重複マウント削除**: `thermal-engine.conf` のホットプラグ順（CPU `7→6→5→4`）と整合するよう `device/sony/yoshino-common/config/init/init.yoshino.pwr.rc` を整理（`on boot` で全グループ `0-3` → `0-7` 初期化、`sys.boot_completed=1` で `top-app` / `camera-daemon` = `0-7`、`foreground` / `foreground_window` = `0-5`、`background` = `0-1`、`system-background` / `restricted` = `0-3`、廃止済みの `foreground/boost` 削除）。あわせて重複マウント・冗長スクリプト（`device/sony/lilac` の `init.lilac-cpuset.{rc,sh}` および `device.mk` からのコピー、`device/sony/yoshino-common` の `sepolicy/vendor/lilac_cpuset.te`・`file_contexts` エントリ）を削除。
  - **`schedtune` / PowerHAL 整合**: カーネル `56c713115382`（`top-app=1` 固定）を維持しつつ、`device/sony/lilac/config/power/powerhint.json` から空振りしていた `TASchedtuneBoost` ノードおよび `INTERACTION` / `LOW_POWER` アクションを削除し、`device/sony/yoshino-common/config/init/init.yoshino.pwr.rc` の `on init` 初期値表記も `1` へ統一（※その後、後述の `d91cf8007396` / `0ab00025` にて `/dev/stune` から `/dev/cpuctl` + cgroup `uclamp` へ移行済み）。
  - **dead config・残存設定クリーンアップ**: `kernel/sony/msm8998/arch/arm64/configs/lineage-msm8998-yoshino-lilac_dcm_defconfig` から dead config 6 件（`CONFIG_ZRAM_HIDE_LZO`, `CONFIG_ZRAM_DEFAULT_COMP_ALGORITHM`, `CONFIG_KRETPROBES`, `CONFIG_CPU_FREQ_SWITCH_PROFILER`, `CONFIG_TRACING_EVENTS_GPIO`, `CONFIG_MEDIA_ATTACH`）を削除し、未使用 I/O スケジューラ（`CONFIG_IOSCHED_FIOPS`, `CONFIG_IOSCHED_ZEN`）を明示無効化（`CONFIG_DEBUG_INFO=y` はクラッシュ解析用に維持）。`device/sony/yoshino-common/config/init/init.yoshino.rc` から未使用の `allocstall_threshold 0` を削除（`comp_algorithm lz4` は維持）、`device/sony/lilac/system_dcm.prop` から `ro.incremental.enable=true` を削除。
  - **追加デバッグ削減・残存設定整理（`b792796e15e7`, `34beb917`, `de385bfd`）**:
    - `kernel/sony/msm8998`（`b792796e15e7`）: `lilac_dcm_defconfig` で `CONFIG_KSWAPD_CPU_AFFINITY_MASK="f"`（CPU 0-3 固定）を設定し、`CONFIG_QCOM_RTB` / `CONFIG_QCOM_RTB_SEPARATE_CPUS`・`CONFIG_IPC_LOGGING`・`CONFIG_FB_MSM_MDSS_XLOG_DEBUG`・`CONFIG_DYNAMIC_DEBUG`・`CONFIG_SCSI_LOGGING`・`CONFIG_MMC_PERF_PROFILING`・`CONFIG_QCOM_DCC`・`CONFIG_MSM_RPM_LOG`・`CONFIG_MSM_RPM_RBCPR_STATS_V2_LOG`・`CONFIG_SUBSYS_LAST_ERR_LOG`・`CONFIG_LAST_LOGS`・`CONFIG_SDFAT_STATISTICS`・`CONFIG_KALLSYMS_ALL`・`CONFIG_COREDUMP`・`CONFIG_ELF_CORE` を無効化（`CONFIG_ELFCORE`・`CONFIG_DEBUG_KERNEL`・`CONFIG_DEBUG_FS`・`CONFIG_SCHED_DEBUG`・`CONFIG_SCHEDSTATS`・`CONFIG_AUDIT`・`CONFIG_MAGIC_SYSRQ`・`CONFIG_DEBUG_INFO` は維持）。あわせて `/sys/kernel/tracing` 維持のため `CONFIG_FTRACE=y` + `CONFIG_ENABLE_DEFAULT_TRACERS=y`（`FUNCTION_TRACER`・`TRACING_EVENTS_GPIO` 無効）を有効化。
    - `device/sony/yoshino-common`（`34beb917`, `de385bfd`）: `BoardConfigPlatform.mk` の未対応 cmdline（`sched_enable_hmp=0` / `sched_enable_power_aware=1`）、`init.yoshino.rc` の空振り `rm`・`lost+found` 未展開 glob `exec`・不要になった `/sys/module/msm_rtb/parameters/enable` 書き込み（`de385bfd`）、`init.yoshino.qcom.rc` の重複 `/data/vendor/camera` `mkdir`、`system.prop` の `debug.sf.hw`・重複 `persist.vendor.data.mode`、`vendor.prop` の未使用 `net.tcp.2g_init_rwnd`・`net.tcp.buffersize.*`、`overlay` の存在しない `config_adoptableStorage`、および残存 `adb_network_prop` sepolicy ルールを削除。
  - **20261225-r3 署名ビルド実機確認（`lineage-24.0-20261225-r3-UNOFFICIAL-signed-lilac_dcm.zip` / `SO-02K` 実機でクリーンフラッシュ・起動確認済み）**:
    - SELinux: `Enforcing`
    - `/dev/cpuset`: `top-app` / `camera-daemon` = `0-7`、`foreground` / `foreground_window` = `0-5`、`background` = `0-1`、`system-background` / `restricted` = `0-3`、`foreground/boost` 不在
    - `/dev/stune/top-app/schedtune.boost`: `1`
    - `ro.incremental.enable`: 空（削除済み）、`ro.fuse.bpf.is_running`: `false`
    - `/vendor/etc/init/init.lilac-cpuset.rc`・`/vendor/bin/init.lilac-cpuset.sh`: 不在
    - ZRAM: 3 GiB（`3221225472` B）、`comp_algorithm`: `[lz4]`
    - `sda` I/O スケジューラ: `noop deadline [cfq]`（`fiops` / `zen` なし）
    - `vmpressure` `allocstall_threshold`: `70`
- **Multi-Gen LRU（MGLRU / zone-based 実装）**:
  - `kernel/sony/msm8998`（`5c58a30b4c65`〜`b21a37637cb6`, `4ef2bf244425`, `00b199c08da5`）: 上流 Linux の Multi-Gen LRU 設計（Yu Zhao, Google LLC）を参考に、Linux 4.4 の zone 単位 `lruvec` 向けに `mm/lru_gen.c` として新規実装（`SPDX-License-Identifier: GPL-2.0` および上流設計クレジット記載済み、`4ef2bf244425`）。`lineage-msm8998-yoshino-lilac_dcm_defconfig` にて `CONFIG_LRU_GEN=y`・`CONFIG_LRU_GEN_ENABLED=y` を有効化（起動時既定 `enabled=0x0003`: コア aging/eviction + ページテーブルウォーク / 64 PTE look-around・`!CONFIG_ARM64_HW_AFDBM` 向けバッチ TLB flush・`mm/workingset.c` のファイルキャッシュ refault 連携・4.4 kswapd/direct reclaim 整合の `min_ttl_ms` 保護）。さらに `00b199c08da5` で anon/swap workingset refault フィードバックを追加し、`fs/fuse/dev.c` の `fuse_check_page()` における `PG_workingset` / `LRU_GEN_MASK` / `LRU_REFS_MASK` 除外マスクを整合（`edeeba82e136`）。
  - 制御・確認ノード: `/sys/kernel/mm/lru_gen/{enabled,min_ttl_ms}`（`0x0` / `0x1` / `0x3` のランタイム切替対応、HW AF 更新が必要な non-leaf young bit `0x4` は未対応で `-EOPNOTSUPP`）および `/sys/kernel/debug/lru_gen`。
  - `device/sony/yoshino-common`（`f075cb4b`）: `config/init/init.yoshino.rc` の `on property:sys.boot_completed=1` で `/sys/kernel/mm/lru_gen/min_ttl_ms` へ `1000` を設定し、`sepolicy/vendor/{file.te,genfs_contexts,vendor_init.te}` で `sysfs_lru_gen_min_ttl_ms` ラベルおよび `vendor_init` 書込許可を追加。
  - 放置検証済み（`SO-02K` / 約 15.8 時間放置、`CONFIG_SUSPEND_SKIP_SYNC=y` と併行実施）: `enabled=0x0003` 下で `pswpin=190,838`・`pswpout=407,557`・`workingset_refault=485,171`・`workingset_activate=227,199`（`workingset_nodereclaim=0`）が稼働し、クラッシュ・ANR・tombstone・OOM・`WARN`/`BUG` 0 件を確認済み。
  - 制約: `0x4`（non-leaf young bit）は未実装。`CONFIG_LRU_GEN=y` は `lilac_dcm_defconfig` のみ有効（非 DCM `lilac_defconfig` は未設定）。
- **Util Clamping（uclamp: タスク単位＋cgroup `/dev/cpuctl` 移行）および PowerHAL ADPF（`SO-02K` 実機検証済み）**:
  - `kernel/sony/msm8998`（`a8129e7906b6`, `6967976695bb`, `d91cf8007396`, `d68333d394b1`）: `lineage-msm8998-yoshino-lilac_dcm_defconfig` にて `CONFIG_UCLAMP_TASK=y`・`CONFIG_UCLAMP_BUCKETS_COUNT=20`・`CONFIG_UCLAMP_TASK_GROUP=y` を有効化し、`# CONFIG_RT_GROUP_SCHED is not set` へ変更（`CONFIG_FAIR_GROUP_SCHED=y`・`CONFIG_SCHED_WALT=y`・`CONFIG_DEFAULT_USE_ENERGY_AWARE=y` は維持）。タスク単位 uclamp（`a8129e7906b6` / `6967976695bb`: `struct sched_attr` VER1、`rq` バケット追跡、`fair` / `rt` / `cpufreq_schedutil` 統合）および cgroup uclamp（`d91cf8007396`: `cpu.uclamp.{min,max,latency_sensitive}` の `CFTYPE_NOT_ON_ROOT` 登録・パーセント解析 `uclamp_parse_percent()`・親子階層伝播・アクティブタスク再計算、`fair.c` / `rt.c` への `uclamp_latency_sensitive()` 統合、`RT_GROUP_SCHED` 無効化による `/dev/cpuctl` 配下での RT タスク移動対応）に加え、`d68333d394b1` で `lilac_dcm_defconfig` の `CONFIG_SCHED_TUNE` / `CONFIG_CGROUP_SCHEDTUNE` を無効化し、`init/Kconfig` の重複 `config CGROUP_SCHEDTUNE` 定義を削除するとともに `include/linux/sched.h`・`kernel/sched/sched.h`・`kernel/sched/rt.c` の RT `schedtune_timer` 系を `#ifdef CONFIG_SCHED_TUNE` ガード＋スタブ化。
  - カーネル実機確認（`SO-02K` / カーネル `#39`・`#40`）: タスク単位の `uclamp_min=512` BIG コア移行・`uclamp_max=256` 頭打ち、および `d91cf8007396` での `CFTYPE_NOT_ON_ROOT`・パーサ境界値・`SCHED_FIFO` 移動・親子階層伝播・アクティブタスク再計算（20 サイクル切替後リーク 0）・`cpu7` hotplug 整合に加え、`d68333d394b1`（`#40`）で `.config` 展開、`/proc/cgroups` からの `schedtune` 消失・`/proc/sys/kernel/sched_cfs_boost` 不在、`/dev/cpuctl` uclamp・ADPF・RT タスク動作、Aperture スモーク（主要サービス PID 不変・クラッシュ / ANR / tombstone / 関連 `avc: denied`・`dmesg` 警告 0 件）を確認済み。
  - `device/sony/yoshino-common`（`8043086b`）: `vendor.prop` に `vendor.powerhal.adpf.{rate=16666666,uclamp=true,uclamp_min.high_limit=512,uclamp_min.low_limit=0,uclamp_min.granularity=5}` を設定して既存 AIDL V2 PowerHAL（`android.hardware.power-service.yoshino-libperfmgr`）の ADPF を有効化。`PowerSessionManager.{cpp,h}` から cgroup uclamp 非対応環境で空振りする `ResetUclampGrp` / `NoResetUclampGrp` の `SetTaskProfiles` 呼び出しを削除、`Power::dump()` に `AdpfRateNs` 出力を追加し、`sepolicy/vendor/hal_power_default.te` に `mlstrustedsubject`・`self:capability sys_nice`・`{ appdomain system_server }:process setsched` を追加。
  - `device/sony/yoshino-common`（`0ab00025`）: `platform/config-files.mk` から `cgroups_28.json` / `task_profiles_28.json` のコピーを削除して AOSP 標準 `/etc/{cgroups,task_profiles}.json`（`/dev/cpuctl` のみマウント・`/dev/stune` 非マウント）を有効化。`config/init/init.yoshino.pwr.rc` から `/dev/stune/*` 書き込みを削除し、`on boot` にて全 10 グループ（`foreground`, `foreground_window`, `top-app`, `background`, `system`, `system-background`, `rt`, `camera-daemon`, `dex2oat`, `nnapi-hal`）の `cpu.uclamp.{min,max,latency_sensitive}` 権限（`system:system 0664`）・保守的初期値（`foreground`/`foreground_window`/`rt`/`camera-daemon`: `latency_sensitive=1`、`top-app`: `min=1`/`latency_sensitive=1`、`background`: `max` 維持）・`CONFIG_FAIR_GROUP_SCHED=y` 向け `cpu.shares`（`top-app`/`rt`/`camera-daemon`/`system`=20480、`foreground`/`foreground_window`=10240、`system-background`/`nnapi-hal`=2048、`background`=1024、`dex2oat`=512）を設定。あわせて `config/init/cacaoserver.rc` の `writepid` を `task_profiles CameraServiceCapacity MaxPerformance` へ統一。
  - PowerHAL 実機確認（`SO-02K` / SELinux `Enforcing`）: `Power::dump()`（`HintManager Running: true` / `AdpfRateNs: 16666666`）、`dumpsys performance_hint`（`HintSessionPreferredRate: 16666666` / `Hint Session Support: true`）、起動直後からの `com.android.systemui` セッション、`debug.hwui.use_hint_manager=true` 一時設定時の HWUI セッション生成、`avc: denied` および PowerHAL エラーログ 0 件を確認済み。
  - `/dev/cpuctl` 移行実機確認（`SO-02K` / SELinux `Enforcing`）: `/dev/stune` 非マウント・`/dev/cpuctl` マウント・`/vendor/etc/{cgroups,task_profiles}.json` 不在、全 10 グループの権限（`1000:1000 0664`）および反映値、`cpu4` 固定 4 秒間の `cpu.shares` 実負荷競合（`top-app:dex2oat` = `97.55%:2.45%` [`39.80:1`]、`top-app:background` = `95.34%:4.66%` [`20.47:1`]）、Settings の `top-app` → `background` 遷移、カメラ起動（`cameraserver`/`cacaoserver`/`camera.provider` とも `cpuset:/camera-daemon`・`cpu:/top-app`、主要サービス PID 不変・tombstones/ANR 0 件）、PowerHAL/ADPF 稼働、`cgroup`/`cpuctl`/`stune`/`uclamp`/`sched` 関連 `avc: denied` およびカーネル警告 0 件を確認済み。
  - 制約・注意事項:
    - `CONFIG_SCHED_TUNE` / `CONFIG_CGROUP_SCHEDTUNE` は `d68333d394b1` で `lilac_dcm_defconfig` から無効化済み（非 DCM `lilac_defconfig` 等は従来構成を維持）。`background/cpu.uclamp.max` は初回設定として既定 `max` を維持。
    - `su` 未搭載ビルドのため `uid=1000` プロセスからの `cpu.uclamp.*` 直接書込は未実施（DAC `1000:1000 0664`・`u:object_r:cgroup:s0` ラベル・`root` での書込/復元・`uid=2000(shell)` 書込不可の境界を確認済み）。
    - 非 `lilac` 向けの共通 `device/sony/yoshino-common/config/power/powerhint.json`（`TARGET_USE_CUSTOM_POWERHINT=false` 端末用）には旧 `TASchedtuneBoost` が残存（`lilac` は独自 `powerhint.json` 使用のため影響なし）。
    - PowerHAL は AIDL V2 構成のため、`debug.hwui.use_hint_manager` は既定 `false` 維持（V2 既定 PID の初期ブースト／`sPidIInit` による電力・発熱増および V4 `setThreads`/`sendHint` 非対応を考慮）。SurfaceFlinger ADPF（`debug.sf.enable_adpf_cpu_hint`）も V2 の `sendHint` 非対応のため既定 `false` 維持。
    - `CONFIG_UCLAMP_TASK=y`・`CONFIG_UCLAMP_TASK_GROUP=y`・`# CONFIG_RT_GROUP_SCHED is not set` は `lilac_dcm_defconfig` のみ適用（非 DCM `lilac_defconfig` 等は未反映）。
- **メモリ管理バックポート拡張および Phase 1 チューニング（`SO-02K` 短時間スモーク・設定反映確認済み）**:
  - `kernel/sony/msm8998`（`43dfe7221530`, `26413ac7a30c`）:
    - `43dfe7221530`: Linux 4.6 由来の `/proc/sys/vm/watermark_scale_factor` sysctl（範囲 `1..1000`、既定 `10`、`__setup_per_zone_wmarks()` でのゾーン watermark 間隔再計算）をバックポート（`init` 側の上書きは未設定で既定 `10` を維持）。
    - `26413ac7a30c`: `__NR_process_mrelease`（448、arm64 および 32-bit compat `arch/arm64/include/asm/unistd32.h` 両対応）、`pidfd_get_pid()`、`MMF_OOM_SKIP` / `MMF_UNSTABLE`（`handle_mm_fault()` の `VM_FAULT_SIGBUS` 返却）、および `__oom_reap_task_mm()` をバックポート（`flags == 0`、終了中かつ非 coredump プロセスの匿名・非共有 VMA を解放）。
  - `device/sony/yoshino-common`（`5541b544`）:
    - `config/init/fstab.yoshino`: `/data`（ext4）マウントオプションへ `lazytime` を追加。
    - `config/init/init.yoshino.pwr.rc`（`on property:sys.boot_completed=1`）: `/sys/kernel/rcu_expedited` へ `0` を設定（`sepolicy/vendor/{file.te,genfs_contexts,vendor_init.te}` で `sysfs_rcu_expedited` ラベルおよび `vendor_init` 書込許可を追加）し、`soc:qcom,memlat-cpu0` / `soc:qcom,memlat-cpu4` の `mem_latency` ガバナ（`polling_interval=10`, `ratio_ceil=400`）を有効化。
    - `config/init/init.yoshino.rc`: `on boot` で `tcp_slow_start_after_idle=0`・`tcp_notsent_lowat=131072` を設定、`on property:sys.boot_completed=1` で `vm/page-cluster=0` を追加。
    - `vendor.prop`: LMKD 向けに `ro.lmk.{kill_heaviest_task=true,kill_timeout_ms=100,swap_free_low_percentage=20,psi_partial_stall_ms=70,thrashing_limit=100,thrashing_limit_decay=10}` を設定。
  - 実機確認済み（`SO-02K` / SELinux `Enforcing`）:
    - `26413ac7a30c`（`process_mrelease` syscall 448）: arm64 および 32-bit compat 両方の単体テストで全 7 項目 PASS（不正 flags `-EINVAL`、不正 fd / 非 pidfd `-EBADF`、非終了プロセス `-EINVAL`、終了中プロセスの `0` 返却と `do_exit()` 完了前の匿名 RSS 解放（`8184〜8185 → 0 pages`）、2 回目呼び出しの冪等 `0`、`wait4` 後の `-ESRCH`）、および `lmkd` 起動時認識（`lmkd_reaper0` / `lmkd_reaper1` 生成）を確認済み。
    - `43dfe7221530` / `5541b544`: 実機反映（`watermark_scale_factor=10`、`/data` `lazytime`、`rcu_expedited=0`、`memlat-cpu0`/`cpu4` の `mem_latency` `10`/`400`、`vm/page-cluster=0`、`tcp_slow_start_after_idle=0`、`tcp_notsent_lowat=131072`、`ro.lmk.*` 6 項目、`avc: denied` 0 件）および短時間負荷における `memlat-cpu0`（`1525→7759→1525`）・`memlat-cpu4`（`3143→13763→3143`）の周波数遷移を確認済み。
  - 補足・未確認:
    - 補足: `kernel/sony/msm8998`（`3652f83db0e5`）にて 32-bit compat（`arch/arm64/include/asm/unistd32.h`）へ `mlock2`（390）および `pidfd_send_signal`（424）を登録済み。
    - 未確認: 実メモリ逼迫時の `lmkd_reaper` による `process_mrelease()` 実行実績、`mmap_sem` 競合（`-EAGAIN`/`-EINTR`）・`MMF_UNSTABLE` による兄弟スレッド `VM_FAULT_SIGBUS`・coredump 中（`-EINVAL`）の経路、高負荷・連続アプリ切替・長期稼働時のメモリ回収挙動・体感・消費電力への影響、および `watermark_scale_factor` 値変更時の挙動。
- **報告専用 AIDL Thermal HAL（`android.hardware.thermal-service.pixel` / `SO-02K` 実機検証済み）**:
  - `device/sony/yoshino-common`（`f683208f`, `0cc2a130`, `0d56eadd`, `9b7ace77`）:
    - `platform.mk`（`PRODUCT_SOONG_NAMESPACES` へ `hardware/google/pixel/{pixelstats,thermal}` 追加）・`platform/hardware.mk`・`platform/config-files.mk` にて、報告専用の AIDL V3 Thermal HAL（`android.hardware.thermal-service.pixel`）を導入。実制御・シャットダウン権限は既存 Sony `thermal-engine` に残置。
    - `config/thermal/thermal_info_config.json`: `"CoolingDevices": []`、`SendPowerHint: false`、全センサ `HotThreshold[6]`（SHUTDOWN）を `"NAN"` 固定。物理センサ `msm_therm` / `bms` を `Hidden: true, SendCallback: false` として仮想センサ `VIRTUAL-SKIN`（`Multiplier: 0.1`、`HotThreshold: ["NAN", 43.0, 46.9, 50.5, 53.5, 56.6, "NAN"]`）および `VIRTUAL-BATTERY`（`Multiplier: 0.001`、`HotThreshold: ["NAN", 42.0, 45.0, 50.0, 55.0, 60.0, "NAN"]`、`PollingDelay: 5000` / `PassiveDelay: 2000`）でラップ監視し、CPU 8 センサ（`tsens_tz_sensor1..4, 7..10`）および GPU（`tsens_tz_sensor13`）はオンデマンド読取専用（`SendCallback: false`）で定義。
    - `config/init/init.yoshino.srv.rc`（`on boot` で `vendor.thermal.link_ready=1`）および `sepolicy/vendor/{file_contexts,hal_thermal_default.te,property.te,property_contexts,vendor_init.te}` を追加（`hal_thermal_default` の `sysfs_thermal` 権限は `r_dir_file` のみで `w_file_perms` なし、`vendor_thermal_prop` / `hal_power` / `fwk_stats_service` 付与）。
    - `0cc2a130`: `vendor.thermal.` の `vendor_thermal_prop` ラベル化に伴い、`device/sony/yoshino-common/config/power/powerhint.json` に残存していた未使用の `ThermalMode`（`vendor.thermal.vr_mode`）ノードおよび `VR_MODE` / `VR_SUSTAINED_PERFORMANCE` アクションを削除（`lilac` 固有の `config/power/powerhint.json` 側では `2a6f5ec` で削除済み）。
    - `0d56eadd` / `9b7ace77`: `vendor.thermal.` の `vendor_thermal_prop` ラベル化（`f683208f`）に伴いカメラ起動時に拒否されていた `hal_camera_somc`（`libcammw_util.so`）からの `vendor.thermal.camera.kill` 読取を復旧（`0d56eadd` で一時的に `vendor_thermal_prop` 読取を追加＋併せて `qtidataservices_app` へ AOSP `GraphicsEnv` 起動時参照の `zygote_config_prop` 読取を付与）したうえで、`9b7ace77` にて `vendor.thermal.camera.kill` を専用型 `vendor_thermal_camera_prop` へ最長一致で分離し、`thermal-engine`（70°C `s_cam_kill`）への `set_prop` 付与と `hal_camera_somc` 側の最小権限化（`vendor_thermal_camera_prop` のみ読取）を実施。
  - 実機検証済み（`SO-02K` / SELinux `Enforcing`）:
    - `ThermalHAL AIDL 3 connected: yes`、`thermal-engine` との共存（両プロセス再起動・異常終了なし）、`avc: denied` 0 件を確認済み。
    - 軽負荷試験（CPU 負荷約 25 秒＋負荷後 30 秒）にて `VIRTUAL-SKIN`（`19.0 → 22.8 / ピーク 22.9 → 20.5°C`）・`VIRTUAL-BATTERY`（`18.5 → 19.5 → 20.5 → 20.2°C`）・CPU/GPU 温度追従、`cmd thermalservice headroom 10` 推移（`0.0 → 0.020 → 0.0767 → 0.0`）、および `pixel-thermal` からの `sysfs_thermal` 非干渉（`trip_point_*` / `mode` / `policy` 書込ゼロ）を確認済み。
    - `0d56eadd` / `9b7ace77`: `getprop -Z vendor.thermal.camera.kill` の `vendor_thermal_camera_prop` ラベル切替、および起動直後・カメラ起動後の `dmesg` 関連 `avc: denied` 0 件を確認済み。
  - 制約・未確認:
    - `"CoolingDevices": []` 構成のため、`dumpsys thermalservice` 実行時に `ThermalManagerService$ThermalHalWrapper: Couldn't getCurrentCoolingDevices due to invalid status`（`EX_ILLEGAL_STATE`）が 1 件出力されるが、温度報告・`headroom` 取得・HAL 安定性については確認した範囲では支障なし。
    - `VIRTUAL-SKIN >= 43.0°C`（`LIGHT` しきい値以上）での通知コールバック発火・長期安定性、および `thermal-engine` の 70°C 到達時 `s_cam_kill`（`vendor.thermal.camera.kill=1` 書込・カメラ強制終了）実発火は未確認（また `0cc2a130` はビルド組み込み済みだが、`lilac` は `TARGET_USE_CUSTOM_POWERHINT := true` のため `yoshino-common` 側 `powerhint.json` は未使用）。
- **`lib/lz4` 近代化（Linux 5.4 LTS 基準 / `SO-02K` 実機検証済み）**:
  - `kernel/sony/msm8998`（`1d41fbbfadeb`: `lib/lz4: update LZ4 implementation to Linux 5.4 LTS`）:
    - 2011–2012 年世代（r95 相当）の旧 `lib/lz4` を Linux 5.4 LTS（`linux-5.4.y`、LZ4 1.8.3 系）基準へ更新（計 9 ファイル: `include/linux/lz4.h`, `lib/lz4/{lz4defs.h,lz4_compress.c,lz4_decompress.c,lz4hc_compress.c}`, `crypto/{lz4.c,lz4hc.c}`, `fs/squashfs/lz4_wrapper.c`, `lib/decompress_unlz4.c`）。互換ラッパは置かず呼び出し元 4 ファイルを上流新 API へ直接移行（`defconfig`・`drivers/block/zram/`・`init.yoshino.rc` は無変更）。
    - Linux 4.4.302 向け最小互換調整として、`lz4defs.h` へ `<linux/bitops.h>` / `<linux/bug.h>` を追加し、`lz4_decompress.c` の `<linux/init.h>` / `<linux/module.h>` を `#ifndef STATIC` でガード。
    - 旧実装の既知課題（`lz4_compress.c` の出力長上限無視・失敗見逃し、`lz4hc_compress.c` の 64-bit マッチ長破損、`lz4defs.h` の非 `__packed` 非整列キャスト等）を解消。
  - 実機検証済み（`SO-02K`、カーネル `#37`）:
    - `zram0`（`[lz4]` / 3 GiB）で `pswpin=2,766`・`pswpout=28,761`、`failed_reads=0`・`failed_writes=0`、圧縮率 `4.16x`（実効 `3.78x`、`mem_used_total / compr_data_size = 1.10x`）、Read 平均 約 `10.8 µs/req`・Write 平均 約 `22.4 µs/req` を確認済み。
    - `dmesg` / `logcat` で圧縮・展開エラー、クラッシュ、ANR、`lmkd` 異常 0 件を確認済み。
  - 留意点・見送り事項:
    - 導入した `linux-5.4.y` 展開器には `LZ4_FAST_DEC_LOOP` および後続 stable の負サイズチェック（CVE-2021-3520 対策）は未含。
    - `zstd` 比較はワークスペース増および前提修正コストのため現段階では見送り。
- **FUSE Passthrough 刷新（Android GKI V2 API / `SO-02K` 実機検証済み）**:
  - `kernel/sony/msm8998`（`ae756d29930f`: `fuse: replace CAF passthrough with Android GKI V2 API`）:
    - 旧 CAF 実装（上流 `FUSE_PARALLEL_DIROPS` と衝突する `1 << 18` および `fuse_open_out.passthrough_fd` での生 fd 受け渡し）を全面撤去し、Android 17 `MediaProvider` / `libfuse` が期待する Android GKI V2 API（`FUSE_PASSTHROUGH = (1U << 31)`、`fuse_open_out.passthrough_fh`、`FUSE_DEV_IOC_PASSTHROUGH_OPEN = _IOW(229, 126, uint32_t)`）へ刷新（`fs/fuse/fuse_passthrough.h` 削除を含む計 8 ファイル、`fs/fuse/dev.c` の MGLRU 整合 `fuse_check_page()` (`edeeba82e136`) は無変更、`CONFIG_FUSE_FS` 組み込みで `defconfig` 変更なし）。
    - `fuse_conn` 単位の IDR（ID `>= 1`、`passthrough_req_lock` 保護）で passthrough エントリを管理し、`fuse_dev_ioctl()` に CUSE `compat_ioctl` ガードを配置。`fget()` による `O_PATH` 拒否・通常ファイル / 再帰 FUSE 防止・`s_stack_depth + 1 > FILESYSTEM_MAX_STACK_DEPTH` 検証（`sdcardfs` on `ext4` の深度 2 を許容）、および `fuse_abort_conn()` / `fuse_conn_put()` でのロック外解放を実装。
    - Linux 4.4.302 互換対策として、`write_iter`（`writeback_cache` 分岐より前で判定）で MediaProvider が下位 fd から除去する `O_APPEND`（`IOCB_APPEND` / `IOCB_NOWAIT`）を同期 `lower_iocb` へ明示伝播、`mmap` で `sdcardfs_mmap()` による二段 `vma->vm_file` 差し替えと参照カウント整合に対応、`splice_read` で下位 `.splice_read == NULL`（`sdcardfs`）時に `default_file_splice_read()` へフォールバック。
  - `device/sony/lilac`（`4677739`: `lilac_dcm: enable FUSE passthrough`）: `system_dcm.prop` に `persist.sys.fuse.passthrough.enable=true` を追加。
  - 実機検証済み（`SO-02K`、カーネル `#38`、SELinux `Enforcing`、`sdcardfs` on `ext4` 構成）:
    - フェーズ①（prop 未設定）で通常 FUSE 退行なしを確認後、フェーズ②（`persist.sys.fuse.passthrough.enable=true`）で `dmesg`（`FUSE: Pass through is enabled`）および `content call ... uses_fuse_passthrough`（`uses_fuse_passthrough_result=true`）を確認。
    - `O_APPEND` 追記（先頭上書きなし・FUSE/下位サイズ一致）、`lseek` / `fstat`、64 MiB ランダム書き出し・読み戻し 3 者 SHA-256 一致、`sqlite3`（WAL + `PRAGMA mmap_size`）の `MAP_SHARED` `mmap` 読み書き整合、およびカメラ・動画・ブラウザ実運用で関連 `avc: denied` / `fuse: trying to steal weird page` / `FuseDaemon` エラー 0 件・MediaProvider fd リークなしを確認済み。
  - 注記（未実施項目）: 実 `sendfile()` / `splice()` システムコール発行による `fuse_passthrough_splice_read()` の直接通過確認（`toybox cp`/`cat` は `read`/`write` 経路であり、`iperf3 -Z` は `unlinkat` 後 `ftruncate` の MediaProvider 既存仕様により `EIO` となるため未到達）、および非特権アプリからのファイルバック VMA に対する `MAP_PRIVATE` / `mprotect()`（`selinux_file_mprotect()` 経路）の単体検証は未実施。
- **省電力・I/O チューニングおよびライセンスヘッダ整備（`SO-02K` 放置検証済み）**:
  - `kernel/sony/msm8998`（`fd77ebc25b72`）: `lilac_dcm_defconfig` で `CONFIG_SUSPEND_SKIP_SYNC=y` を有効化（サスペンド前の `sys_sync()` を省略）。`SO-02K` での約 15.8 時間放置検証（MGLRU anon/swap refault `00b199c08da5` と併行実施）にて、`Syncing filesystems` 0 件・Deep Sleep 91.9%（約 14h 26m / 15h 43m）・消費約 1.29%/h（`502 mAh`）・クラッシュ / ANR / tombstone / OOM 0 件を確認済み（なおリングバッファ内で `jbd2/sda66-8` の 20 秒凍結タイムアウトが 1 回発生し自動回復、以降約 11 時間は再発なし・要経過観察）。
  - `device/sony/yoshino-common`（`176130cd`, `8a039523`）: `on property:sys.boot_completed=1` にて `config/init/init.yoshino.pwr.rc` で UFS `clkgate_delay_ms=10`（`176130cd`）・`spm_lvl=5`（`POWERDOWN/OFF`、`8a039523`）を設定し、`config/init/init.yoshino.rc` で `sda` CFQ `group_idle=0`（`176130cd`）を設定。`SO-02K` での約 12 時間放置検証にて、全設定値の維持（`clkgate_delay_ms=10`・`spm_lvl=5`・`rpm_lvl=3`・`sda group_idle=0`）、サスペンド／レジューム 6,327 回完走（`failed_resume* = 0`）、UFS エラー・クラッシュ・ANR・tombstone 各 0 件、消費約 0.65%/h（`220 mAh`）を確認済み（Deep Sleep 63.8% は UFS 起因ではなく FeliCa/NFC `7-0029`・`NETLINK` ウェイク由来）。
  - `kernel/sony/msm8998`（`bdbf0f9a9665`）・`device/sony/lilac`（`3486c49`）: バックポート済みカーネル 5 ファイル（`net/ipv4/tcp_rate.c`, `net/ipv4/tcp_bbr.c`, `include/linux/minmax.h`, `lib/minmax.c`, `kernel/bpf/ringbuf.c`）の SPDX / 上流 Copyright / `MODULE_AUTHOR` 表記を補完し、`AndroidProducts.mk` の Apache-2.0 ヘッダを復元。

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
- **動作確認済み（基本動作）**: 起動（SELinux `Enforcing`）、テレフォニー、Wi-Fi（`43eccced` の `gEnablePowerSaveOffload=1` / `gEnableBmps=1` 維持にて `SO-02K` の画面オフ `4h 17m 29s`・Deep Doze `98.6%` で `reason=7` 切断 `0` 回・待機消費は変更前と同等水準であることを確認済み）、Bluetooth、カメラ、オーディオ（スピーカー/BT）、センサー（`ro.vendor.sensors.smd=true` 認識確認済み、移動時発火は未確認）、GPS（許容範囲）、USB（ADB/MTP）、Wi-Fi テザリング / SoftAP（`wlan2`・BPF オフロード・`rmnet_data0` 上流で実通信確認済み、WPA2 / WPA3 / WPA2+WPA3 移行モードの SoftAP 動作を `SO-02K` 実機で確認済み）、USB テザリング（`rndis0`・`rmnet_data0` 上流で実通信確認済み）、バッテリーセーバー（`LOW_POWER` ヒントによる CPU/GPU クランプ確認済み）、MGLRU（`enabled=0x0003`・`min_ttl_ms=1000` 起動稼働確認済み）、uclamp / PowerHAL ADPF（`sched_setattr` 周波数・BIG 移行、`dumpsys performance_hint`、Enforcing 無エラー確認済み）、報告専用 AIDL Thermal HAL（`thermal-engine` 共存、軽負荷時の `VIRTUAL-SKIN`/`VIRTUAL-BATTERY`・CPU/GPU 温度追従・`headroom 10` 推移、`sysfs_thermal` 非干渉、Enforcing 無エラー確認済み）、`process_mrelease` (448)（arm64 / 32-bit compat 単体動作および `lmkd_reaper` 認識確認済み）、PSI `MEMSTALL_RUNNING`/swapin/refault（軽負荷スモーク・`POLLPRI` 発火・Enforcing 無エラー確認済み）、`watermark_scale_factor` および Phase 1 チューニング（設定反映・`memlat-cpu0`/`cpu4` 遷移・Enforcing 無エラー確認済み）、充電・ディープスリープ（Deep Doze は `SO-02K` で `4h 13m 49s` / 98.6% を確認済み、移動時解除・SIM 有効時の長期消費電力は未確認）、`debug.hwui.wait_for_gpu_completion=false`（`0fbeb54`）・デッド／重複プロパティ削除（`56e8555` / `2c41f462`）（コールドブート・プロパティ反映・ブラウザ回転/スクロール・タスクキル再起動・カメラ切替、および `dmesg`/`logcat`/`SurfaceFlinger` のエラー・`unfired fences` 0 件を確認済み）、TCP Internal Pacing（`5e4dccdee1cf` / `38041dc83283`、`wlan0` `fq` 非発火・`rmnet_data0` `htb` 発火・`lo` IPv4/IPv6 `SO_MAX_PACING_RATE` 10 Mbps・短命 100 接続リーク/異常 0 件を確認済み）、追加設定整理・Binder/compat 補完（`91ba907` / `5b84cf3` / `34beb917` / `356e1cf6` / `de385bfd` / `b792796e15e7` / `3652f83db0e5` / `32c3fcb69111` / `7c2611ad5539`、スモーク確認済み）、`lib/lz4` 近代化（`1d41fbbfadeb` / カーネル `#37`、`SO-02K` の `zram0` `[lz4]` 3 GiB で `pswpin=2,766`・`pswpout=28,761`・圧縮率 `4.16x`・エラー/クラッシュ/ANR/`lmkd` 異常 0 件を確認済み）、FUSE Passthrough（`ae756d29930f` / `4677739` / カーネル `#38`、Android GKI V2 API・`SO-02K` の `sdcardfs` on `ext4` 上でフェーズ①退行なし・フェーズ②有効化、`O_APPEND`・64 MiB SHA-256・`MAP_SHARED` `mmap`・カメラ/動画/ブラウザ実運用で関連 `avc: denied` / `weird page` 0 件を確認済み）、cgroup uclamp / `/dev/cpuctl` 移行および `SCHED_TUNE` 無効化（`d91cf8007396` / `d68333d394b1` / `0ab00025` / カーネル `#39`・`#40`、`SO-02K` で `/dev/cpuctl` のみマウント・`/proc/cgroups` の `schedtune` 不在・全 10 グループ権限／反映値・`SCHED_FIFO` 移動・親子階層伝播・`cpu7` hotplug 整合・`cpu.shares` 実負荷競合（`top-app:dex2oat` 39.80:1 / `top-app:background` 20.47:1）・Settings 遷移・カメラ起動・PowerHAL/ADPF 稼働・主要サービス PID 不変・関連 `avc: denied` 0 件を確認済み）、MGLRU anon/swap refault・`CONFIG_SUSPEND_SKIP_SYNC`（`00b199c08da5` / `fd77ebc25b72`、`SO-02K` 約 15.8 時間放置検証で MGLRU anon/swap refault 稼働・`Syncing filesystems` 0 件・Deep Sleep 91.9%・消費約 1.29%/h・クラッシュ / ANR / OOM 0 件を確認済み、ただし `jbd2/sda66-8` 凍結タイムアウト 1 回のみ発生・以降約 11 時間再発なし）、UFS / CFQ 省電力設定（`176130cd` / `8a039523`、`SO-02K` 約 12 時間放置検証で設定維持・サスペンド／レジューム 6,327 回完走・`failed_resume* = 0`・UFS エラー / クラッシュ / ANR 0 件・消費約 0.65%/h を確認済み、Deep Sleep 63.8% は FeliCa/NFC `7-0029`・`NETLINK` ウェイク由来）、Thermal / カメラ sepolicy 整理（`0d56eadd` / `9b7ace77`、`SO-02K` で `vendor.thermal.camera.kill` の `vendor_thermal_camera_prop` ラベル切替および起動時・カメラ起動後の関連 `avc: denied` 0 件を確認済み）、Pixel PowerHAL AIDL V7 / `pixel-libperfmgr` 移行（`78bd8434` / `4278448`、`hardware/google/pixel/power-libperfmgr` 無改変、`SO-02K` で `android.hardware.power-service.pixel-libperfmgr` 稼働・SELinux `Enforcing` `u:r:hal_power_default:s0`・全 15 ノード／`AdpfConfig`（`ADPF_DEFAULT`）読込・`Hint Session Support: true`／`HintSessionPreferredRate: 16666666`・`IThermal` 相互接続（`getCallbacks: Total: 2`）・`LOW_POWER` 往復での CPU/GPU 周波数クランプ（Little `1478400` / Big `1574400` / GPU `414000000`）と原状復帰・HAL 起因のクラッシュ／関連 `avc: denied` 0 件を確認済み）、HWUI / SurfaceFlinger ADPF 有効化（`7d68ad4`、`system_dcm.prop` で `debug.hwui.use_hint_manager=true` / `debug.sf.enable_adpf_cpu_hint=true`、`SO-02K` で `HWUI` / `SURFACEFLINGER` セッション生成・高負荷時の `uclamp_min` 昇圧（HWUI: `45` / `475` / `512`、SF: UI 遷移時 `512`）・`/proc/sched_debug` 上の `.uclamp_min : 512` 実反映・待機時の `0`（stale）復帰・Settings 10 スワイプ `Janky 0 (0.00%)`・上流 `PowerSessionManager.cpp` の `sched_setattr` 構造体値渡しは arm64 AAPCS64 で実機バイナリ上ポインタ渡し（`x2`）となり無害であることを確認・クラッシュ／エラー／関連 `avc: denied` 0 件を確認済み）、`SettingsProvider` アニメーション倍率 0% overlay 集約・`SETTINGS_VERSION` 237→236 無破壊正規化（`faa5ec7ad91c` / `da69985`、`SO-02K` `SO-02K` で dirty flash 時の `GLOBAL`/`SECURE`/`SYSTEM`（user 0）`237→236` 正規化と `_id:207` 維持、vendor/product RRO 有効化および 3 リソース `0.0%` 解決、再起動後継続、手動変更 `1.0`→`0.0` 復帰、クリーンフラッシュ時の初回 `version: 236`・倍率 `0.0`、`SettingsProvider`/クラッシュ/関連 `avc: denied` 0 件を確認済み）
- **未確認**: NFC / FeliCa、SMD 移動検知による Deep Doze 解除、有線イヤホン、microSD、通知 LED 点滅、Binder `freeze_notification` の実機発火、`debug.hwui.wait_for_gpu_completion=false`（`0fbeb54`）・デッド／重複プロパティ削除（`56e8555` / `2c41f462`）の長期描画安定性・Client 合成高負荷確認、`overlay` 整理（`3c21e28`）適用後のビルド・実機確認、報告専用 AIDL Thermal HAL の `LIGHT` しきい値（`43.0°C`）以上での通知コールバック発火・長期安定性および `thermal-engine` 70°C 到達時の `s_cam_kill`（`9b7ace77`）実発火、`process_mrelease` (448) の実メモリ逼迫時 `lmkd_reaper` 実行・`mmap_sem` 競合 / `MMF_UNSTABLE` `SIGBUS` / coredump 中経路、PSI `06581640b8f8` の `mm/filemap.c` 単独計測寄与・高負荷スラッシング時の `lmkd` キル判定精度・長期安定性、`watermark_scale_factor` 値変更時および Phase 1 チューニングの高負荷・連続アプリ切替・長期稼働時のメモリ回収挙動・体感・消費電力、MGLRU・uclamp / ADPF の長期安定性および待機・実使用消費電力（SystemUI 常駐セッションの待機時 stale 復帰を含む）、cgroup uclamp / `/dev/cpuctl` 移行および `SCHED_TUNE` 無効化（`d91cf8007396` / `d68333d394b1` / `0ab00025`）の `uid=1000` プロセスからの `cpu.uclamp.*` 直接書込（`su` 未搭載のため DAC `1000:1000 0664`・`root` 書込復元・`shell` 書込不可境界のみ確認済み）・`background/cpu.uclamp.max` 上限調整・長期安定性および消費電力、TCP Internal Pacing の `rmnet_data1` 外部 IPv6 接続および高速 LTE（数十 Mbps 以上）での実負荷時割込数、`CONFIG_SUSPEND_SKIP_SYNC`（`fd77ebc25b72`）の `jbd2/sda66-8` 凍結タイムアウト再発有無の長期経過観察（サスペンド時の `Syncing filesystems` 消失自体は確認済み）、MGLRU anon/swap refault（`00b199c08da5`）の高負荷実使用およびさらなる長期安定性（約 15.8 時間放置は確認済み）、`lib/lz4` 近代化（`1d41fbbfadeb`）の旧 4.4 LZ4 との同条件 A/B 比較および長期高負荷スワップ安定性、FUSE Passthrough（`ae756d29930f` / `4677739`）の実 `sendfile()`/`splice()` 発行による `.splice_read == NULL` フォールバック直接通過確認・非特権アプリでのファイルバック VMA `MAP_PRIVATE`/`mprotect()` 単体検証・長期安定性、Pixel PowerHAL AIDL V7（`78bd8434` / `4278448`）の ThermalHAL 再起動時の再登録挙動・長期安定性、HWUI / SurfaceFlinger ADPF（`7d68ad4`）の長時間放置・実使用（ブラウザ／動画／カメラ連続使用等）での消費電力・発熱・Deep Sleep 率（`UclampMin_LoadUp` / `UclampMin_LoadReset` 既定 `512` の影響含む）、`SettingsProvider` アニメーション倍率 0% overlay 集約・`SETTINGS_VERSION` 237→236 正規化（`faa5ec7ad91c` / `da69985`）のマルチユーザ / Work Profile 環境での動作（本機は `user 0` のみ構成）
- **対象外**: IPv6 テザリング
- **既知の制限（BPF/eBPF 監査結果・全項目現状維持）**: Linux 4.4 非対応・カーネル構成のため、`SO-02K` のコールドブート直後ログで、以下の BPF オブジェクトのロード失敗を確認しています（`NetBpfLoad` は `btf:0` で成功、`netd` cgroup 系 11 プログラムのアタッチ（うち LNP / Loopback データパスは `4.19`/`API(T)` のため未実行、`connect4/6`・`udp4/6_sendmsg`・`udp4/6_recvmsg` の 6 本は `BPF_ALLOW` スタブ）・`lmkd` の PSI 監視登録・`vmstats` フォールバックも確認済み）。いずれもクラッシュ・再起動ループ・高頻度ログスパムは確認されておらず、フォールバックや安全終了で収束しているため、緊急修正なし（現状維持）としています。
  - `BpfLoader-rs`（失敗 9 件 / `/system/etc/bpf` 配下全 11 件）: 以下の 9 件はいずれも `os error 22` / `3` / `2` でロード失敗（統計・計測系以外に FUSE-BPF やメモリイベント通知系を含む）。なお残り 2 件のうち `bpfRingbufProg.bpf` は `critical: true` としてロード成功、`lock_contention/bpfLockContention.bpf` は `KVER_6_1` / フラグ条件によりスキップ。
    - `kernelWakelockDuration.bpf`（`os error 22`）: 4.4 カーネルでは `BPF_RAW_TRACEPOINT_OPEN` / `BPF_PROG_TYPE_RAW_TRACEPOINT` が未実装。実機では `Atom 10253` の pull 実績は 0 回で、将来呼ばれた場合も `oneway` Binder 側で捕捉されるためクラッシュには至りにくい構成。
    - `dmabuf/dmabufIter.bpf`（`os error 3`）: sysfs フォールバック先の `/sys/kernel/dmabuf` も不在。各呼び出し元は `false` / `-1` / `nullptr` で安全復帰（安定版では `use_compaction=false` で圧縮経路も抑制）。
    - `gpuWork.bpf`（`os error 22`）: 初期化失敗時に警告 1 回で終了し、`gpuservice` は通常稼働。
    - `timeInState.bpf`（`os error 3`）: `raw_tp/sched_process_free` に必要な `raw_tracepoint` 基盤・`BPF_FUNC_probe_read_kernel`・`CONFIG_DEBUG_INFO_BTF` が 4.4.302 側で未対応/無効化中のためカーネル側対応は見送り。`frameworks/base`（`24d502720eee`）の `/proc/uid_time_in_state` フォールバックおよび `device/sony/lilac`（`f9f2cd7`）の `power_profile.xml` 更新によりフォールバック経路で CPU 電力帰属（`batterystats` 推定値）を復旧済み。
    - `memevents/bpfMemEvents.bpf`（`os error 22`）: `lmkd` は `vmstats`（`CONFIG_PSI=y` 有効化済み）経路へフォールバック、`OomConnection` は例外捕捉後にスレッド終了。
    - `fuseMedia.bpf`（`os error 2`、`/sys/fs/fuse/bpf_prog_type_fuse` 不在）: `vold`（`system/vold/Utils.cpp`）により `ro.fuse.bpf.is_running` へ `"false"` が設定され FUSE-BPF は無効（別途 Android GKI V2 FUSE Passthrough を有効化済み）。
    - `gpuMem.bpf`（`os error 22`）: `system_memory_libmeminfo` パッチで不在時ガードを適用済み。
    - テスト用 2 件（`memevents/bpfMemEventsTest.bpf`、`kernelWakelockDurationTest.bpf`）: テスト専用参照のみで実運用への影響なし。
  - Platform `BpfLoader`（1 件）: `/vendor/etc/bpf/filterPowerSupplyEvents.o`（`back-edge from insn 7 to 8`、`hardware_interfaces/0001` で `CRITICAL` 指定を除外済み）。`HealthLoop::AttachFilter()` 失敗時は警告 1 回のみで続行し、`RecvUevents()` のユーザー空間フィルタで継続。
  - `UprobeStatsBpfLoad`（7 件）: `/apex/com.android.uprobestats/etc/bpf/uprobestats/` 配下の全 7 件が `optional` として試行後に失敗。主因は `kern_version` 不一致と Linux 4.4 `arm64` における `ARCH_SUPPORTS_UPROBES` 不在。失敗時も起動処理へ継続し、サービス定義も `disabled` / `oneshot`（`critical` なし）であり、現時点の検証では通常動作への影響は確認されていません。
  - 注記: 実機確認時点の `init.svc.bpfloader` は `stopped`、`bpf.progs_loaded` は `1`（非 root `shell` では SELinux 拒否で空出力、`init` ログ上は `"1"`）、`unprivileged_bpf_disabled` は `0`（`NetBpfLoad` が起動後に変更）、`ro.fuse.bpf.is_running` は `"false"`（`vold` が設定）。今後の運用で `Atom 10253` のタイムアウトや `dmabuf` エラーの連発が確認された場合のみ個別対処を再検討します。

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
