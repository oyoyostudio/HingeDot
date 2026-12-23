# HingeDot｜購入先と費用の試算

2026-12-24に調べた値段です。$1＝161.6円で換算。在庫と値段は変わるので、買う前に各ページで確かめてください。**まだ何も発注していない段階の見積もり**で、工具代は含みません。

## 1台の合計

| 作り方 | 合計（円） |
|---|---|
| **A. 部品をすべて自分ではんだ付け** | **約4.4万〜約7.5万** |
| B. スイッチ以外の小さな部品をJLCPCBに付けてもらう | 約6.2万〜約9.4万 |

差は、JLCPCBの実装費（19,460〜22,650円）です。0.6 mm厚の基板は高いほうの Standard 実装になる前提で、2設計分の初期費がかかります。

## 内訳（AとBに共通）

| 部品 | 数 | 購入先 | 円 | 根拠 | メモ |
|---|---|---|---|---|---|
| キースイッチ Kailh PG1316S 40gf（CPG1316S01D02） | 5個入り×9（39個＋予備6） | [beekeeb](https://shop.beekeeb.com/products/pg1316s-40gf) | 5,400 | 確認 | 1袋600円。予備: [Keycapsss 35gf](https://keycapsss.com/Kailh-PG1316S-Ultra-Thin-Notebook-Switch/KC10231-35) 10個 €7.40 |
| マイコン nice!nano v2 | 2個入り×1（1個は予備） | [beekeeb](https://shop.beekeeb.com/products/nicenano) | 10,500 | 確認 | **日本では下の「技適」を先に読む。** 1個売り: [42. Keebs](https://42keebs.eu/shop/parts/controllers/nice-nano-v2-wireless-controller/) €25.05＋送料 |
| トラックポイント Sprintek SK8707-01-004 | 1 | [Sprintek 公式](https://store.sprintek.com/category/flexpoint-pointing-stick) | 4,610 | 確認 | $28.55、在庫あり。赤いキャップは別 |
| SK8707 の国際送料 | 1 | 同上 | 2,500〜6,500 | 見込み | 注文画面で確認 |
| FFC 14芯・0.5 mm・同方向・全長30 mm | 1＋予備 | [AliExpress の候補](https://www.aliexpress.us/item/3256802201179786.html) | 300〜1,000 | 見込み | 長さ30 mmとA型を選べるか要確認。Molex 15266-0139 は [RS UK](https://uk.rs-online.com/web/p/ribbon-cable/0685090) が50本 £189.57 で割高 |
| LiPo電池 約3×16×56 mm・保護回路付き | 1 | **未発見** | 800〜2,500 | 見込み | ぴったりの市販品が見つかっていない。寸法の見直しもありうる |
| 磁石、M1.7ねじ、φ1.5ステンレス棒、PETシート、絶縁テープ、エナメル線 | 一式 | 通販・ホームセンター | 2,000〜4,000 | 見込み |  |
| 基板4種（左右メイン0.6 mm黒、左右底板1.0 mm黒） | 各5枚 | [JLCPCB](https://cart.jlcpcb.com/quote) | 8,000〜15,000 | 見込み | データを入れて見積もるまで不明 |
| 上枠（透明レジン）左右 | 各1 | [JLC3DP](https://jlc3dp.com/3d-printing-quote) | 2,500〜6,000 | 見込み |  |
| キートップ39個（MJF PA12）と赤キャップ | 一式 | [JLC3DP](https://jlc3dp.com/3d-printing-quote) | 1,000〜4,000 | 見込み | 材料代だけなら約560円（12.5 cm³、$0.275/g）。個数の多さで上がりうる |
| 背の帯（透明レジンの試作） | 1 | [JLC3DP](https://jlc3dp.com/3d-printing-quote) | 300〜1,500 | 見込み | 本番のポリカーボネート切削は見積もり前で、合計に含めない |
| JLC の送料 | 1 | JLC | 2,500〜5,000 | 見込み | 基板と印刷をまとめない場合は増える |
| 輸入時の税・手数料 |  |  | 2,000〜5,000 | 見込み |  |
| **小計** | | | **42,410〜71,010** | | |

## AとBで違う部分

| 作り方 | 中身 | 円 | 根拠 |
|---|---|---|---|
| A | ダイオード39・FFCコネクタ2・電源スイッチ・抵抗・コンデンサを自分で買う（[LCSC](https://www.lcsc.com/)） | 1,500〜3,500 | 見込み |
| B | JLCPCBの実装（左右、各2枚） | 19,460〜22,650 | [料金表](https://jlcpcb.com/help/article/pcb-assembly-price)から計算 |

- 「確認」は販売ページで見た値段、「見込み」は見積もりを取る前の仮の幅です。
- beekeeb は$80を超えると、多くの地域へ送料無料です（[送料の説明](https://shop.beekeeb.com/policies/shipping-policy)）。スイッチとマイコンを一緒に買うと超えます。
- キースイッチはJLCPCBでは在庫0でした。

### JLCPCB / LCSC の小さな部品

| 部品 | LCSC番号 | 1台の数 | 単価 |
|---|---|---|---|
| 1N4148WT（SOD-523） | [C68948](https://jlcpcb.com/partdetail/C68948) | 39 | $0.015 |
| FH12-14S-0.5SH(55) | [C5378715](https://jlcpcb.com/partdetail/C5378715) | 2 | $0.539 |
| 電源スイッチ MSK12C02 | [C431540](https://jlcpcb.com/partdetail/C431540) | 1 | $0.052 |
| 抵抗 4.7 kΩ | [C25900](https://jlcpcb.com/partdetail/C25900) | 2 | $0.001 |
| 抵抗 10 kΩ | [C25744](https://jlcpcb.com/partdetail/C25744) | 1 | $0.001 |
| コンデンサ 100 nF | [C1525](https://jlcpcb.com/partdetail/C1525) | 1 | $0.003 |

## 日本で使う場合の「技適」

nice!nano v2 は、日本の技適（無線機器の認証）を取っていないという情報が複数あります（[例](https://note.com/yuuki_iwasaki/n/n6d46e1835fcb)）。公的なデータベースでの確認はまだです。技適のない機器で電波を出すと電波法違反になるおそれがあるため、買う前に確認が必要です。

代わりの候補は [Seeed XIAO BLE nRF52840](https://akizukidenshi.com/catalog/g/g117341/)（1,780円、在庫あり、技適番号 211-220207）です。ただし使える端子が11本で、今の設計が使う16本に足りません。替えるには、端子を増やす部品を足して左の基板を設計し直す必要があります。
