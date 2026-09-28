# WireGuard for Apache NuttX

Apache NuttX に WireGuard を **`wg0` ネットワークデバイス**として実装するプロジェクトの
作業 wiki。NuttX は独自の TCP/IP スタックを持つため、`wg0` は UDP ソケットを裏に持つ
`NET_LL_TUN` netdev として `netdev_register()` で登録される(lwIP netif ではない)。

実装は **2 系統**:

| 系統 | 位置づけ | 状態 |
|---|---|---|
| **apps 版 v0.1.1**(FLAT、tag 済み) | 実機動作トラック(ESP32-S3 / Spresense) | 実機で動作実績あり |
| **in-kernel 版** | **upstream 投稿ターゲット** | sim / BUILD_KERNEL / **BUILD_PROTECTED** / **SMP 4 CPU** / **実機 2 台**で検証済み。残るマージ前課題は #14(判断として OPEN) |

in-kernel 版の構成:
- `drivers/net/wireguard/` — netdev_lowerhalf + UDP ソケット + RX カーネルスレッド、Noise_IKpsk2、replay 窓、cookie、ioctl ABI
- `apps/system/wg` — ioctl クライアント(`up`/`down`/`show`/`setconf`/`saveconf`/`genkey`/`pubkey`)

## ナビゲーション

- **[[Status]]** — 完了したもの / 残っているもの
- **[[Verification]]** — テスト検証マトリクス(スナップショット)
- **[[Repositories]]** — 3 リポジトリの役割と開発ループ

## リポジトリ

- 追跡・スクリプト・ドキュメント: [gsoc2026-nuttx-wireguard](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard)
  - 設計・検証ドキュメント一式: [`docs/upstream/`](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/tree/main/docs/upstream)
- ドライバ fork: `wwlapaki310/nuttx` ブランチ `net-wireguard`(→ apache/nuttx)
- コマンド fork: `wwlapaki310/nuttx-apps` ブランチ `system-wg`(→ apache/nuttx-apps)

> **注意:** 両 fork は upstream に未 push。apache/nuttx・apache/nuttx-apps への
> Issue / PR / dev@ 投稿は本人が実施する。

## 検証のいま (2026-09-28)

7 つの環境で動作を確認している:sim、BUILD_KERNEL(syscall 境界)、**BUILD_PROTECTED(MPU 分割)**、
**SMP 4 CPU**、ESP32-S3、Spresense(GS2200M = usrsock)、そして apps 版の実績。
加えて「動くトンネルでは検出できない」種類の故障も潰した — 定数シードで**毎回同じ鍵**になる罠、
down 後に**セッション鍵が残る**こと、**時間が経ってから出る漏れ**。
実機では `wg_rx` スレッドのスタック実測が **1472 B / 6096 B** で、既定値が推測ではなく測定になった。
詳細は [[Verification]]。

最終更新: 2026-09-28
