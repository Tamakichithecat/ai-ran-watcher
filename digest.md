# 📡 AI RAN Digest — 2026-12-12

収集日時: 2026-12-12 16:10 JST | 新規記事: 18件
🔴標準化:2　📄論文:0　🏢企業:7　🇯🇵国内:3　📰海外:6

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

・ **3GPP SA#114 Boston Preview: 6G Core Deadlock, Network Operator Pushback**
   IEEE ComSoc Technology Blog | https://techblog.comsoc.org/2026/12/05/3gpp-sa114-boston-preview-6g-core-deadlock-network-operator-pushback/
   • 12/7〜11にBostonでSA#114/RAN#114/CT#114が開催。SA2は6Gシステムアーキテクチャで合意できずプレナリへ持ち越し
   • 17オペレータ＋Nokiaは、基本接続手順（essential connectivity）をAIに依存させない方針を要求
   • SA議長案（SP-261247）は「Intent機能は1つ、標準化AIエージェントは基本接続に入れない」という妥協案

・ **Before Boston: 6G migration and architecture decisions land on RAN#114 and SA#114**
   3GPP Explorer | https://3gpp-explorer.com/articles/weekly-2026-w49/
   • RAN#114では、MRSS（Multi-RAT Spectrum Sharing）に加えて5G-6G間のDC（Dual Connectivity）等の移行オプションを追加するかを決定予定
   • Samsung・Qualcomm・NTT DOCOMO等14社連合は6Gアンカー型DC（Option 1）を支持、Nokia・EricssonはDC系全案に反対
   • 結果報道は本稿執筆時点で未確認。次回Digestで要フォロー

## 📄 論文・技術文書（IEEE Xplore等）

（過去7日以内に公開が確認できた新規論文はなし）

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **Nokia, SK Telecom & NVIDIA Advance AI-RAN and 6G Development Through Network Digital Twin Collaboration**
   企業名🏢：Nokia / SK Telecom / NVIDIA
   The Fast Mode | https://news.google.com/rss/articles/CBMi6wFBVV95cUxQYjV0RnNLWFFGb2FzYWNzcW5Qam1IbG41YXhLWkMwWjJST2VDdWZ1cFIzSnZSZkEtMkw4UnZYeVNpbDRfS01hVVVVNTdTY0ExNjE5LUo5MGo0am1Bc0dGWThfWkxxSjNpOWhiZTg4M0tPVkJlOWE5NWdqY3dJRk0xVjJjRmQ1MFA3TUdIRmdtSXV6cy1FTmYxdjhqblhGWlpPNDE1TkFnUzZKQVdaYkNmRW1iVXBURTBDQzB0R29WcFZhQzhWdG1pRzc1MS1DY2RXQU9iTXdDVW5XZWhvS0VvUVBTaXM3ay1kbzVN?oc=5
   • NokiaのRAN Digital Twin（NVIDIA Aerial Omniverse Digital Twin基盤）でSKTの商用5G網の一部を仮想空間に再現
   • レイトレーシングによる伝搬模擬で、実測RSRPとの平均一致精度92%を達成
   • 新機能やAI-RAN機能を実網投入前に仮想検証し、現地試験の負担を軽減。6G Vision Fest 2026（仁川）で展示

🔺 **Nokia, SK Telecom, NVIDIA Advance AI-RAN Through Network Digital Twins**
   企業名🏢：Nokia / SK Telecom / NVIDIA
   Telecom Review Asia | https://news.google.com/rss/articles/CBMiygFBVV95cUxOeEd2OWNjUVBHbmNKbXFtd2tkWEVJcldjRG9qZHVvaU9XeHRObk00THRCOFZvZ0trLTAyN1FRdG1MdnRxTXNlekNmRFQ3TDBjWE5UOUdIRTlwUEM1aVF5MFBlN0p3RUo3VWh0ZFpiNkl4VHpJYk9oUTctemFNcFFha2UxN0F0R1lhUDdhNjBDdnBXRDJlRmV6c0xRQ3ByOEJaYk1OakZWZHVKaV9rdTJUeVBaaXFQN000dWY2dFVMSm9wMkYyZU9XUllR?oc=5
   • 上記と同一発表（12/9）のアジア向け報道
   • Digital TwinはAI-RANプラットフォームの補完として、AIモデルの学習・試験・最適化環境を提供
   • Nokiaは2026年2月にRAN Digital Twinを製品化済みで、分散インテリジェンス網の商用化を推進

🔺 **Samsung advances AI RAN on the road to 6G**
   企業名🏢：Samsung
   Computer Weekly | https://news.google.com/rss/articles/CBMikAFBVV95cUxPYkRweXMyLXUtMEttU0hwZVVWdlFHNGhTTjgwWmNUUVlRZTNMbDRzdVIwaG4zbmk3Mk5qalZOaWR2RUQ3WFUyRHBHbHF1dDNiV0dLOWNDbHd6N1ptVUxHMGJvUGxQQ1BEYlpYU19sWVAtWWgxQjM2Z0VteFhGZ0xVM3dIZ1hhbm40anFxUkRGVlY?oc=5
   • SamsungがKT・SKTとの韓国AI RANプロジェクトで、キックオフから現地展開・検証段階へ移行
   • 造船所・石油化学プラント等の5G SAプライベート網でPhysical AIを実運用
   • 韓国MSIT「Hyper AI Network」施策の一環で、Samsungは両案件の唯一のベンダー

🔺 **Samsung Advances AI RAN in Korea on the Road to 6G**
   企業名🏢：Samsung Electronics
   Samsung Networks（公式PR） | https://www.samsung.com/global/business/networks/insights/press-release/1209-samsung-advances-ai-ran-in-korea-on-the-road-to-6g/
   • 12/9の公式発表。プログラマブルAI RANで産業現場の業務効率と安全性向上を実証
   • Intel（大規模商用vRAN）・AMDとの実績を背景に、AIネイティブ6Gへの移行パスを提示
   • 6G Vision Fest 2026（12/8〜11、仁川）でAI RAN・6G技術を展示

🔺 **Ericsson AI RAN: live and delivering tangible benefits in multiple regions**
   企業名🏢：Ericsson
   TradingView | https://news.google.com/rss/articles/CBMizwFBVV95cUxNdmZkYWZ5YmRLa1Y1YWJoZlhrcXNIRGx3bnlMeExaRFQwblg5a2taQ2Myd3JsUWYzNTlTc3JBSklVU2xtV3c1R3hFeC1wWkMyT0lxelRRSzdaVG5WR0FZZWZ2Ul9VWTB4dDYxYkZCWkhFTWtRUzBvSW9DLXhaNHQ0Tnh1VlkzOWtudkxuZUxSZUVkVmMyYjJ2cktjRTZiUXRVeVBhYl91dmc2U2ZSSVpiQ3haZWE1SHV5bU91bk13QThyaENsRGtWb3Zva1RGT2s?oc=5
   • Ericsson「AI in RAN」が複数地域の商用網で稼働中と発表
   • AIネイティブ・リンクアダプテーション、AIビームフォーミング等を既存ハード上のソフト更新で提供
   • 欧州ではOrange Spainで下りスループット20%超、Bouygues Telecomで平均+13%の改善が報告済み

・ **Ericsson Says AI RAN Is Live at More Than 60,000 Sites**
   企業名🏢：Ericsson
   StockTitan | https://news.google.com/rss/articles/CBMivAFBVV95cUxQNVBWX0I2aGdlVkZzQldfb2lPRy1uUVVSckRtTVpld3I2eXVMa04xeEMtYTNuR2tiM0E4Y0RpN3Q2VFNla1FYYVpiMzRSTXhVMkt6MXdJSjNfRS1odVlubDdGR0NtTzFCYmZuTjR0dGppaXUwZXlGNDNjVU9CRHNydTltbWxpbk9JcFZ2QWtzZXBQak1KQzZTb0YzMDk5M1BwNGRmUDYydHp1bDJtRjlkeDVKVVZMTDJrMjRJaQ?oc=5
   • EricssonのAI RAN稼働ノードは約6万サイトに到達（CTO Erik Ekudden氏の発言ベース）
   • 初期AIモデルで既存ハード上20〜25%の改善との説明。リンクアダプテーションでは約10%との報道も
   • 無線機内蔵のEricsson SiliconでのAI推論がGPU型AI-RANとの差別化ポイント

🔺 **Ari KynäslahtiがソフトバンクのPrincipal Fellowに就任**
   企業名🏢：ソフトバンク
   SoftBank 先端技術研究所 | https://www.softbank.jp/corp/technology/research/topics/244/
   • 元Nokiaで、AI-RAN Allianceの理事を務めたAri Kynäslahti氏が12/1付でPrincipal Fellowに就任
   • ソフトバンクのAI-RANアンバサダーとして、AI-RANおよび6G関連技術の開発を推進
   • 業界横断のエコシステム構築を担い、AITRASのグローバル展開を後押しする布陣

## 🇯🇵 日本語メディア

・ **ソフトバンク、AIで1日80万カ所の通信品質を分析　5G SAの人口カバー率は90%に**
   メディア名📰：マイナビニュース TECH+
   マイナビニュース | https://news.mynavi.jp/techplus/article/20261209-5519746/
   • AI-RAN「AITRAS」は2026年度中に商用化予定。AITRAS上でNokia「anyRAN」を動かすフィールドトライアルを2027年に実施
   • Ericsson「AI in RAN」の商用評価で、周波数利用効率最大約25%、下りユーザースループット最大約50%向上
   • 通信特化AI「LTM」を使うAIエージェントで、品質劣化箇所の分析が1日約10カ所→約80万カ所に

・ **ロボットの通信は「上り」が7割に ソフトバンクが描く「フィジカルAI」時代の通信戦略、AI-RANは年度内に商用化へ**
   メディア名📰：ロボスタ
   ロボスタ | https://robotstart.info/article/2026/12/10/382720.html
   • スマホは下りが9割だが、ロボティクスでは上りが7割を占めるとの数値例を提示
   • 上りリンク性能の強化と、通信網とAI計算基盤を融合するAI-RANの開発を加速
   • デジタルツインによる障害自動復旧や予兆検知による迂回など予防保全も開始。2027年を「AI時代のネットワーク」と位置付け

・ **AI利用に対応した法人向け通信サービス、NTTドコモビジネスとKDDIが強化**
   メディア名📰：DIGITAL X（デジタルクロス）
   Impress DIGITAL X | https://dcross.impress.co.jp/docs/news/004966.html
   • 生成AI利用増を見据え、NTTドコモビジネスとKDDIが法人向け通信サービスを強化
   • KDDI系の取り組みとして、モバイル網直結のMECサーバとGPUaaSを組み合わせた「ソブリンAI環境」を2026年12月から提供予定
   • 機密データを国内で管理しつつAI処理できる点が特徴で、エッジ側のAI計算資源活用という点でAI-RANと親和性が高い

## 📰 業界・一般メディア（英語）

🔺 **Verizon debuts Intel's Granite Rapids for 5G with Samsung**
   メディア名📰：Light Reading
   Light Reading | https://www.lightreading.com/semiconductors/verizon-debuts-intel-s-granite-rapids-for-5g-with-samsung
   • VerizonがSamsung vRANをIntel Xeon 6 SoC（Granite Rapids-D）上で商用稼働、米国競合に先行
   • 汎用CPUベースのvRANでAI処理も取り込むアプローチで、GPU型AI-RANとは異なる路線
   • ベースバンド処理のソフトウェア化が進み、AI-native RANへの移行基盤となる

🔺 **Verizon and Samsung light up next-generation vRAN**
   メディア名📰：Fierce Network
   Fierce Wireless | https://www.fierce-network.com/wireless/verizon-and-samsung-light-next-generation-vran
   • Granite Rapids搭載の商用vRANサイトを開局
   • 従来比でセル容量2.5倍をうたう
   • 消費電力・設置面積の削減効果も期待され、vRAN普及の追い風に

・ **T-Mobile connects talking robots in latest AI-RAN test with Nokia and Nvidia（関連: Nokia and NVIDIA validate AI-RAN for real-world Physical AI applications with T-Mobile）**
   メディア名📰：IoT Now
   IoT Now | https://iot-now.com/2026/12/07/159660-nokia-nvidia-ai-ran-physical-ai-t-mobile/
   • LAのDignity Health Sports Parkで、T-Mobile網上のAI-RANにPhysical AIアプリ（Serve Roboticsの対話ロボ、Vaidioの映像AI）を実装
   • NVIDIA Aerial RAN Computer上で5G RANと2種のAIワークロードを同一GPUで同時処理
   • ロボットの応答はクラウド処理比で約2倍高速との報告。AI-RANとPhysical AIはT-Mobileの6G構想の中核

・ **Samsung has found AI-RAN use for Nvidia – but not like Nokia's**
   メディア名📰：Light Reading
   Light Reading | https://lightreading.com/5g/samsung-has-found-ai-ran-use-for-nvidia-but-not-like-nokia-s
   • SamsungもNVIDIA GPUの活用先を見出したが、L1処理をGPUに載せるNokia型とは異なる使い方と分析
   • GPUの発熱・消費電力がセルサイト導入の課題になる点を指摘
   • vRAN（Intel/AMD CPU）を軸にAI処理を補完する、Samsung独自のAI RAN路線を解説

・ **AI-RAN on Live Commercial 5G Networks: Measured Gains, Shared Compute Reality, and the Open Questions on Scale**
   メディア名📰：IEEE ComSoc Technology Blog
   IEEE ComSoc Techblog | https://techblog.comsoc.org/2026/12/05/ai-ran-on-live-commercial-5g-networks-measured-gains-shared-compute-reality-and-the-open-questions-on-scale/
   • T-Mobile/Nokia/NVIDIAの商用サイトでの実トラフィック収容、Elisa＋Nokiaで上りセル端+13%超などの実績を整理
   • Ericsson＋Orange Spainの下り20%超、Bell＋NokiaのトロントでのAI-RAN通話も紹介
   • 一方で、ベンダー固有・小規模にとどまり、電力・TCOデータや相互運用性標準が欠けていると総括

・ **The week in AI-native telco (28 Nov-4 Dec 2026)**
   メディア名📰：TelecomTV
   TelecomTV | https://www.telecomtv.com/content/ai/the-week-in-ai-native-telco-28-nov-4-dec-2026-56817/
   • 週次まとめ：Orange Spain・Bell Canada・T-Mobile USのAI-RANトライアル発表が相次いだ
   • NokiaはAI-RAN訴求を強化、NVIDIAはAI-RANとAIファクトリーでの通信事業者採用拡大を強調
   • Physical AI／ロボティクス連携や自律運用（Autonomous Operations）も主要トピック
