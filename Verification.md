# Verification — 検証マトリクス(スナップショット)

2026-09-28 時点。正本は
[verification-matrix.md](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/blob/main/docs/upstream/verification-matrix.md)。
凡例:**PASS** = 実行して合格 / **部分** = 一部ケースのみ / **未実装** = テスト未作成 /
**未実施** = kernel 版に対して未実行。

対象:fork `net-wireguard` `b230ee4876` + `system-wg` `691311a4`
(base upstream/master `c95c546c`)。実行環境:`wgdev` コンテナ(sim)+
ローカル RISC-V + `qemu-system-riscv64`(BUILD_KERNEL / BUILD_PROTECTED ランタイム)+
実機 Spresense・ESP32-S3。

## サマリ

| 状態 | テスト |
|---|---|
| PASS(実行) | **T0**、T1、**TF**、**TV**(ChaCha/XChaCha/X25519/BLAKE2s + ドライバ自身の HKDF)、**TR (a–d)**、**TN**、**T3**、**T6**(BUILD_KERNEL 実行)、**T5**(実機2台)、**TP**(BUILD_PROTECTED **実行**)、**TS**(SMP 4 CPU)、**TH**(実機の資源測定 + ライフサイクル)、**TZ**(ゼロ化)、**TE**(乱数)、**T7**(soak, sim)、**T8**(Make + CMake) |
| 部分 | **TT**(実機で**測定完了**。#14 は判断として OPEN) |
| 未実装 | — (full-handshake KAT は意図的に不実施) |

protocol/crypto の正しさは T1 + TR(実 Linux カーネル WireGuard 相手)で、
kernel/user 分離は T6(syscall 境界)と **TP(MPU 分割)**の両方でカバー。

## 主なテスト

| ID | 内容 | 環境 | 状態 |
|---|---|---|---|
| **T0** | 全ソースの checkpatch + `.config` に鍵が混入しないことの検査 | checkpatch/nxstyle | **PASS** |
| **T1** | ランタイム設定で Linux カーネル WG とトンネル、ハンドシェイク/ping、down/up、setconf/saveconf 往復、on-device genkey、`pubkey` == `wg(8)` | sim, tap | **PASS** |
| **TF** | ioctl 否定系(全 0 鍵、self-pubkey、不正 endpoint、AIPs 重複、ピア上限+1、cidr>32、鍵なし up、不正 base64) | sim | **PASS** |
| **TV** | KAT: ChaCha20-Poly1305(u64 counter)、XChaCha20-Poly1305、X25519(RFC 7748)、BLAKE2s-256、**ドライバ自身の HMAC-BLAKE2s と HKDF チェーン**(11/11、参照値は Python で独立算出) | C vs 実ソース | **PASS** |
| **TR** | (a) リプレイで endpoint が動かない (b) initiation flood → cookie 応答 (c) **窓外カウンタ**(12→2661、窓2048、receiver index 不変を判定に入れ `rx_bytes` 厳密不変) (d) **型・長さファジング 3099 件** | sim, tap | **PASS (a–d)** |
| **TN** | 否定系相互接続(鍵違い / PSK 不一致は繋がらない、正鍵の対照つき) | sim, tap | **PASS** |
| **T3** | 2 ピア同時セッション | sim, tap | **PASS** |
| **T6** | BUILD_KERNEL 実行(`wg` は別 ELF、syscall 境界越え)+ flood と再設定の並行 | rv-virt:knetnsh64 | **PASS** |
| **TP** | **BUILD_PROTECTED 実行** — MPU 分割で起動、`wg` は `nuttx_user` 側、設定 ioctl が境界越えで**例外・アサート・panic なし**、実トンネル、`wg show` の読み方向、down/up。**既定メモリ分割のまま**(kernel .text 209,832 B / user 21,576 B、各 256 KB 枠) | rv-virt:pnsh64 | **PASS** |
| **TS** | **SMP 4 CPU** — 2000 パケット flood と `wg show`×5・peer 更新×5・down/up を並行。無故障・復帰。1 CPU でも回帰 PASS | rv-virt:knetnsh64_smp | **PASS** |
| **T5** | 実機 2 台で実 Wi-Fi 越しのトンネル(ESP32-S3 ネイティブ / Spresense は GS2200M=usrsock)。**usrsock の故障経路も実機で強制**(送信保持中に参照・制御更新が通り、`wg down` は ETIMEDOUT、ciphertext 不変、反復 down で回収・復旧) | HIL | **PASS** |
| **TH** | **実機の資源測定** — 120 秒負荷(375/375 応答、各方向 296 KB)で heap 43760・アロケーション 112・IOB 8/8 が idle/負荷/停止後で完全一致、**`wg_rx` スタック高水位 1472 B / 6096 B (24.1%)** 不変。**+ down/up 40 回**(毎回 usrsock でソケット再作成し実 Wi-Fi で再ハンドシェイク)でも全数値一致 | HIL (Cortex-M4F) | **PASS** |
| **TZ** | ゼロ化 — 動作中プロセスのメモリを読み、ヘッダから実行時算出したオフセットで秘密フィールドを名前ごとに確認。rekey 強制後、curr/prev の送受信鍵が up 中 32/32 → down 後**全ゼロ**。静的鍵は設計どおり保持、コピーは全書込可能領域で**ちょうど1個**(前後不変) | sim | **PASS** |
| **TE** | 乱数 — 実機 3 回再起動で `wg genkey` 3 件すべて相違(鍵は出力せず SHA-256 前置のみ) | HIL + 静的 | **PASS** |
| **T7** | soak(sim)— 620 秒で rekey 151 回・失敗 0、endpoint 移動 10 回、down/up 100 回。heap・アロケーション数が**ブート値に完全復帰**、IOB 全サンプル 24/24 | sim | **PASS** |
| **T8** | ビルド行列 — sim / BUILD_KERNEL / BUILD_PROTECTED / esp32s3 / spresense / mr-canhubk3、**および CMake 経路**(ドライバとコマンドのオブジェクト存在まで検査) | build | **PASS(部分)** |
| **TT** | TAI64N 再起動 — **実機で対照実験として測定**。ボードに何も送らない条件で、時計未設定なら **75 秒経っても成立せず**、時計を設定すると **4.1 秒で成立** | sim + host C + HIL | **部分(測定完了・#14 は判断として OPEN)** |

## 移植中に見つけたバグ

| 箇所 | 内容 |
|---|---|
| **NuttX 本体** `crypto/chachapoly.c` | u64 nonce をバイト 0..7 に配置(正しくは 4..11)。counter 0 は一致するのでハンドシェイクは通り、データ 2 パケット目以降が全滅。別 `crypto:` PR |
| 新ドライバ `wg_set_if()` | 6 KB のスタック配列が BUILD_KERNEL の 3 KB スタックを溢れる → heap へ |
| 新ドライバ(設定) | `IOB_NCHAINS=0` で不完全型エラー → 既定値を与え、明示的な 0 は `#error` で名指し拒否 |
| 新アプリ `apps/system/wg` | 設定保存の失敗を成功扱い + 置換前 `unlink` |
| 新アプリ(2 件目) | 両置換経路が固定名 `.tmp` を共有 → 片方が rename 済みだと他方は `ENOENT` で**正しい設定を消してから**やり直す。pid 付き一時名とフォールバック抑止で修正 |
| 新ドライバ 送信路 | ブロッキング送信がロックを手放し共有 `cryptbuf` / 生鍵を壊しうる → queued output 設計へ |
| 新ドライバ `wg_ifdown` | 実行中の RX スレッドの下でソケットを閉じうる / stop timeout の回復手段なし |

## 意図的に実施しないもの

- **full-handshake KAT** — その参照実装は Linux カーネル WireGuard そのもので、
  T1 / T6 / TP が 3 構成で実ハンドシェイクを通している方が強い。transcript が足すのは
  故障箇所の局所化だけで、それはプリミティブ別・導出別の KAT が担うようになった。
- **耐久性のある範囲予約(#14)** — 設計済み・未実装。NuttX に保存の耐久性契約が無いため
  (`hostfs_sync()` は void の `host_sync()` を呼んで OK を返すので、sim の書き込み成功は
  電源断について何も言わない)。「解決したように見えて解決していない」ものは出さない。
