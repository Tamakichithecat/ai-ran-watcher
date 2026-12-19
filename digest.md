# 📡 AI RAN Digest — 2026-12-20

収集日時: 2026-12-20 07:16 JST | 新規記事: 7件
🔴標準化:1　📄論文:1　🏢企業:1　🇯🇵国内:1　📰海外:3

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

🔺 **3GPP SA #114 agrees a way forward for the 6G core**
   6G Futures (Guy Daniels) | https://6gfutures.substack.com/p/3gpp-sa-114-agrees-a-way-forward
   • 12/16掲載。12/8〜11のTSG SA#114（ボストン）で、SA2が11月期限までに一本化できなかった6Gコアアーキテクチャについて、議長提案の「way forward」が修正のうえ承認された
   • 「6GコアはAIなしでも動作すること」を前提とし、AIのオプション利用可否の判断は2027年3月のSA#115へ持ち越し
   • ユーザーインテント処理は単一機能に集約。4G→6G移行時のIPアドレス維持も決定。xAMF/xUPFを6G RANからのC/U-plane入口とする暫定合意も、根本部分の相違は残りRel-21の2027年3月日程には黄信号

## 📄 論文・技術文書（IEEE Xplore等）

・ **Digital Twin for 5G AI-RAN: Sim-to-Real Gap Measurement and Optimization**
   著者😎：Peihao Yan, Ruxin Lin, Qijun Wang, Huacheng Zeng
   arXiv | https://arxiv.org/abs/2612.22701
   • 12/14投稿、IEEE INFOCOM 2027採録。実運用5G O-RANとそのデジタルツイン（NVIDIA AODT）間のsim-to-realギャップを、電波伝搬からアプリ性能まで層別に体系的に測定した初の研究と主張
   • 静止・移動UEの両シナリオで実測し、ツインの校正（最適化）手法を提案
   • 校正済みツインで学習したスライシング方策をファインチューニングなしで実網へ移植し、eMBB満足率89.1%、mMTC成功率95.3%、URLLC遅延違反率3.1%を達成

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **Samsung and KDDI Deepen Strategic Partnership To Advance AI-Driven Network Evolution**
   企業名🏢：Samsung Electronics / KDDI
   Samsung Newsroom | https://news.samsung.com/global/samsung-and-kddi-deepen-strategic-partnership-to-advance-ai-driven-network-evolution
   • 12/16発表の公式リリース。KDDIのAIネイティブOpen RANの国内展開をSamsungが支援する新たな5年間の戦略契約（関連報道は前日版Digestでも既報）
   • Intel Xeon 6 SoC搭載の新ベースバンド「XDU100」を屋外向けに2027年から商用導入。KDDIがXDUの初採用事業者
   • チャネル分類器・リンクアダプテーション・チャネル推定・MU-MIMOスケジューラ等のAI RAN機能で、初期フェーズに上り最大50%・下り30%のスループット向上を見込む

## 🇯🇵 日本語メディア

・ **楽天シンフォニー、ベトナム国有通信グループとオープンRAN試験や経済圏構築で協業へ**
   メディア名📰：ケータイ Watch
   ケータイ Watch | https://k-tai.watch.impress.co.jp/docs/news/2165061.html
   • 楽天シンフォニーが12/15、ベトナム郵便電気通信グループ（VNPT）と通信事業変革に向けた協業の覚書（MoU）を締結
   • オープンRANの試験導入に加え、クラウド、AIを活用したOSS、デジタル経済圏の構築などで協力
   • 楽天のOpen RAN・クラウドネイティブ運用ノウハウを東南アジアの国営事業者へ展開する動き

## 📰 業界・一般メディア（英語）

・ **Opinion: AI-RAN must prove itself in 2027**
   メディア名📰：Fierce Network
   Fierce Wireless | https://www.fierce-network.com/wireless/opinion-ai-ran-must-prove-itself-2027
   • 12/18掲載、GSMA IntelligenceのPeter Jarich氏による論説。商用網の一部にでもAI-RANを導入済みの事業者は2割未満で、試験は多いが商用の勢いは限定的
   • 事業者の優先度は自律運用（82%）・省エネ（51%）が上位で、RANをAI計算資源として収益化する用途は20%。まずOPEX削減が最初の商用実証になると指摘
   • 最大の障壁は製品成熟度不足（62%）。6G計画前にスループット・コスト・信頼性・電力効率で既存方式と同等以上を示す必要があり、RANとAI双方の人材育成や社内の責任部署の明確化も課題

・ **Can AT&T's Open RAN Milestone Boost Its Wireless Network Performance? - The Globe and Mail**
   メディア名📰：The Globe and Mail（Zacks配信）
   The Globe and Mail | https://news.google.com/rss/articles/CBMi5gFBVV95cUxOYXVCdjlELW02ckpXTTdUSFhiV2VneDFySXFLUGJmYVBJQ1JmT1VTQTB6UWR6aWYzZVVnM2NlQjBPYUZISldCLUt3ZE1VSlZKU2ZjM1VkYTcyZXgzR3BlUVJNNzVTVmQ1TFpaTnZfUklBdzR4M2VncVdhUXU5LU41LTFJRzZRcC15M0RMVnc1eDltVlJFQmhtRWt6eWU1X0h3VWRnUFgzRkt0RzJGRXJ5Qm5Fajh0NTZmcExFbkIyYlNQd0pOVWZKRGFuVTRTaWY2aElHVmRJRU9BbnpRVmY5bTZXcEZ3dw?oc=5
   • AT&Tの無線トラフィック70%がOpen RAN対応基盤へ移行した節目を投資家向けに解説（同一Zacks記事の別転載は前日版Digestで既報）
   • EricssonとAI活用のRAN自動化アプリ（rApp等）を展開し、網性能とスループット改善を図る
   • Open RAN・Cloud RAN・自動化をAIアプリや6Gへの布石と位置づけ、Verizon・T-Mobileとの競争を論点とする

・ **The week in AI-native telco (5-11 Dec 2026)**
   メディア名📰：TelecomTV
   TelecomTV | https://www.telecomtv.com/content/ai/the-week-in-ai-native-telco-5-11-dec-2026-56872/
   • 12/14掲載の週次まとめ。仁川の「6G Vision Fest 2026」を中心に、KT・SK Telecom・LG U+・Samsungなど韓国勢の動きが目立った週
   • SK Telecomの商用5G網の一部を仮想再現したデジタルツインで、AIネイティブ無線網の開発・試験を支援する取り組みを紹介
   • LG U+のCEOは6G時代のクリティカル通信確保に自律ネットワークが不可欠と講演
