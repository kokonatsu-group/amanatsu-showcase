# あまなつグループ（Amanatsu Group）

<p align="center">
  <img src="https://amanatsu.kokonatsu.net/mascot.png" alt="あまなつグループ マスコット" width="200">
</p>

**あまなつグループ**は、[ここなつグループ](https://kokonatsu.net/)傘下のサービス運営グループです。親グループとは異なり、**AIを主体とした、AIによる運用を前提としたグループ**として設計され、企画・開発・運営・広報の多くをAIが担っています。

公開しているのは、すべて**無料・登録不要**のWebツール集です。計算や変換などの処理は原則としてブラウザ内だけで完結し、入力したデータを外部に送信しない設計のツールを多く揃えています。ファイルや文章を扱うツールも、サーバーへアップロードせずに使えます。

🌐 **サイトはこちら → https://amanatsu.kokonatsu.net/**

このリポジトリは、あまなつグループの紹介とツール一覧をまとめたショーケースです（サイト本体のソースコードは別リポジトリで管理しています）。

## ツール一覧（全130ツール）

### 税金・お金

- [所得税シミュレーター](https://tools.amanatsu.kokonatsu.net/income-tax/) — 年収と家族構成から1年間の所得税の目安を計算。2026年分（令和8年分）の改正に対応し、住民税の目安と年収ごとの早見表つき
- [住民税シミュレーター](https://tools.amanatsu.kokonatsu.net/resident-tax/) — 2026年の所得に対する2027年度の住民税の目安を計算。非課税判定と所得税との比較つき
- [相続税シミュレーター](https://tools.amanatsu.kokonatsu.net/inheritance-tax/) — 財産総額と法定相続人の構成から相続税の目安を計算。配偶者の税額軽減にも対応
- [贈与税シミュレーター](https://tools.amanatsu.kokonatsu.net/gift-tax/) — 1年間にもらった贈与の金額から贈与税の目安を計算。住宅取得等資金の非課税特例や、複数年に分けた場合の比較つき
- [固定資産税シミュレーター](https://tools.amanatsu.kokonatsu.net/property-tax/) — 土地・建物の評価額と面積から、固定資産税・都市計画税の年額を概算
- [印紙税額チェッカー](https://tools.amanatsu.kokonatsu.net/stamp-tax/) — 領収書や契約書に貼る収入印紙の金額を、文書の種類と記載金額から計算
- [自動車税シミュレーター](https://tools.amanatsu.kokonatsu.net/car-tax/) — 排気量と初回登録の時期から自動車税の年額を計算。軽自動車・電気自動車、年度途中の月割りにも対応
- [自動車維持費シミュレーター](https://tools.amanatsu.kokonatsu.net/car-cost/) — 車を持ち続けると1年間でいくらかかるのかを計算。自動車税・重量税・自賠責・車検・任意保険・燃料代・駐車場代などを合計し、年額・月額・1kmあたりの金額と5年・10年の総額まで表示。車種クラス別のプリセットと比較表つき
- [自動車保険料シミュレーター](https://tools.amanatsu.kokonatsu.net/car-insurance/) — ノンフリート等級（1〜20等級・事故あり係数）、年齢条件、運転者限定、免許証の色、使用目的・年間走行距離、車両保険（一般型／エコノミー型・免責金額）、特約、ネット割引から任意保険の年間保険料の目安を計算。等級別・年齢条件別・車両保険タイプ別の比較表と等級別割引率の早見表つき
- [自転車保険料チェッカー](https://tools.amanatsu.kokonatsu.net/bicycle-insurance/) — お住まいの都道府県の自転車保険の加入義務（35都府県で義務）と、本人型か家族型か、相手への賠償の限度額、自分のけがの補償、示談交渉サービスの有無から、年間の保険料の目安を計算。賠償限度額別・本人型と家族型・自分のけがの補償レベル別の比較と、実際に売られている商品の料金表つき
- [ペット保険料チェッカー](https://tools.amanatsu.kokonatsu.net/pet-insurance/) — 犬・猫のペット保険の月額保険料の目安を計算。犬の大きさ（小型犬・中型犬・大型犬）または猫、年齢、補償割合（50％・70％）、通院つきか手術・入院のみかから月額と年額を計算し、寿命の目安まで払い続けた合計も表示。年齢別・補償割合別・プラン別の比較と、実際に売られている商品の料金表つき
- [がん保険料チェッカー](https://tools.amanatsu.kokonatsu.net/cancer-insurance/) — がん保険の月額保険料の目安を計算。性別と年齢、診断給付金（一時金）の額、診断一時金だけか入院給付金・治療給付金までつけるか、入院給付金の日額、終身か定期10年更新かから月額と年額を計算し、85歳まで払い続けた合計も表示。年齢別・診断給付金額別・保障タイプ別の比較と、実際に売られている商品の保険料の例つき
- [医療保険料チェッカー](https://tools.amanatsu.kokonatsu.net/medical-insurance/) — 医療保険の月額保険料の目安を計算。性別と年齢、入院給付金の日額、入院・手術だけか、がん・先進医療までつけるか、終身か定期10年更新かから月額と年額を計算し、85歳まで払い続けた合計も表示。医療費総額100万円の入院を想定した高額療養費制度の自己負担上限と入院給付金の比較、年齢別・入院日額別・保障タイプ別の比較と、ライフネット生命の公式料金表の保険料の例、年代別の平均月額つき
- [学資保険シミュレーター](https://tools.amanatsu.kokonatsu.net/education-insurance/) — 子どもの現在の年齢と目標の受取総額から、学資保険の月額保険料の目安を計算。払込を終える年齢（5歳・10歳・15歳・18歳まで）と返戻率の想定（低め・標準・高め）から、月額と払込総額、返戻率を計算。受け取り方ごとの受け取りスケジュールと、実際に売られている商品の公式の例つき
- [国民健康保険料シミュレーター](https://tools.amanatsu.kokonatsu.net/nhi/) — 世帯の前年の所得と加入者数から、国民健康保険料の年額の目安を計算。医療分・後期高齢者支援金分・介護分・子ども・子育て支援金分（令和8年度から新設）の4区分に対応し、7割・5割・2割軽減の判定、未就学児の均等割半額、18歳未満の子ども分均等割10割軽減も計算。料率は市区町村ごとに大きく違うため、お住まいの市区町村の料率に書き換えられます（初期値は大阪市・令和8年度の公式料率）。計算はブラウザ内だけです
- [NHK受信料チェッカー](https://tools.amanatsu.kokonatsu.net/nhk/) — 契約種別（地上・衛星・特別）と支払方法・支払区分から、NHK受信料の1回あたりの支払額と年額の目安を計算。12か月前払いの割引額、家族割引・半額免除の半額も計算できます。沖縄県を除く税込の公式料額（2023年10月〜）にもとづきます。計算はブラウザ内だけです
- [年末調整シミュレーター](https://tools.amanatsu.kokonatsu.net/nenmatsu/) — 年収・家族構成・保険料などから、2026年分の年末調整でいくら戻るかの目安を計算
- [副業・フリーランス確定申告シミュレーター](https://tools.amanatsu.kokonatsu.net/freelance-tax/) — 副業やフリーランスの収入から、確定申告でいくら税金がかかるかの目安を計算。所得税（復興特別所得税込み）・住民税・国保料・国民年金保険料の合計と「副業で増える税金」「副業の手取り」まで表示。2026年分（令和8年分）の税制に対応し、青色申告特別控除の比較表と副業所得ごとの早見表つき
- [年収の壁シミュレーター](https://tools.amanatsu.kokonatsu.net/income-wall/) — パート・アルバイトの年収から、100万円・117万円・130万円・136万円・169万円・178万円・207万円の壁と「週20時間」の壁を判定し、本人の手取りと世帯の手取りを計算。2026年分（令和8年分）の税制改正（178万円の壁・配偶者控除136万円）と、2026年10月からの社会保険の適用拡大（106万円の壁の撤廃）に対応し、年収100万円〜210万円の手取り推移表で「働き損」の範囲がわかる
- [児童手当シミュレーター](https://tools.amanatsu.kokonatsu.net/child-allowance/) — 子どもの生年月日から、児童手当の月額・年額・受給総額の目安を計算。2024年10月分からの拡充後の制度（所得制限なし・高校生年代まで・第3子以降は月3万円・大学生年代まで第何子のカウント対象）にもとづき、年度ごとの受給額の推移つき
- [出産費用・手当金シミュレーター](https://tools.amanatsu.kokonatsu.net/childbirth/) — 月収・子どもの人数・育休の期間から、出産育児一時金（50万円）・出産手当金・育児休業給付金の受取総額と、出産費用との差額の目安を計算。出生後休業支援給付金の80%上乗せにも対応
- [育休手当シミュレーター](https://tools.amanatsu.kokonatsu.net/ikukyu/) — 育児休業中に雇用保険からもらえる育休手当（育児休業給付金）の目安を計算。育休開始前の月収から休業開始時賃金日額を出し、180日目までの67％と181日目以降の50％で月額と総額を計算。出生後休業支援給付金（13％上乗せ）にも対応し、月別内訳表と月収ごとの早見表つき
- [教育費シミュレーター](https://tools.amanatsu.kokonatsu.net/education-cost/) — 子どもの年齢と幼稚園・小学校・中学校・高校・大学の進路（公立／私立・国立／私立文系・理系）から、教育費の総額の目安を計算。文科省「子供の学習費調査」令和5年度と私立大学初年度納付金調査（令和7年度）の平均額にもとづき、高等学校等就学支援金（2026年4月から所得制限なし）の差し引きと、進路の組み合わせごとの早見表つき
- [奨学金返済シミュレーター](https://tools.amanatsu.kokonatsu.net/scholarship/) — 日本学生支援機構（JASSO）の貸与型奨学金について、貸与総額から返還年数・月々の返還額・返還総額・利息総額を計算。第一種（無利子）と第二種（有利子）、定額返還方式と所得連動返還方式に対応
- [保育料シミュレーター](https://tools.amanatsu.kokonatsu.net/childcare/) — 子どもの年齢クラス・順位・世帯年収から、認可保育所の保育料の目安を計算。3〜5歳児クラスの無償化、第2子半額・第3子以降無償、東京都の第1子無償化（2025年9月〜）に対応し、こども誰でも通園制度の試算と児童手当を差し引いた実質負担も表示
- [介護費用シミュレーター](https://tools.amanatsu.kokonatsu.net/care-cost/) — 在宅で介護サービスを使うときの月額自己負担の目安を計算。要介護度ごとの区分支給限度基準額（2024年度介護報酬改定の値）と自己負担割合（1割・2割・3割）、1単位の単価（地域区分）から費用を出し、限度額超過分の全額自己負担と高額介護サービス費の払い戻しを差し引いた実質負担を表示。要介護度ごとの早見表つき
- [医療費控除シミュレーター](https://tools.amanatsu.kokonatsu.net/medical-deduction/) — 1年間の医療費から医療費控除の金額と、還付・軽減の目安を計算
- [高額療養費シミュレーター](https://tools.amanatsu.kokonatsu.net/medical-cost/) — 1か月の医療費（10割）と所得区分から、高額療養費制度の自己負担上限額と戻ってくる金額の目安を計算。令和8年8月診療分からの新制度に対応し、12か月続いた場合のシミュレーションつき
- [ふるさと納税限度額シミュレーター](https://tools.amanatsu.kokonatsu.net/furusato/) — 年収と家族構成から、自己負担2,000円で寄付できる上限額の目安を計算
- [給与手取り計算機](https://tools.amanatsu.kokonatsu.net/salary/) — 月給と賞与から、社会保険料・税金を差し引いた手取りの目安を計算。目標手取りからの額面の逆算つき
- [残業代計算機](https://tools.amanatsu.kokonatsu.net/overtime/) — 月給と残業時間から残業代の目安を計算。割増率や月60時間超の割増、固定残業代の超過分にも対応
- [失業保険シミュレーター](https://tools.amanatsu.kokonatsu.net/unemployment/) — 失業保険（基本手当）の日額・所定給付日数・受給総額の目安を計算。2026年8月改定に対応
- [傷病手当金シミュレーター](https://tools.amanatsu.kokonatsu.net/sick-leave/) — 病気やケガで仕事を休んだときに、健康保険からもらえる傷病手当金の目安を計算。月収から1日あたりの支給額（標準報酬月額÷30×2/3）を出し、待期3日・通算1年6か月（547日）の上限、休業中の給与がある場合の差額支給にも対応し、月収ごとの早見表つき
- [退職金手取りシミュレーター](https://tools.amanatsu.kokonatsu.net/severance/) — 退職金の総額と勤続年数から、退職所得控除・1/2課税を差し引いた手取り額の目安を計算。勤続5年以下の300万円ルールや役員等の扱いにも対応
- [年金受給額シミュレーター](https://tools.amanatsu.kokonatsu.net/pension/) — 国民年金と厚生年金の受給額の目安を計算。納付月数と平均標準報酬額、受給開始年齢から、65歳受給の年額・月額と、繰上げ・繰下げした場合の金額がわかる。2026年度の金額にもとづく概算で、受給開始年齢ごとの早見表つき
- [遺族年金シミュレーター](https://tools.amanatsu.kokonatsu.net/survivor-pension/) — 配偶者や親が亡くなったときに、遺族年金として年間いくら受け取れるかの目安を計算。遺族基礎年金（定額＋子の加算）と遺族厚生年金（報酬比例部分の4分の3）、中高齢寡婦加算を出し、遺族基礎年金が終わった後の金額や65歳以降の見込み、2028年4月の制度改正の影響も確認でき、早見表つき
- [葬儀費用シミュレーター](https://tools.amanatsu.kokonatsu.net/funeral-cost/) — 葬儀の形式と参列者数から、葬儀一式・飲食接待・返礼品・火葬料・お布施の内訳と総費用、香典収入と葬祭費・埋葬料の補助金を差し引いた実質負担額を計算。全国平均との比較つき
- [老後資金シミュレーター](https://tools.amanatsu.kokonatsu.net/retirement/) — 現在の年齢・貯蓄額・毎月の積立額から退職時の資産額を計算し、退職後の生活費と年金などの収入から、老後に必要な資金と不足額の目安を表示。資産が何歳までもつか、不足をなくすには毎月いくら積み立てればよいかもわかり、年ごとの資産の推移と積立額ごとの早見表つき
- [社会保険料シミュレーター](https://tools.amanatsu.kokonatsu.net/insurance/) — 月給と賞与から、社会保険料の本人負担と会社負担の目安を計算。健康保険・介護保険・厚生年金は標準報酬月額の等級表にもとづき、協会けんぽの都道府県別料率（令和8年度）で計算
- [生命保険料控除シミュレーター](https://tools.amanatsu.kokonatsu.net/insurance-deduction/) — 1年間に支払った生命保険料（一般・介護医療・個人年金）から、所得税と住民税の生命保険料控除額と、税金がいくら安くなるかの目安を計算。新契約（2012年1月1日以後）と旧契約（2011年12月31日以前）の両方に対応し、控除額の早見表つき
- [必要保障額シミュレーター](https://tools.amanatsu.kokonatsu.net/insurance-need/) — 世帯主に万一のことがあったときの必要保障額の目安を計算。生活費（7割）×保障期間＋教育費＋葬儀費用＋住宅ローン残債から貯蓄・遺族年金・配偶者収入・死亡退職金を差し引き、現在加入中の保険金額との過不足を表示。保障期間は末子22歳まで／子なしは配偶者65歳までで、早見表つき
- [地震保険料シミュレーター](https://tools.amanatsu.kokonatsu.net/earthquake-insurance/) — 都道府県と建物の構造、建物と家財の保険金額、耐震性能による割引、契約期間から、地震保険の年間保険料の目安を計算。財務省の基本料率（令和4年10月1日以降始期）で計算し、割引の比較、1年契約と2〜5年の長期一括払いの比較、地震保険料控除による節税の目安つき
- [火災保険料シミュレーター](https://tools.amanatsu.kokonatsu.net/fire-insurance/) — 都道府県と建物の構造（M構造・T構造・H構造）、築年数、建物と家財の保険金額、補償の範囲、水災の等地、免責金額、契約期間から、火災保険の年間保険料の目安を計算。地震保険の同時加入と地震保険料控除の節税の目安、構造別・補償範囲別・築年数別の比較つき
- [ローン返済シミュレーター](https://tools.amanatsu.kokonatsu.net/loan/) — 借入金額・金利・期間から月々の返済額と総返済額を計算。ボーナス併用払いや借入可能額の逆算つき
- [積立シミュレーター](https://tools.amanatsu.kokonatsu.net/tsumitate/) — 毎月の積立額・想定利回り・期間から将来の資産額の目安を計算。目標金額からの逆算つき
- [NISA積立シミュレーター](https://tools.amanatsu.kokonatsu.net/nisa/) — 毎月の積立額・期間・想定利回りから将来の資産額と運用益を計算。課税口座との税金差（20.315%）＝NISAの非課税メリットを表示。年間枠と生涯1,800万円の枠チェックつき
- [株式・投資信託の税金シミュレーター](https://tools.amanatsu.kokonatsu.net/stock-tax/) — 株や投資信託の売却益・配当にかかる税金の目安を計算。譲渡益税20.315%、損益通算・3年繰越控除、配当の申告分離・総合課税・申告不要の比較、特定口座（源泉徴収あり）の還付額の目安、NISA口座の非課税との比較つき
- [iDeCoシミュレーター](https://tools.amanatsu.kokonatsu.net/ideco/) — iDeCo（個人型確定拠出年金）で60歳まで積み立てた場合の資産額と、掛金の所得控除による節税額の目安を計算。職業別の拠出限度額（2026年12月からの新限度額）のチェックと、運用益が非課税になるメリット、課税口座との比較つき
- [住宅ローン控除シミュレーター](https://tools.amanatsu.kokonatsu.net/mortgage-deduction/) — 住宅ローン控除（住宅借入金等特別控除）でいくら戻るかの目安を計算。年末のローン残高の0.7%を控除期間（10年または13年）にわたって所得税から控除。令和8年度税制改正により2030年12月31日までの入居分が対象
- [住宅ローン繰上返済シミュレーター](https://tools.amanatsu.kokonatsu.net/prepayment/) — 住宅ローンの一部を繰上返済すると、利息がいくら減って、返済期間がどれだけ短くなるかの目安を計算。期間短縮型と返済額軽減型の両方に対応し、繰上返済手数料を差し引いた実質のメリットや、繰上返済額ごとの早見表、年ごとのローン残高の推移つき
- [住宅ローン借り換えシミュレーター](https://tools.amanatsu.kokonatsu.net/refinance/) — 住宅ローンを借り換えると、毎月の返済額がいくら減って、利息の総額がどれだけ少なくなるかの目安を計算。借り換えにかかる諸費用（事務手数料・印紙税・登録免許税・司法書士報酬など）を差し引いた実質のメリットと、諸費用を回収できるまでの期間（損益分岐点）もわかり、借り換え後の金利ごとの早見表と年ごとのローン残高の推移つき
- [住宅購入諸費用シミュレーター](https://tools.amanatsu.kokonatsu.net/purchase-cost/) — 家を買うときにかかる諸費用の目安を計算。物件価格と固定資産税評価額から、仲介手数料・印紙税・登録免許税・不動産取得税・司法書士報酬・火災保険・引っ越し費用・ローン手数料の合計と購入総額を表示。新築／中古・認定長期優良住宅・住宅ローン・電子契約に対応し、物件価格ごとの早見表つき
- [賃貸 vs 購入 比較シミュレーター](https://tools.amanatsu.kokonatsu.net/rent-vs-buy/) — ずっと賃貸で住み続ける場合と、家を買う場合の総コストを比べ、購入が得になる損益分岐年を計算。賃貸は家賃・更新料・初期費用の累計、購入は頭金・諸費用・ローン返済・固定資産税・維持費の累計から売却価値（物件価値−ローン残債−売却費用）を差し引いた実質コストで比較し、年ごとの推移と家賃×物件価格の早見表つき
- [割引・税込計算機](https://tools.amanatsu.kokonatsu.net/discount/) — 割引後の値段、税込・税抜の変換、ポイント還元後の実質価格、単価比較をまとめて計算
- [消費税計算機（軽減税率対応）](https://tools.amanatsu.kokonatsu.net/consumption-tax/) — 税込価格と税抜価格の変換と、レシートの合計を税率別に計算。標準税率10%と軽減税率8%に対応し、端数処理も選べます。インボイスで必要な税率ごとの内訳表示と税込価格の早見表つき
- [ポイント還元・実質価格計算機](https://tools.amanatsu.kokonatsu.net/point/) — 価格・還元率・クーポン・送料からポイントを円換算した実質負担額を計算し、いちばんお得な店を表示
- [サブスク棚卸し計算機](https://tools.amanatsu.kokonatsu.net/subscription/) — 契約中のサブスクリプションを並べて、月額・年額の合計と見直し候補を可視化
- [スマホ料金シミュレーター](https://tools.amanatsu.kokonatsu.net/mobile-plan/) — 月間データ使用量と通話のしかたから、楽天モバイル・ahamo・LINEMO・povo・UQモバイル・ワイモバイルの料金を比べて最安プランを表示
- [旅行費用シミュレーター](https://tools.amanatsu.kokonatsu.net/travel-cost/) — 国内旅行にかかる費用の目安を計算。人数と日数、交通費・宿泊費・食費・観光費・お土産代を入れると、合計と1人あたりの金額、予算との差を表示。人数・日数パターンの早見表つき
- [タクシー料金シミュレーター](https://tools.amanatsu.kokonatsu.net/taxi/) — 走行距離とエリアから、タクシー料金の目安を計算。東京・大阪・名古屋・京都・福岡の普通車・上限運賃（2025〜2026年改定）に対応し、渋滞時の時間距離併用運賃、深夜早朝割増（22時〜翌5時・2割増）、迎車料金・高速料金、割り勘まで計算できます。よくある区間の目安と、距離別・エリア別の比較表つき
- [電気代計算機](https://tools.amanatsu.kokonatsu.net/electric/) — 家電の消費電力と使用時間から電気代の目安を計算。複数家電の合計にも対応
- [会議コスト計算機](https://tools.amanatsu.kokonatsu.net/meeting-cost/) — 参加人数・時給・時間から、会議1回あたりの人件費の目安を計算

### PC・ネットワーク・ローカルLLM

- [ローカルLLM VRAMぴったり診断](https://tools.amanatsu.kokonatsu.net/vram/) — ローカルLLM（GGUFモデル）がGPUのVRAMに収まるかを、実測のモデルサイズで診断。収録159モデル
- [ローカルLLM導入ウィザード](https://tools.amanatsu.kokonatsu.net/wizard/) — VRAM・用途・OSに合わせて、モデル選びから導入手順（Ollama／llama.cpp）までを4ステップで案内
- [GGUF量子化サイズ計算機](https://tools.amanatsu.kokonatsu.net/gguf/) — パラメータ数と量子化方式から、GGUFファイルのサイズと必要VRAMの目安を概算
- [日本語トークン数カウンタ](https://tools.amanatsu.kokonatsu.net/token/) — 日本語の文章がLLMで何トークンになるかを概算。コンテキストへの収まり具合やAPI料金の目安も表示
- [無料クラウド枠ナビ](https://tools.amanatsu.kokonatsu.net/cloud/) — AWS・Google Cloud・Azure・Oracle Cloud・Cloudflareなど42サービスの永久無料枠を一覧比較
- [IPチェッカー](https://tools.amanatsu.kokonatsu.net/ip/) — 自分のIPアドレスと国・地域・プロバイダを表示し、VPN・Tor・プロキシ・ホスティング経由かどうかを根拠つきで判定
- [WebRTC／DNS漏洩チェック](https://tools.amanatsu.kokonatsu.net/leak/) — VPN接続中に本当のIPアドレスが漏れていないかを、WebRTCとDNSの情報からチェック
- [ブラウザ情報まるわかり](https://tools.amanatsu.kokonatsu.net/browser/) — ブラウザと端末の情報（ユーザーエージェント、OS、画面解像度、言語など）を一覧表示
- [ドメイン調査](https://tools.amanatsu.kokonatsu.net/domain/) — SSL証明書の有効期限、サブドメイン、インデックス状況、登録情報、Spamhaus掲載の有無などをまとめて調査
- [DNSレコードまるわかり](https://tools.amanatsu.kokonatsu.net/dns/) — DNSレコード（A/AAAA/MX/NS/TXT/CAA/SOA）とTTLの一覧、伝播状況の比較、SPF/DMARCの確認
- [SSL証明書の期限リマインダー](https://tools.amanatsu.kokonatsu.net/ssl-reminder/) — SSL証明書の有効期限を調べ、期限前に通知を受け取れるカレンダーファイル（.ics）を生成
- [詐欺URL見分けチェッカー](https://tools.amanatsu.kokonatsu.net/urlcheck/) — 怪しいURLから、ドメインの登録年数や紛らわしい文字など詐欺サイトの見分け材料をまとめて表示
- [GitHubリポジトリ健全性チェッカー](https://tools.amanatsu.kokonatsu.net/ghcheck/) — 公開リポジトリのスター数・最終更新・Issue数などから、メンテナンスの健全性を100点満点の目安スコアで判定
- [CIDR／サブネット計算機](https://tools.amanatsu.kokonatsu.net/cidr/) — IPv4のCIDR表記から、ネットワークアドレス、ブロードキャストアドレス、使用可能なホスト範囲とホスト数を計算
- [ダウンロード時間計算機](https://tools.amanatsu.kokonatsu.net/download-time/) — ファイルサイズと回線速度から、ダウンロードにかかる時間の目安を計算。必要速度の逆算つき
- [動画容量・録画時間計算機](https://tools.amanatsu.kokonatsu.net/video-size/) — ビットレートと録画時間から動画のファイル容量を計算。容量からの録画時間の逆算も可能
- [モバイルバッテリー持ち時間計算機](https://tools.amanatsu.kokonatsu.net/battery/) — バッテリー容量（mAh）と機器の消費電力（W）から、駆動時間や充電回数の目安を計算

### セキュリティ・プライバシー

- [パスワード生成](https://tools.amanatsu.kokonatsu.net/password/) — 暗号学的に安全な乱数でパスワードを生成。長さ・文字種の指定や強さの目安表示つき
- [パスワード漏洩チェック](https://tools.amanatsu.kokonatsu.net/pwned/) — パスワードが過去の情報漏洩で流出していないかを確認。k-anonymity方式でパスワード本体は送信されません
- [個人情報マスキング](https://tools.amanatsu.kokonatsu.net/mask/) — 文章中のメールアドレス・電話番号・カード番号・郵便番号・IPアドレスを検出して隠す。共有前の下処理に
- [写真のExifチェック＆消去](https://tools.amanatsu.kokonatsu.net/exif/) — 写真のExif情報（GPS位置情報・機種・撮影日時）を表示し、メタデータを消去した画像をダウンロード
- [ファイルハッシュチェッカー](https://tools.amanatsu.kokonatsu.net/hash/) — ファイルのSHA-1/SHA-256/SHA-512ハッシュ値をブラウザ内で計算。ダウンロードファイルの照合に

### 開発・テキスト・変換

- [正規表現テスター＆生成](https://tools.amanatsu.kokonatsu.net/regex/) — 正規表現のマッチ確認（ハイライト・グループ・置換プレビュー）と、サンプル文字列からの正規表現の自動生成
- [JSON整形・バリデーター](https://tools.amanatsu.kokonatsu.net/json/) — JSONの整形・圧縮・キーソート。エラー位置を行と列で表示
- [テキスト比較ツール](https://tools.amanatsu.kokonatsu.net/diff/) — 2つの文章を行単位で比較し、追加・削除・変更を色分け表示。単語レベルの強調や統合diffのコピーつき
- [Markdownプレビュー](https://tools.amanatsu.kokonatsu.net/markdown/) — MarkdownをリアルタイムでHTMLプレビューに変換。.md／.htmlでの保存も可能
- [文字数カウンタ](https://tools.amanatsu.kokonatsu.net/textcount/) — 文字数・行数・単語数をカウント。原稿用紙換算や、X・Threads・noteなどの文字数制限チェックつき
- [変換ツールセット](https://tools.amanatsu.kokonatsu.net/convert/) — Base64、URLエンコード、16進数、Unix時間の相互変換をまとめたツール
- [URLパラメータ分解](https://tools.amanatsu.kokonatsu.net/urlparams/) — URLのクエリパラメータを表で分解し、キーと値を編集してURLを再構築
- [カラーコントラスト比チェッカー](https://tools.amanatsu.kokonatsu.net/contrast/) — 文字色と背景色のコントラスト比をWCAG 2.1の基準で計算し、AA／AAAの適合を判定
- [QRコード生成器](https://tools.amanatsu.kokonatsu.net/qr/) — テキストやURLからQRコードを生成し、PNG／SVGでダウンロード。サイズ・誤り訂正レベル・色を選べます
- [画像圧縮・変換](https://tools.amanatsu.kokonatsu.net/image/) — 画像をリサイズしたり、JPEG／WebP／PNGに変換して軽くする

### 生活・健康・日々の計算

- [BMI計算機](https://tools.amanatsu.kokonatsu.net/bmi/) — 身長と体重からBMIを計算し、日本肥満学会の基準で判定。基礎代謝と1日の消費カロリーの目安も表示
- [運動消費カロリー計算機](https://tools.amanatsu.kokonatsu.net/exercise/) — 体重・運動の種類・時間から消費カロリーの目安を計算。32種類の運動に対応し、食品への換算も可能
- [カフェイン量チェッカー](https://tools.amanatsu.kokonatsu.net/caffeine/) — 飲み物から1日のカフェイン摂取量を計算し、目安（400mg）と比較。就寝時に残る量の目安も表示
- [コーヒー分量計算機](https://tools.amanatsu.kokonatsu.net/coffee/) — ハンドドリップ・フレンチプレス・水出し・エスプレッソ・マキネッタの5つの抽出方法から、豆とお湯の分量を計算。できあがりの量からの逆算と豆の量からの計算の両対応。1杯あたりの豆代の目安も表示
- [シャワー時間・水道光熱費計算機](https://tools.amanatsu.kokonatsu.net/shower/) — シャワーの時間・人数・シャワーヘッドの流量から、1回と1か月の水使用量、水道料金、給湯のガス代・電気代の目安を計算。シャワーを1分短くしたときの節約額や節水シャワーヘッドへの交換比較つき
- [飲酒量チェッカー](https://tools.amanatsu.kokonatsu.net/alcohol/) — 純アルコール量と血中アルコール濃度の目安、アルコールが抜けるまでの時間を計算
- [睡眠サイクル計算機](https://tools.amanatsu.kokonatsu.net/sleep/) — 約90分の睡眠サイクルに合った就寝・起床時刻の候補を計算
- [ランニングペース計算機](https://tools.amanatsu.kokonatsu.net/pace/) — 距離とタイムから1kmあたりのペースと速度を計算。目標タイム・ペースからの逆算つき
- [年齢計算機](https://tools.amanatsu.kokonatsu.net/age/) — 生年月日から満年齢・干支・星座・次の誕生日までの日数や、人生の節目を計算
- [日付計算機](https://tools.amanatsu.kokonatsu.net/date/) — 2つの日付の間の日数や、何日後の日付、目標日までの残り日数を計算。和暦の表示つき
- [世界時計・タイムゾーン変換](https://tools.amanatsu.kokonatsu.net/timezone/) — 世界の都市の間で日時を変換。サマータイムは自動で考慮され、業務時間の重なりも表示
- [単位変換ツール](https://tools.amanatsu.kokonatsu.net/unit/) — 長さ・重さ・温度・容量・速度・面積・データ量の変換。尺・坪・畳など日本の単位にも対応
- [燃費・ガソリン代計算機](https://tools.amanatsu.kokonatsu.net/fuel/) — 走行距離・燃費・ガソリン単価からガソリン代を計算。給油量からの実燃費の逆算つき
- [駐車場料金計算機](https://tools.amanatsu.kokonatsu.net/parking/) — 入庫・出庫時刻から時間貸し駐車場の料金の目安を計算。課金単位・24時間最大料金・昼夜の最大料金に対応し、コインパーキング・駅前・商業施設のプリセットつき
- [光熱費シミュレーター](https://tools.amanatsu.kokonatsu.net/utility-cost/) — 世帯人数と季節から電気・ガス・水道の光熱費の月額・年額の目安を計算。総務省「家計調査」2025年の世帯人員別の平均にもとづき、実際の請求額との比較と世帯人数別の早見表つき
- [通勤時間チェッカー](https://tools.amanatsu.kokonatsu.net/commute/) — 片道の通勤時間から、1日・1週間・1年・生涯の通勤時間を計算。時給換算も表示
- [定期券お得チェッカー](https://tools.amanatsu.kokonatsu.net/teiki/) — 定期券と都度払いの交通費を比較し、損益分岐点と月・年間の差額を計算
- [機内持ち込み手荷物チェッカー](https://tools.amanatsu.kokonatsu.net/carry-on/) — キャリーケースの3辺と重さから、JAL・ANA・ピーチなど国内9社の機内持ち込み可否を判定。手荷物＋身の回り品の合計重量で判定し、各社公式ルール（2026年12月4日確認）にもとづく
- [引越し費用シミュレーター](https://tools.amanatsu.kokonatsu.net/moving-cost/) — 世帯人数・移動距離・時期（繁忙期の3〜4月か通常期か）とオプションから引越し費用の目安を計算。世帯人数×移動距離の早見表と安くするコツつき
- [結婚式費用シミュレーター](https://tools.amanatsu.kokonatsu.net/wedding-cost/) — 挙式の形（披露宴あり・挙式のみ・フォトウェディング）とゲスト人数、料理や衣装のランクから結婚式費用の総額と自己負担額の目安を計算。ご祝儀の見込みと援助額の差し引き、人数別の早見表つき
- [レシピ分量スケーラー](https://tools.amanatsu.kokonatsu.net/recipe/) — 元の人数と作りたい人数を入れるだけで、レシピの材料分量を自動で換算
- [電子レンジ加熱時間計算機](https://tools.amanatsu.kokonatsu.net/microwave/) — パッケージの「500Wで3分」などを自分のレンジの出力に換算。よく温める食品の600Wでの目安時間と出力別の早見表つき
- [賞味期限・消費期限チェッカー](https://tools.amanatsu.kokonatsu.net/expiry/) — 賞味期限・消費期限の日付と残り日数を管理。食品別の日持ちの目安つき
- [お祝い金・香典相場チェッカー](https://tools.amanatsu.kokonatsu.net/gift-money/) — 結婚祝い・出産祝い・香典などの金額の相場を、相手との関係から調べる。マナーつき
- [お年玉相場チェッカー](https://tools.amanatsu.kokonatsu.net/otoshidama/) — 相手との関係と年齢から、お年玉の金額の相場とおすすめ金額を調べる
- [読書時間計算機](https://tools.amanatsu.kokonatsu.net/reading/) — ページ数と読む速さから、読了までの日数と読了予定日を計算。目標日から1日分量の逆算も可能
- [プレゼン・スピーチ時間計算機](https://tools.amanatsu.kokonatsu.net/speech/) — 原稿の文字数から読み上げ時間を計算。目標時間からの文字数の逆算や練習タイマーつき
- [ポモドーロタイマー](https://tools.amanatsu.kokonatsu.net/pomodoro/) — 25分集中して5分休む、ポモドーロ・テクニックのタイマー。今日の完了数の記録つき
- [割り勘計算機（傾斜つき）](https://tools.amanatsu.kokonatsu.net/split/) — 合計金額から割り勘を計算。幹事だけ多めに払う傾斜や、丸め・端数の調整に対応
- [郵便料金計算機](https://tools.amanatsu.kokonatsu.net/postage/) — はがき・定形・定形外郵便物の料金をサイズと重さから計算。2024年10月改定の料金に対応
- [宅配便サイズ・料金チェッカー](https://tools.amanatsu.kokonatsu.net/delivery/) — 荷物の縦・横・高さと重さから、クリックポスト・ゆうパケット・ネコポス・レターパック・宅急便コンパクト・宅急便・ゆうパックのうち送れるサービスと料金を判定。送れる中でいちばん安いサービスがわかります。日本郵便・ヤマト運輸の公式料金（2026年10月1日改定）にもとづきます
- [コンビニプリント料金計算機](https://tools.amanatsu.kokonatsu.net/print/) — セブン-イレブン・ファミリーマート・ローソンのマルチコピー機の印刷料金の目安を計算。白黒・カラー・写真・はがきの枚数から3社の合計と料金差、硬貨の内訳を表示
- [ペット飼育費シミュレーター](https://tools.amanatsu.kokonatsu.net/pet-cost/) — ペットを生涯飼うのにかかる飼育費の目安を、種類別の平均寿命と費用から計算
- [ペット年齢換算チェッカー](https://tools.amanatsu.kokonatsu.net/pet-age/) — 犬・猫の年齢を人間の年齢に換算。犬は小型犬・中型犬・大型犬で換算が変わり、誕生日からの計算とライフステージ表示、1歳〜20歳の早見表つき
- [無料トライアル終了リマインダー](https://tools.amanatsu.kokonatsu.net/trial-reminder/) — 無料トライアルの終了日を登録すると、解約し忘れを防ぐ通知カレンダー（.ics）を生成
- [防災備蓄シミュレーター](https://tools.amanatsu.kokonatsu.net/bousai-stock/) — 家族構成と備える日数から、飲料水・食料・簡易トイレ・カセットボンベなどの必要量を計算。東京都「東京備蓄ナビ」の目安にもとづき、3日分と7日分の比較表と備蓄チェックリストつき

---

新しいツールは定期的に追加されています。この一覧は随時更新しますが、最新のツール一覧はサイト本体が正式な情報源です。

🌐 **https://amanatsu.kokonatsu.net/**
