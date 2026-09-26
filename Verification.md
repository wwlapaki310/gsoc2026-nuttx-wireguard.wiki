# Verification — 検証マトリクス(スナップショット)

2026-09-23 時点。正本は
[verification-matrix.md](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/blob/main/docs/upstream/verification-matrix.md)。
凡例:**PASS** = 実行して合格 / **部分** = 一部ケースのみ / **未実装** = テスト未作成 /
**未実施** = kernel 版に対して未実行。

対象:fork `net-wireguard` `66b7403c8a` + `system-wg` `24b3f311`
(base upstream/master `c95c546c`)。実行環境:`wgdev` コンテナ(sim)+
ローカル RISC-V + `qemu-system-riscv64`(BUILD_KERNEL ランタイム)。

## サマリ

| 状態 | テスト |
|---|---|
| PASS(実行) | T0(部分)、T1、TF、**TV**(chachapoly + xchacha + X25519 + BLAKE2s KAT)、TR(部分)、TN、T3、T6(rv-virt 経由)、**T5(ESP32-S3 + Spresense/usrsock 実機)**、T8(部分) |
| BUILD のみ | qemu-armv7a:knsh(BUILD_KERNEL ビルド) |
| kernel 版に未実施 | T4 ランタイム(T5 実機は両ボード PASS) |
| 未実装 | TV extras(HKDF / handshake KAT)、TZ、TE、T7 |
| **FAIL(既知ブロッカー)** | **TT**(TAI64N 再起動、#14) |

protocol/crypto の正しさは T1 + TR(実 Linux カーネル WireGuard 相手)で、
kernel/user 分離のランタイムは T6(実カーネルビルドの完全トンネル)でカバー。

## 主なテスト

| ID | 内容 | 環境 | 状態 |
|---|---|---|---|
| **T1** | ランタイム設定で Linux カーネル WG とトンネル、ハンドシェイク/ping、down/up、setconf/saveconf 往復、on-device genkey | sim, tap | **PASS** |
| **TF** | ioctl 否定系(全 0 鍵、self-pubkey、不正 endpoint、AIPs 重複、ピア上限+1、cidr>32、鍵なし up、不正 base64) | sim | **PASS** |
| **TV** | ChaCha20-Poly1305 + **XChaCha20-Poly1305(cookie 経路、HChaCha20 込み)** + **X25519(RFC 7748)+ BLAKE2s-256** の KAT。HKDF/handshake KAT は未実装 | C test vs `crypto/` | **PASS** — chachapoly は pyca、xchacha は libsodium、X25519 は RFC 7748、BLAKE2s は参照値と一致。chachapoly+xchacha は crypto/testmngr.c に統合し boot で `crypto test OK` を実測 |
| **TR** | replay/spoof:再送で endpoint が動かない / 洪水に cookie reply | sim, tap | **PASS(部分 a,b)** |
| **TN** | 否定 interop:誤 pubkey・PSK mismatch で接続しない(正常系対照つき) | sim, tap | **PASS** |
| **T3** | 2 ピア同時セッション保持 | sim, tap | **PASS** |
| **T6** | BUILD_KERNEL:`rv-virt:knetnsh64`(virtio-net)で実 Linux カーネル WG と双方向トンネル + ping、`wg` は別 ELF | kernel build | **PASS** |
| **TT** | TAI64N:再起動後 30 秒以内の再ハンドシェイク | sim + 実機 | **FAIL(#14)** — monotonic 時刻が再起動でリセット。マージ前ブロッカー |
| **T5** | 実機(ESP32-S3 / Spresense)実 Wi-Fi | HIL | **PASS(両ボード、in-kernel 版)** — 2026-09-26。**ESP32-S3**(ネイティブ Wi-Fi netdev):Windows 公式クライアントと双方向トンネル、ping 10.10.0.2 4/4。**Spresense**(GS2200M / **usrsock**):`wg show` handshake + 転送 496B/496B、ping 10.11.0.2 6/6(RTT ~5-8ms)。**usrsock 経路の実機実証**(queued-output 設計の要)。ドライバは nuttx-13.0.1 にクリーン適用。備考:新規 13.0.1 clone は cxd56 early-boot でハングするが、Docker キャッシュの起動する spresense:wifi ツリー上でビルドすれば起動(cxd56 ビルド環境の癖、WireGuard 無関係) |

## 移植中に見つけ、修正したバグ

| バグ | 場所 | 発見 | 修正 |
|---|---|---|---|
| ChaCha20-Poly1305 の u64 nonce が誤バイト(データ 2 個目以降が復号失敗) | **既存 NuttX** `crypto/chachapoly.c` | T1 | counter を bytes 4..11 へ。別 `crypto:` PR |
| 6 KB スナップショットを 3 KB カーネルスタックに確保 → ヒープ破壊 | **新規ドライバ** `wg_set_if()` | T6(BUILD_KERNEL のみ) | `kmm_malloc`/`kmm_free` へ移動 |
| `CONFIG_IOB_NCHAINS=0` のボードでビルド失敗(`rxqueue` が不完全型 `struct iob_queue_s`) | **新規ドライバ**(設定) | T5(Spresense。esp32s3 は >0 で露見せず) | `mm/iob/Kconfig` に `default IOB_NBUFFERS if NET_WIREGUARD` |
| ブロッキング送信がロックを手放し共有 cryptbuf を破壊し得る | **新規ドライバ** 送信経路 | 設計レビュー | queued output 設計([[Status]] 参照) |
