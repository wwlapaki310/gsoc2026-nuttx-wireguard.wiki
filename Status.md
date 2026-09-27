# Status — 完了 / 残り

最終更新: 2026-09-23。詳細は repo の
[`docs/upstream/`](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/tree/main/docs/upstream)
を正本とする。

## 完了したもの

### 実装(in-kernel)
- **ドライバ本体** — netdev_lowerhalf、Noise_IKpsk2、anti-replay 窓、cookie、
  ioctl ABI(`SIOCS/GWGIF`、`SIOCS/D/GWGPEER`)、`wireguard_initialize()`
- **並行性の最終設計 = queued output**(fork `66b7403c8a`) —
  protocol state を device `d_lock` 下に置き、暗号化済み datagram を有界キューへ、
  送信は RX スレッドのみが `d_lock` 外・live state 参照なしで実行 →
  バックエンド非依存(usrsock でも安全)。
  [locking-followup.md](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/blob/main/docs/upstream/locking-followup.md)
- **ライフサイクル** — timed-out ifdown の回復(repeated-down で停止中スレッドを reap)
- **`apps/system/wg`** — 秘密鍵は write-only、設定ファイルを正本にする方式。
  X25519 は MIT を vendored(`wg_x25519.c`)

### 移植中に見つけた NuttX 本体バグ(2 件、fork で修正済み)
- `crypto/chachapoly.c` の u64 nonce をバイト 0..7 に配置(正しくは 4..11)→
  ハンドシェイクは通るがデータ 2 パケット目以降が全滅。**別 `crypto:` PR** にする。
  [chachapoly-nonce-draft.md](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/blob/main/docs/upstream/chachapoly-nonce-draft.md)
- `wg_set_if()` の 6 KB スタック配列が BUILD_KERNEL の 3 KB スタックを溢れる →
  `kmm_malloc`/`kmm_free` に移動

### 設計論点の解決(2026-09-23)
[open-questions.md](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/blob/main/docs/upstream/open-questions.md) より:
- **A5(`wg_x25519.c` vendoring)→ 維持で決着** — cryptodev(`/dev/crypto`)に
  curve25519/X25519 の演算(`CRK_*`)が無く、カーネルの `crypto/curve25519.c` は
  PROTECTED/KERNEL ではユーザー空間から呼べない。upstream `wireguard-tools` も
  自前の curve25519 を vendoring しており前例に一致。
- **A6(xchacha の nonce)→ 同じ修正で修復済み** — `xchacha20poly1305_*` は
  24B nonce を HChaCha20 subkey + u64 剰余に分割し、同じ `chacha20poly1305_encrypt`
  に委譲する。よって u64 nonce 修正が cookie 経路も直す(**別修正は不要**)。
  libsodium 参照ベクタで実測一致を確認。

## 残っているもの

### マージ前ブロッカー
- **TAI64N(#14)** — monotonic 時刻が再起動でリセットされ、responder が
  タイムスタンプ増加を要求するため再接続不可。再現テストは完了、
  RTC / 永続化 / rollback の設計と実機検証は未完。
  [tai64n-reboot.md](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/blob/main/docs/upstream/tai64n-reboot.md)

### crypto: PR
- chachapoly + xchacha の KAT を crypto: コミット(`213cd66095`)へ fold
  (実装・boot 実測は済み。詳細は [[Verification]] の TV)

### 検証の残り
- TV extras:**chachapoly + xchacha + X25519(RFC 7748)+ BLAKE2s は完了**。残りは HKDF / full-handshake KAT
- TZ(ゼロ化)/ TE(エントロピー・コールドブート)/ T7(soak)
- **T5 実機 — 両ボードで in-kernel 版が実 Wi-Fi で成立(2026-09-26)**。
  ESP32-S3(ネイティブ Wi-Fi、ping 4/4)と **Spresense(GS2200M / usrsock 経由、
  handshake + 転送 496B/496B、ping 6/6)**。Spresense 側はドライバの送信が実際に usrsock を
  通ることを示す **機能的な相互接続性**の確認であり、**並行性の故障試験ではない**
  (送信ブロック・送信中の再設定・stop timeout・IOB 枯渇は強制していない)。
  ドライバは nuttx-13.0.1 にクリーン適用。実機イメージの TAI64N は**旧 uptime 版**で #14 の証拠ではない。
  **early-boot ハングの原因は特定済み(2026-09-27)** — 既知の cxd56 `CONFIG_RTC_HIRES` 回帰(#9)。
  **再現ビルド + headless 化も完了(2026-09-27)**: `scripts/kernel/build-spresense-kernel.sh` が
  クリーンな `nuttx-13.0.1` から #9 パッチ込みでビルド(ハッシュ出力)。rcS により
  **シリアル無操作のリセットだけで 32 秒後に ping 6/6** を実測 = 電源投入だけのデモが成立。
  **残:** AP/DHCP 失敗時の再試行・診断、反復コールドブート

### マージ前の修正(2026-09-27 対応済み)

- **#17 鍵・設定保存**: 保存失敗を成功扱いしない/置換前 unlink を廃止。
  故障注入試験 5/5 PASS。残は ENOSPC・二重writer・SmartFS の耐電源断
- **IOB**: 既定値に加え、明示的な `IOB_NCHAINS=0` をビルドエラーで名指し拒否
- **#14 TAI64N(部分)**: ハンドシェイクのタイムスタンプを `CLOCK_REALTIME` 化し、
  同一起動内の高水位で巻き戻し・重複を防止。uptime へフォールバックせず失敗を返す。
  fork `7936d68402` にコミット済み。**RTC が無い/信頼できない構成は依然未解決**で
  #14 はオープン(耐久性のある範囲予約は設計済み・未実装)

優先度と完了条件の正本は
[remaining-work.md](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/blob/main/docs/upstream/remaining-work.md)。
- PROTECTED(MPU)ビルド / SMP / 代表ボードでのスタック実測 / 持続フラッド時の可用性

### 本人の作業(upstream 投稿)
- 両 fork の push、upstream/master への rebase、PR 作成、dev@ 投稿
- 順序:#9(RTC_HIRES)→ chachapoly `crypto:` → dev@ 合意(#3)→
  PR-K1(driver)→ PR-A1(apps)

## リポジトリ状態
- fork は upstream 未 push。`net-wireguard` HEAD `66b7403c8a` /
  `system-wg` HEAD `24b3f311`(base upstream/master `c95c546c`)
