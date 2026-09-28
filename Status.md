# Status — 完了 / 残り

最終更新: 2026-09-28。詳細は repo の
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
- **A5(`wg_x25519.c` vendoring)→ 維持。ただし理由は 2026-09-28 に訂正** —
  当初「cryptodev に curve25519 の演算が無い」と記録していたが**これは誤り**。
  `swcr_dh_make_common` が `CRK_DH_COMPUTE_KEY` を `curve25519()` として実装している
  (`cryptosoft.c` のコメント自身が「curve25519 では p と g は固定」と書いている)。
  真の理由は**依存の代償**で、これらのハンドラは `CRYPTO_CRYPTODEV_SOFTWARE_CRYPTO`
  (`depends on CRYPTO_SW_AES`)でしか compile されないため、スカラー倍算 1 回のために
  AES・3DES・Blowfish・CAST・HMAC/PBKDF2 一式をマイコンの像に引き込むことになる。
  加えてドライバは**インタフェース公開鍵をカーネル側で導出**して `SIOCGWGIF` で返すので、
  ユーザー空間 X25519 が要るのは**オフラインの `pubkey` だけ**。T1 が両実装を相互検証している。
- **A6(xchacha の nonce)→ 同じ修正で修復済み** — `xchacha20poly1305_*` は
  24B nonce を HChaCha20 subkey + u64 剰余に分割し、同じ `chacha20poly1305_encrypt`
  に委譲する。よって u64 nonce 修正が cookie 経路も直す(**別修正は不要**)。
  libsodium 参照ベクタで実測一致を確認。

## 残っているもの

### マージ前の判断として OPEN のもの
- **TAI64N(#14)** — 時計を保持しないボードは、自分の過去のタイムスタンプを越えられず
  **発信側としては再接続できない**。2026-09-28 に**実機で対照実験として測定完了**:
  ボードへ何も送らない条件で、時計未設定なら **75 秒経ってもハンドシェイク成立せず**、
  ホストから時計を設定すると **4.1 秒で成立**。変数は時計だけ。
  なお素朴な「再起動後に ping」は 16 秒で成功してしまい**何も証明しない** —
  ping によって**ピア側が開始**し、responder は自分のタイムスタンプを必要としないため。
  [evidence/spresense-timestamp-2026-09-28.md](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/blob/main/docs/upstream/evidence/spresense-timestamp-2026-09-28.md)
  / [tai64n-decision.md](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/blob/main/docs/upstream/tai64n-decision.md)。
  **「証拠不足」ではなく「判断として」OPEN**:耐久性のある範囲予約は設計済み・未実装で、
  NuttX に保存の耐久性契約が無いため出さない。採用した設計(realtime + 起動内高水位、
  uptime へフォールバックしない)は Linux / wireguard-go と同じ契約で、
  **時計が無い場合は 1 度だけ警告して結果を明示する**。

### 実機が必要で未着手のもの
- **ESP32-S3 の資源測定と BUILD_PROTECTED 実機** — `esp32s3-devkit:knsh` は PROTECTED 構成。
  いずれもボードの接続が必要(2026-09-28 時点で接続されているのは Spresense のみ)。
- **#17 の SmartFS 耐電源断** — DTR リセットは電源断ではないため、制御可能な電源が必要。
- **usrsock 残件** — IOB 枯渇(`IOB_NBUFFERS` を絞った専用イメージで強制可能)、
  送信中の Wi-Fi 喪失(AP 側の操作が必要)。
- 反復コールドブート、AP/DHCP 失敗時の再試行・診断の作り込み。

### 本人の作業(upstream 投稿)
- 両 fork の push、upstream/master への rebase、PR 作成、dev@ 投稿
- 順序:#9(RTC_HIRES)→ chachapoly `crypto:` → dev@ 合意(#3)→
  PR-K1(driver)→ PR-A1(apps)
- **PR-A1 のスタイルは PR-K1 の先行マージに依存**:vendored な `wg_x25519.c/.h` を
  `tools/nxstyle.c` の `g_white_files[]` で除外しており、その 1 行は nuttx リポジトリ側に入る。

## 2026-09-28 に完了したもの

実測の詳細は [[Verification]] と
[verification-matrix.md](https://github.com/wwlapaki310/gsoc2026-nuttx-wireguard/blob/main/docs/upstream/verification-matrix.md)。

| | |
|---|---|
| **TP** BUILD_PROTECTED **実行** | MPU 分割で起動し、`wg` は `nuttx_user` 側、設定 ioctl が境界越えで無故障、実トンネル、`wg show` の読み方向、down/up。**既定メモリ分割のまま**。ポインタを持たない ioctl ABI が「リンクできる」ではなく「実際の特権境界を越える」ことの確認 |
| **TS** SMP | 4 CPU で flood と再設定・down/up を並行。`d_lock` 規律が初めて実並列で競合 |
| **TH** 実機の資源測定 | 120 秒負荷と down/up 40 回で heap・アロケーション数・IOB・スタック高水位が**完全一致**。**`wg_rx` は 1472 B / 6096 B (24.1%)** — `RXSTACKSIZE` 既定 6144 が実測で裏付けられた |
| **TZ** ゼロ化 | 生プロセスメモリを読み、up 中 32/32 → down 後**全ゼロ**。静的鍵は設計どおり保持でコピーは**ちょうど1個**。この非対称性はドライバの Documentation に明記 |
| **TE** 乱数 | 実機 3 回再起動で `wg genkey` 3 件すべて相違(既定の xorshift128 は定数シードで毎回同じ鍵になる罠) |
| **T7** soak | rekey 151 回・endpoint 移動 10 回・down/up 100 回で資源がブート値に完全復帰 |
| **TR (c)(d)** | 窓外カウンタと型・長さファジング 3099 件 |
| **T0** スタイル | 全ソース + `.config` の鍵混入検査。ベンダ除外は `nxstyle.c` の既存機構で |
| **TV** HKDF | ドライバ自身の HMAC/HKDF と 5.4 定数を 11/11 一致 |
| **T8** CMake | **オブジェクトの存在まで**検査(グロブが外れると無言で登録されない壊れ方をするため)。副産物: `rv-virt:netnsh64`/`netnsh` は **stock でも** CMake で `libm.a` 欠落によりビルド不可 |
| **#17 2 件目のバグ** | 両置換経路が固定名 `.tmp` を共有 → 片方が rename 済みだと他方は `ENOENT` で**正しい設定を消してから**やり直す。pid 付き一時名とフォールバック抑止で修正。受入試験は ENOSPC(実際に FS を満杯にする)と同時 2 ライタを含め 9/9 |

## リポジトリ状態
- fork は upstream 未 push。`net-wireguard` HEAD `b230ee4876` /
  `system-wg` HEAD `691311a4`(base upstream/master `c95c546c`)
- 実機 Spresense には測定用イメージ(`--measure`: `STACK_COLORATION` + procfs)が入っている。
  ヘッドレス動作は同じで、リセットだけでトンネルが張れる。
