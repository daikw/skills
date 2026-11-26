# サポート界面への異種マテリアル活用パターン集

X (Twitter) 上の実践報告から収集した、サポート界面（interface）に本体とは別のマテリアルを使うパターン集（2026-07 時点）。原理は共通しており、「**相溶性のないポリマー同士は層間接着しない**」という性質を利用して、界面のみを異種材にすることでサポートを無傷で剥がす。

## パターン一覧（材料ペア）

| 本体 | 界面/サポート | 分離方式 | コスト | 実践報告の要点 |
|---|---|---|---|---|
| PETG | PLA | 剥離（ぺりぺり） | ◎ 余り材で可 | 定番。Top Z distance 0 でも密着状態から剥がれる。サポート面の方が滑らかになるという報告もある |
| PLA | PETG | 剥離 | ◎ | 逆の組み合わせも同様に有効。透明 PETG をサポートにすると見分けやすい |
| TPU | PLA | 剥離 | ◎ | 「程よくくっつき綺麗に剥がれる」。フォーミング系 TPU はサポート最小化が前提 |
| ABS / ASA | HIPS | 剥離またはリモネン溶解 | ○ | 剥離用途が現実的。**溶解は非推奨**: リモネンは ABS 本体も侵す |
| PLA / PETG / ナイロン | BVOH | 水溶 | △ 高価（~$80-90/500g） | PVA より速く溶け、接着相性の幅も広い。薄層の interface に限定すれば消費量は少ない |
| PLA 等（低温材） | PVA | 水溶 | △ | 中空・複雑形状の決定版だが、**吸湿に極端に弱い**（糸引きや脆化が起きやすい）。乾燥保管が必須 |
| ナイロン / PC / PEEK | AquaSys 120/180 | 水溶 | ✕ 高価 | PVA が焦げてしまう高温材向けの専用品 |
| PLA / PETG | 専用サポート材（Bambu Support for PLA/PETG 等） | 剥離 | ○ | 界面品質は最良との報告。組成は非公開（PLA ベース説、TPU+PETG 説あり）。Bambu「Support for ABS」は実質 HIPS |

## スライサー設定パターン

- **interface のみ異種材にする**: サポート本体には本体と同じ材料を使い、interface 層（2-3 層）だけに異種材を割り当てる。高価な水溶材や専用材の消費量を 1 桁減らせる。Bambu Studio では、サポート設定で interface filament を個別に指定できる
- **隙間をなくして密着させる**: 異種材の界面であれば接着しないため、通常のサポートのような隙間が不要になる。実測で最良との報告（@ddesign, 2025-07）: `Top Z distance = 0mm`、`Top interface spacing = 0mm`、`Interface pattern = Rectilinear interlaced`。隙間をゼロにすることで、サポートに接する面の品質が向上する
- **マルチパーツへの材料割り当て**: OBJ 等でインポートし、パーツごとに filament 1 = PLA / filament 2 = PETG を割り当てれば、嵌合パーツの「くっつかない」組み立て（interlocked print-in-place）にも同じ原理を流用できる（@adnarimnavi の PrusaXL 事例: PLA ハンドル + PETG スプリングの一体印刷）

## ハードウェア形態別の注意

| 形態 | 相性 | 注意点 |
|---|---|---|
| デュアルノズル（H2D/H2C, IDEX 等） | ◎ | パージ不要・コンタミなし・造形時間の増加が最小限。「dual nozzle ではプロファイル調整すれば no scarring」（@Latinvixen） |
| AMS / MMU（単ノズル切替） | ○ | フィラメント交換に伴うパージ廃棄物（"poops"）が発生する。interface 層だけを異種材にして交換回数を抑える。`Long retraction when cut` でパージを約 25% 削減できる |
| 単ノズル手動切替 | △ | **クロスコンタミに注意**: パージしても残留した PLA が PETG の押し出しに微膜として混入し、界面近傍の層間接着を破壊するという報告がある（@Leonard0Retard0）。強度部品では避ける |

## 落とし穴

- **PLA マット系は非推奨**: Bambu wiki の PETG×PLA 剥離手法では PLA Basic のみが推奨されている。マット系はフィラーの影響で挙動が変わる（@yakumoreo89300 の指摘）
- **PVA は乾燥状態を保つ**: 吸湿すると印刷不能なレベルまで劣化する。乾燥剤を入れた密閉保管と、印刷前の乾燥を行う
- **HIPS 溶解は ABS を侵す**: 溶解前提の HIPS 運用は事実上 breakaway 専用と考える
- **サポート材と気付かずに本体を印刷する**: サポート用 PLA を通常の PLA と取り違えると層間剥離が起きる（AMS 在庫のラベリングを厳格に行う）
- **強度が必要な部品での単ノズル異種材使用**: 上記のコンタミ問題があるため、デュアルノズル機を使うか同種材サポートに戻す

## 出典（X posts, 収集 2026-07-30）

- @Latinvixen 2026-07-09 — PETG サポート + PLA Tough、デュアルノズルで no scarring（728 likes）
- @Tsukasa_3D 2024-07-09 — PETG 本体 + PLA サポート、密着状態からの剥離・サポート面が滑らか（241 likes）
- @mcafe68 2024-10-26 — AMS 導入で support interface に PETG、「パリリッと剥がせる」
- @goshintai_crf 2025-11-27 — PLA×PETG、0 距離設定でも剥離
- @shirohebi 2024-12-20 — PLA×PETG サポート推奨
- @Natsu_umidigi 2026-06-30 — PETG のサポートに PLA「めちゃキレイに剥がれる」
- @sat_chan_pe 2021-04-23 — TPU 本体 + PLA サポート（Creator3）
- @ddesign 2025-07-08 — PLA 専用サポート + Top Z distance/interface spacing 0mm + Rectilinear interlaced がベスト
- @PatrickLebel9 2026-04-10 / 2026-07-28 — H2D で ABS+HIPS interface、X1C 比での運用差。単ノズルはパージ増が必要
- @Leonard0Retard0 2026-07-26 — 単ノズルのクロスコンタミによる層間接着破壊の機序
- @Jorel_2557 2026-07-26 — PVA/BVOH/AquaSys/HIPS の体系的整理（溶媒・弱点・適合材）
- @3DPBelgian 2025-09-29 — ABS サポート選定の苦悩（リモネンが ABS を侵す、PVA 温度不適合、BVOH 高価）
- @emberprototypes / @VectorRoll 2025-07-06 — Bambu 専用サポート材の組成考察（Support for ABS ≒ HIPS）
- @maahirpanchal 2024-09 — AMS で専用サポート材プロファイルを流用して PLA/ABS を相互 interface 化
- @yakumoreo89300 2026-07-27 — PLA マット系が Bambu wiki 推奨外という指摘
- @adnarimnavi 2024-02-13 — PrusaXL で PLA+PETG interlocked 一体印刷（262 likes）
- @GUMM13 2025-01-05 — 水溶サポートは AMS 交換時の廃棄物でむしろ非効率になりうる
- @BambulabGlobal 2024-04-08 — Long retraction when cut でパージ最大 25% 減
