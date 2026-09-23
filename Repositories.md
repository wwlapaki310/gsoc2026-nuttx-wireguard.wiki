# Repositories — 3 リポジトリの役割

WireGuard の upstream 投稿には **apache/nuttx(カーネル)** と
**apache/nuttx-apps(ユーザー空間コマンド)** の 2 つのリポジトリへの変更が要る。
そのため fork も 2 つに分かれ、さらに upstream には入らない作業(検証スクリプト・
設計文書・追跡・wiki・実機トラック)を置く**追跡リポジトリ**が 1 つある。合わせて 3 つ。

## 一覧

| リポジトリ | 役割 | upstream 投稿先 | ブランチ | 主な中身 |
|---|---|---|---|---|
| **gsoc2026-nuttx-wireguard** | 追跡・開発基盤・ドキュメント(この wiki の repo) | **なし**(投稿しない) | `main` | `docs/`、`scripts/kdev.sh`・`scripts/kernel/verify-*`、wiki、Issue、apps 版 v0.1.1(実機トラック) |
| **wwlapaki310/nuttx**(fork) | カーネルドライバ | **apache/nuttx** | `net-wireguard` | `drivers/net/wireguard/`、ioctl ABI(`include/nuttx/net/wireguard.h`)、`crypto/chachapoly` nonce 修正、`net/Kconfig`、sim:wireguard defconfig、Documentation |
| **wwlapaki310/nuttx-apps**(fork) | ユーザー空間コマンド | **apache/nuttx-apps** | `system-wg` | `apps/system/wg`(ioctl クライアント、vendored `wg_x25519.c`) |

> 追跡リポジトリの `main` は upstream ターゲットではない。upstream に出るのは
> 2 つの fork の内容だけ。

## 関係図

```mermaid
flowchart LR
  subgraph tracking["gsoc2026-nuttx-wireguard (追跡・投稿しない)"]
    docs["docs/ ・ wiki"]
    scripts["scripts/kdev.sh ・ verify-*"]
    appsv011["apps 版 v0.1.1 (実機トラック)"]
  end

  subgraph forks["fork (本人が push / PR)"]
    nx["wwlapaki310/nuttx<br/>net-wireguard"]
    na["wwlapaki310/nuttx-apps<br/>system-wg"]
  end

  scripts -->|"kdev.sh sync (committed diff)"| dev["wgdev コンテナ<br/>(sim ビルド・検証)"]
  nx --> dev
  na --> dev

  nx -->|"PR-K1"| up1["apache/nuttx"]
  na -->|"PR-A1"| up2["apache/nuttx-apps"]
```

## コミット分割の方針(fork 側)

- **nuttx**(`net-wireguard`)= 機能単位 2 コミット
  1. `213cd66095` `crypto/chachapoly`:u64 nonce をバイト 4..11 へ(**先に別 `crypto:` PR**)
  2. `66b7403c8a` `net/wireguard`:ABI + ドライバ + crypto shim + defconfig + Documentation
- **nuttx-apps**(`system-wg`)= 1 コミット(`24b3f311`)`apps/system/wg`

いずれも Signed-off-by(DCO)+ SPDX 済み。vendored `wg_x25519.c` は
第三者 MIT のため upstream の書式に整形しない。

## 開発ループ

sim ビルド・検証は `wgdev` コンテナ(`nuttx-wireguard:sim-master`)で回す:

```bash
docker start wgdev
bash scripts/kdev.sh sync         # 両 fork の committed diff をコンテナへ
bash scripts/kdev.sh configure    # sim:nsh + NET_WIREGUARD + SYSTEM_WG
bash scripts/kdev.sh build
bash scripts/kdev.sh test kernel/verify-sim-wg-runtime.sh
```

> `kdev.sh sync` は各 fork の `git diff merge-base(HEAD, upstream/master)` を当てるため、
> **fork でコミット済み**の変更だけが反映される(未コミットの新規ファイルは入らない)。

BUILD_KERNEL ランタイムはコンテナ内の RISC-V toolchain + `qemu-system-riscv64` で
`rv-virt:knetnsh64` を起動して検証する([[Verification]] の T6)。

## 現在の状態

- 両 fork は **upstream 未 push**。base は upstream/master `c95c546c`。
  push / rebase / PR / dev@ 投稿は本人が実施する。
- 投稿順:#9(RTC_HIRES)→ `crypto:`(chachapoly)→ dev@ 合意(#3)→
  PR-K1(driver)→ PR-A1(apps)。

最終更新: 2026-09-23
