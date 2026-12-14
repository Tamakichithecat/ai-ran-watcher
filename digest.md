# 📡 AI RAN Digest — 2026-12-15

収集日時: 2026-12-15 07:20 JST | 新規記事: 8件
🔴標準化:1　📄論文:2　🏢企業:2　🇯🇵国内:1　📰海外:2

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

🔺 **3GPP RAN #114 reveals the price of consensus**
   6G Futures | https://6gfutures.substack.com/p/3gpp-ran-114-reveals-the-price-of
   • 12/7〜10のRAN#114（Boston）で、3回目の審議にして5G→6G移行の追加オプションとしてOption 1（6G-anchored DC with NR）を「簡略化した形」で採択。Rel-21限定、split bearerなし
   • Option 2および5G型の6G-6G DCは不採用。MRSS（Multi-RAT Spectrum Sharing）が引き続き6G移行の標準ルートで、Option 1は後続リリースで拡張しない過渡的扱い
   • Rel-21の6G WIはまだ未作成。SA2からのLSで6Gコアアーキテクチャも未決定とされ、一部のセキュリティ・インタフェース関連判断は2027年3月会合へ持ち越し

## 📄 論文・技術文書（IEEE Xplore等）

🔺 **Benchmarking the Maturity of Large Language Models for O-RAN: Knowledge, Network-State Interpretation, and Intent-Driven Control with Simulator-Verified Scoring**
   著者😎：Adhyadesh Dahal, Awiskar Pokhrel
   arXiv | https://arxiv.org/abs/2612.12787
   • 12/8投稿。O-RAN向けLLMの成熟度を3段階（知識／網状態の解釈／インテント制御）で評価するベンチマークを提案。ns-3・5G-LENAのシミュレーションで制御提案を検証
   • ローカルモデル最良値は知識76.4%（ORANBench）、網状態解釈48.3%（KPI決定木は98.8%）、インテント達成40.0%
   • 知識はあっても運用判断の信頼性には大きな隔たりがあると指摘。xApp/rAppへのLLM適用時の検証の必要性を示す

・ **Advanced AI Service Provisioning in O-RAN through LLM Engine Integration（v3）**
   著者😎：Seyed Bagher Hashemi Natanzi, Pranshav Gajjar, Bo Tang, Vijay K. Shah
   arXiv | https://arxiv.org/abs/2605.23809
   • 12/10に改訂版v3公開。Non-RT RICのLLMオーケストレータがオペレータのインテントを検証済みタスク仕様に変換し、AutoMLエンジンがxApp用分類器を学習する「Dual-Brain」構成
   • O-RAN 5G SAテストベンチで、インテントから輻輳予測xApp稼働まで26分（人手介入1回）
   • 輻輳時のセルエッジUEの95%ile RTTを280msから15msに短縮（リアクティブ方式は37ms）

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **Ericsson AI RAN: live and delivering tangible benefits in multiple regions**
   企業名🏢：Ericsson
   Ericsson | https://www.ericsson.com/en/press-releases/2026/12/ericsson-ai-ran-live-and-delivering-tangible-benefits-in-multiple-regions
   • 12/11、韓国の6G Vision Fest 2026で発表。AI in RANが北米・欧州・アジア・中東の商用網で6万サイト超で稼働、Massive MIMOサイトの90%超が「AI-ready」
   • 下りスループット最大25%、周波数利用効率最大15%向上、AIビームフォーミングで高トラフィックユーザー最大2倍など（いずれも「最大値」のベンダー公表値）
   • Ericsson Silicon（EMCA）と無線機内蔵のNNアクセラレータで推論し、追加消費電力はほぼゼロと主張。GPU型と異なる既設HWのソフト有効化路線

🔺 **Samsung Advances AI RAN in Korea on the Road to 6G**
   企業名🏢：Samsung Electronics
   Samsung | https://www.samsung.com/global/business/networks/insights/press-release/1209-samsung-advances-ai-ran-in-korea-on-the-road-to-6g/
   • 12/9発表。韓国MSIT「Hyper AI Network」事業で、KT（HD現代三湖造船所）とSKT（SK仁川石油化学）にNIS（Network in a Server）とMassive MIMOを導入し、11月にロボットとのE2E統合を完了
   • 造船所では四足ロボットが二重底内の溶接を実施、石化プラントでは巡回ロボットがHD映像を伝送し火災・安全違反を検知
   • 定量的な性能値は非開示。KTは2027年にロボット試験拡大、SKTは産業安全監視システムの検証へ

## 🇯🇵 日本語メディア

・ **ロボットの通信は「上り」が7割に ソフトバンクが描く「フィジカルAI」時代の通信戦略、AI-RANは年度内に商用化へ**
   メディア名📰：ロボスタ
   ロボスタ | https://robotstart.info/article/2026/12/10/382720.html
   • 12/8のソフトバンク説明会。スマホは下り9割だが、ロボティクスは上り7割・下り3割と例示。網全体の上り比率は2025年度11%→2030年度20%→2040年度30%を見込む
   • Uplink CAとUplink Tx Switchingの導入で、関東近郊の上りスループットが平均約71%向上
   • AI-RAN「AITRAS」は2026年度中に商用化予定、ノキアとのフィールドトライアルは2027年。エリクソンAI in RANで周波数利用効率最大約25%向上

## 📰 業界・一般メディア（英語）

・ **The week in telecoms: AI RAN takes shape ahead of 6G spectrum decisions**
   メディア名📰：Telecompaper
   Telecompaper | https://news.google.com/rss/articles/CBMiuwFBVV95cUxNaXZ5NTFHR3AyRDdfLWpwSTFnSi1HdlpDVlZSdHJOeGRQYzFMNm1sU2UydWdjVzZtSlp3UFJ2ZFR3VHFlRGRVVl8yeDFJTTVJa0N1Tmt0OEp4OS03Z2ZrbmhnWXJ3bmM4Mnp5UmxoeHpQLW5rbHVsc3BDaFdBUG0wZVJIRVhZaWV6MUxaZmY2VTR1NDNoTmFKNXNhUnNyVFVVMVBDTElWU0UxUGdROG8yc2Q0UGhyaGtZSE44?oc=5
   • 12/13掲載の週次まとめ。AIを無線アクセス網へ組み込む動きが先週加速したと総括（Ericssonの6万サイト稼働、Samsungの韓国実証等が該当週）
   • WRC-27に向けた6G周波数の準備動向も併せて紹介
   • 本文は会員限定のため詳細未確認。仏TV局の再統合やノルウェー携帯事業者の統合計画の後退なども扱う

・ **Intelligent RAN: the coming shift**
   メディア名📰：The Mobile Network
   The Mobile Network | https://the-mobile-network.com/2026/12/intelligent-ran-the-coming-shift/
   • 12/10、Keith Dyer氏による「Intelligent RAN Unpacked」シリーズ導入記事。ルールベースのSONから、RIC・SMO上のrApp/xAppによるプログラマブルなRANへの移行を整理
   • Verizonが11月にEricsson Intelligent Controller（EIC）の全国展開を発表し、自律最適化rAppで下り8.9%・上り8%のスループット改善を報告
   • 協調エージェント配下でR1経由で動くエージェント型rApp、DU/CU内でms級判断を担うdApps（NokiaのE3インタフェース）、AI-RANの位置付けを解説
