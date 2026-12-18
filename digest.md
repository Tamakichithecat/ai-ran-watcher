# 📡 AI RAN Digest — 2026-12-19

収集日時: 2026-12-19 07:16 JST | 新規記事: 16件
🔴標準化:2　📄論文:3　🏢企業:1　🇯🇵国内:2　📰海外:8

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

🔺 **3GPP RAN #114 reveals the price of consensus**
   6G Futures (Guy Daniels) | https://6gfutures.substack.com/p/3gpp-ran-114-reveals-the-price-of
   • 12/7〜10のTSG RAN#114で6Gマイグレーション議論が決着。Option 1（6Gアンカー＋NRのDC）を簡略形で追加採用、適用はRel-21のみでsplit bearerは除外
   • Option 2や6G-6G DCは不採用。6Gへの既定ルートは引き続きMRSS（Multi-RAT Spectrum Sharing）
   • Rel-21 WIの中身は結論を持ち越し、主要チェックポイントは2027年3月へ（前日版Digestでも既報）

・ **3GPP Highlights Issue 13 (December 2026)**
   3GPP | https://www.3gpp.org/FTP/Inbox/Marcoms/Bosshard/3GPP_Highlights_Issue_13_Hi-Res_PrintV2.pdf
   • 3GPP公式ニュースレター12月号。Rel-20 5G-AdvancedはStage-3凍結2027年3月、ASN.1凍結2027年6月。6G WIはRAN#115（2027年3月）で承認予定
   • Rel-21（6G初版）はStage-3凍結2028年12月（TSGs#122）、ASN.1凍結2029年3月の単一ドロップ
   • Rel-20のAI/MLは2-sided CSI圧縮・モビリティ測定予測・NG-RAN最適化が柱。MRSSではNR/6G間の下り制御チャネル資源共用で合意

## 📄 論文・技術文書（IEEE Xplore等）

・ **PULSE: Memory Contention-Aware Resource Orchestration for Video Analytics on a Shared AI-RAN GPU**
   著者😎：Donghyeon Kim, Dongho Ham, Jeongho Kwak
   arXiv | https://arxiv.org/abs/2612.23636
   • 12/15投稿。L1処理とAI推論を同一GPUに同居させるAI-RANで、GPU計算資源を分離してもメモリ帯域の競合でL1の遅延要件が崩れる問題を指摘
   • 映像解析（VA）のAI設定が上りトラフィック量とGPU干渉の両方を左右する点に着目し、両者を考慮した資源オーケストレーション手法PULSEを提案
   • DGX SparkベースのAI-RANテストベッドと市販スマートフォン7台で実装評価

・ **StruJEPA for Elastic AI-RAN Inference: Structure-Masked Predictive Learning and Budget-Aware Deployment**
   著者😎：Kuiyuan Ding, Caili Guo, Yang Yang, Jiangbo Dong, Dong Wei, Meng Zhang
   arXiv | https://arxiv.org/abs/2612.27688
   • 12/18公開（cross-list）。RAN内AI推論は計算予算の変動と厳しい遅延制約に同時に適応する必要がある、という課題設定
   • JEPA系の構造マスク型予測学習でモデルを事前学習し、利用可能な計算予算に応じてモデル規模を伸縮させる「エラスティック推論」を提案
   • GPU/CPUをRANとAIで共有するAI-RAN環境での予算考慮型デプロイを想定

・ **Nosy Neighbors: Real-Time Cross-Operator SRS Acquisition with O-RAN dApps**
   著者😎：Alberto Ceresoli, Marco Mezzavilla, Ilario Filippini, Antonio Capone
   arXiv | https://arxiv.org/abs/2612.27047
   • 12/16投稿。事業者間周波数共用で他社UE方向にヌルを形成するため、未改造UEの上りSRSを無線で取得する手法を提案
   • ブローカーxAppがSRS設定とTAのみを中継し、各gNBのリアルタイムdAppが他社SRSを受信して空間共分散を推定
   • 2事業者・商用端末のOCUDUテストベッドで、CPU数%の負荷で全SRS機会に追従できることを実証（前日版Digestでも既報）

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **SoftBank Corp. Unveils "AI INNOVENDOR" Brand Concept for Global Expansion**
   企業名🏢：ソフトバンク
   SoftBank | https://www.softbank.jp/en/corp/news/press/sbkk/2026/20261215_02
   • 12/15発表。自社でAIインフラを構築・運用する「Innovator」と、技術を他社へ提供する「Vendor」を掛け合わせた新ブランドコンセプト
   • 外販対象はAI-RAN製品「AITRAS」、通信特化基盤モデル「LTM」、「Infrinia AI Cloud OS」、HAPS等のNTN・6G技術など
   • MWC27 Barcelona（2027/3/1〜4）で宮川CEOが基調講演予定。提供時期・価格は未公表

## 🇯🇵 日本語メディア

🔺 **「AI-RANとエッジ処理でロボット2倍速」など5本**
   メディア名📰：日経クロステック
   日経クロステック | https://xtech.nikkei.com/atcl/nxt/column/18/02928/121200127/
   • 11/30〜12/6に移動通信関連企業が発表したニュース5本をまとめた週次コラム
   • 目玉はNokia・NVIDIA・T-MobileによるLAのスタジアムでの実証。AI-RAN上で推論を処理し、ロボットの応答がクラウド処理比で約2倍速に
   • ほかに音声AIの使い勝手分析や、その土台となる5G SAの利用状況などを世界各国から紹介

🔺 **エリクソンのAI RAN稼働数が6万サイト超に、下り速度は最大25%向上**
   メディア名📰：BUSINESS NETWORK
   BUSINESS NETWORK | https://businessnetwork.jp/article/39033/
   • 12/14掲載。Ericssonは12/11、自社シリコン搭載のAI RAN機能が北米・欧州・アジア・中東の顧客商用網6万サイト超で稼働中と発表（仁川「6G Vision Fest 2026」で公表）
   • 既存RAN設備へのソフトウェア有効化のみで導入でき、追加ハードウェア投資は不要。同社Massive MIMOサイトの90%超がAI対応
   • 効果は下りスループット最大25%、周波数利用効率最大15%向上

## 📰 業界・一般メディア（英語）

🔺 **vRAN has its moment as Samsung pushes CPU economics with Verizon, KDDI**
   メディア名📰：RCR Wireless
   RCR Wireless | https://rcrwireless.com/20261217/network-infrastructure/vran-has-its-moment-as-samsung-pushes-cpu-economics-with-verizon-kddi
   • 12/17掲載。VerizonではSamsung vRANがHPE ProLiant Gen12（Intel Xeon 6、72コア）で商用化。旧世代比セル容量約2.5倍で、サイト当たりサーバー2台→1台に集約、1台で最大9台のMassive MIMO RUを収容する構成も
   • KDDI向けXDU100はXeon 6搭載の耐候型アプライアンスで2027年から屋外展開。初期フェーズで上り50%・下り30%のスループット向上を見込む
   • GPUは高密度都市部など採算が合う場所に限定し、CPU内蔵AMXで推論を担う「CPUファースト」のAI-RAN路線

🔺 **Ericsson says AI RAN is live at more than 60,000 commercial sites**
   メディア名📰：RCR Wireless
   RCR Wireless | https://rcrwireless.com/20261214/ai/ericsson-ai-ran-commercial-sites
   • 12/14掲載。Ericssonの「AI in RAN」ソフトが4地域の商用網6万サイト超で稼働、既存5G設備へのソフト追加のみで導入
   • 各事業者がスループットと周波数利用効率の改善を報告。T-Mobileの大規模試験ではルールベース比で周波数利用効率約10%、下りスループット最大15%向上
   • 6万サイトの事業者別内訳は非開示

🔺 **AT&T brings Nokia back in cozy open RAN with Ericsson**
   メディア名📰：Light Reading
   Light Reading | https://www.lightreading.com/open-ran/at-t-brings-nokia-back-in-cozy-open-ran-with-ericsson
   • AT&TがEchoStarから取得した600MHz帯向けの新無線機で、Nokiaを新たなOpen RANサプライヤーに追加。Ericssonのベースバンド上で動作する構成
   • AT&Tの無線トラフィックの70%が「open-capable」プラットフォーム上で稼働
   • 実質的にはEricsson主導の網にNokiaが組み込まれる形で、「真のマルチベンダーOpen RANか」との見方も

🔺 **T-Mobile Advances AI-RAN Deployment on Commercial Network with Nokia and NVIDIA**
   メディア名📰：Telecom Review Americas
   Telecom Review Americas | https://www.telecomreviewamericas.com/articles/telecom-operators/t-mobile-advances-ai-ran-deployment-on-commercial-network-with-nokia-and-nvidia/
   • 12/17掲載。T-MobileがNokia・NVIDIAと組み、商用網の限定的なセルサイトでAI-RAN上に一般ユーザーのライブトラフィックを流し始めた（NVIDIA Aerial RAN Computer使用）
   • 性能・運用効率・スケール時の経済性を実環境で評価する段階。サイト数・周波数帯は非開示
   • 2024年にNVIDIA・Nokia・Ericssonと設立したAI-RAN Innovation Centerの延長線上の取り組み（前日版Digestでも既報）

・ **2026 – the year in review**
   メディア名📰：RCR Wireless
   RCR Wireless | https://rcrtech.com/rcrwirelessnews/2026-the-year-in-review/
   • 12/18掲載（James Blackman）。2026年のAI-RANはNVIDIA・Nokia主導で話題を席巻したが、GPU前提の3形態がある「進行中の技術」と総括
   • Optusはリンクアダプテーション等で商用網効果を主張する一方、SK Telecomはマルチベンダー網での拡張が課題と指摘。OrangeやVodafoneThreeもNokia AI-RANを試験
   • EricssonはカスタムASIC路線を堅持、SamsungはVerizonへvRAN、KDDIへハイブリッド版を展開

・ **Can AT&T's Open RAN Milestone Boost Its Wireless Network Performance? - Nasdaq**
   メディア名📰：Nasdaq（Zacks配信）
   Nasdaq | https://news.google.com/rss/articles/CBMinwFBVV95cUxPcC1xb0p2QW1QVVg2SkQyYXRHYWFMcFFfM0l3X0lUaDRxd1dsODFMRHo1MXNGRlZ4NEpUdGF6MzlSaDFybmM1WUdGdDBYbWQwTGY5XzN0M21lX0V2c0Nmb3FzdkFZNEhCSDdBemRZcFRQTmlFb2VLelh4VEFfNFpSMlQ3ZldzZWJtNlU5cm95eEhManFmeWw4UlVYTmJpZ00?oc=5
   • AT&Tのトラフィック70%が「open-capable」基盤へ移行したOpen RANの節目を、投資家向けに解説する記事
   • 600MHz帯でEricssonに加えNokiaの無線機を採用し、マルチベンダー化による調達柔軟性とコスト効率を強調
   • 無線網性能向上への寄与と、Verizon・T-Mobileとの競争上の位置づけを論点とする

・ **Can AT&T's Open RAN Milestone Boost Its Wireless Network Performance? - Yahoo Finance Singapore**
   メディア名📰：Yahoo Finance Singapore（Zacks配信）
   Yahoo Finance | https://news.google.com/rss/articles/CBMiggFBVV95cUxNOWd6Z0ltLVhSUGIyOEtKalc2QjZ4Q2hYUE5ROUdfdmZ0Zm03VEwtTEJNSXozZm0xdTBDTEJRcnJpVDVVdU1IUy1CRTlabXo1SWxZWHNMdjlqQjZqaGc2bjdhX3Nna05lbi01M1NWT1k2dVRSZmhfeXNmNUh4ZmdnWWx3?oc=5
   • 上記Nasdaq掲載記事と同一内容の転載（Zacks系配信）
   • AT&TのOpen RAN移行（トラフィック70%）とNokia再参入を受け、無線網性能・競争力への影響を投資家目線で論評

・ **Samsung's XDU100 Wins KDDI: AI-RAN Rollout From 2027 - shattered.io**
   メディア名📰：shattered.io
   shattered.io | https://news.google.com/rss/articles/CBMikwFBVV95cUxQM055QzJzMm1QMndSVkE3TGZybHIxTnRHXzloVTZubkh5Wi11a1g2UkZyZDB3Sk9YRUtZanFVRmgyM1hzRFdLaDhaNFdGV2pZcHBITDBuTndOeHBpVU1iOWlkWmRjcE5kbHNuc3hCMmVfZV92S0ZPOTN3WWxCZWZKRGgwMV9EWjNrLWo5SUd3OGV0ZjA?oc=5
   • KDDIがSamsungの屋外型ベースバンド「XDU100」（Intel Xeon 6 SoC搭載）を世界初採用し、O-RAN準拠のAI-RANとして2027年から全国展開する件の解説
   • 外付けアクセラレータなしでCPU内蔵のAVX-512/AMXによりAI無線処理を行い、空調不要の省電力筐体を実現
   • SamsungはvRAN・vCore・Massive MIMO RUまでE2Eで提供
