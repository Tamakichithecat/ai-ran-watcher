# 📡 AI RAN Digest — 2026-12-18

収集日時: 2026-12-18 07:15 JST | 新規記事: 10件
🔴標準化:1　📄論文:1　🏢企業:3　🇯🇵国内:2　📰海外:3

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

🔺 **3GPP RAN #114 reveals the price of consensus**
   6G Futures (Guy Daniels) | https://6gfutures.substack.com/p/3gpp-ran-114-reveals-the-price-of
   • 12/7〜10のTSG RAN#114（米ボストン）で、RAN#111以来続いた6Gマイグレーション議論に決着。追加オプションとしてOption 1（6Gアンカー＋NRのデュアルコネクティビティ）を「簡略化した形」で採用
   • 適用はRel-21のみでsplit bearerは除外、後続リリースで拡張しない「過渡的」扱い。Option 2や6G-6G DCは不採用となり、6Gへの既定ルートは引き続きMRSS（Multi-RAT Spectrum Sharing）
   • Rel-21 WIの中身に関する初回議論は意図的に結論を出さず、セキュリティ・インタフェース関連のチェックポイントは主に3月へ。SA2からは6Gコアアーキテクチャが未決とのLSも

## 📄 論文・技術文書（IEEE Xplore等）

・ **Nosy Neighbors: Real-Time Cross-Operator SRS Acquisition with O-RAN dApps**
   著者😎：Alberto Ceresoli, Marco Mezzavilla, Ilario Filippini, Antonio Capone
   arXiv | https://arxiv.org/abs/2612.27047
   • 12/16投稿。事業者間の協調型周波数共用で、相手事業者のUE方向にヌルを形成するために必要な「他社UEへのチャネル情報」を、改造なしUEの上りSRSから無線で取得する手法を提案
   • ブローカーxAppが事業者間でSRS設定とタイミングアドバンスのみを中継し、各gNBのリアルタイムdAppが他社SRSを傍受。シンボル境界のずれや自社UE信号に埋もれた信号を再構成し、SRS機会ごとに空間共分散を推定
   • 2事業者・商用端末・双方向同時動作のOCUDUテストベッドで、CPUコア数%の負荷で全SRS機会に追従できることを実証

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **Samsung, KDDI broaden AI-RAN push - Mobile World Live**
   企業名🏢：Samsung Electronics / KDDI
   Mobile World Live（Google News経由） | https://news.google.com/rss/articles/CBMifkFVX3lxTE9JaGNrR0xRMkcwaVhiMWt1UGRDX1pYTWdwby1oeWVnTjlJTm9nX0ZHUUNmdzViQUlSWVBVb28ybkpOU0czUWh6Q3RwdFNRcEdHUGpnOEYyck1WN253cTJuTTFhZ2JIa2lmOU1Dd0U3ZUhNeGRDQ0xlVG5DQkdMdw?oc=5
   • 12/16発表。SamsungがKDDIのAIネイティブOpen RANの大規模展開を支援し、vRAN・vCore・CognitiV NOS・Massive MIMO RUまでE2Eで提供
   • 汎用CPUでネットワーク機能を処理する新ベースバンド「XDU」シリーズをKDDIが初採用。Intel Xeon 6 SoC搭載の屋外型XDU100は2027年から商用展開
   • GPUではなくCPU内蔵AIアクセラレーションを軸とする「CPUファースト」のAI-RAN路線。既存基盤上のソフト更新で周波数利用効率を高めるロードマップ（前日版Digestでも既報）

🔺 **Ericsson AI RAN: live and delivering tangible benefits in multiple regions**
   企業名🏢：Ericsson
   Ericsson | https://www.ericsson.com/en/press-releases/2026/12/ericsson-ai-ran-live-and-delivering-tangible-benefits-in-multiple-regions
   • 12/11発表。Ericssonの「AI in RAN」ソフトウェアが北米・欧州・アジア・中東の商用網で6万サイト超で稼働中。既存設備へのソフトウェア有効化のみで導入
   • Massive MIMOサイトの90%超がAI-ready。商用展開・フィールドトライアルは15件超（T-Mobile、SoftBank、AT&T、Verizon、Orange Spain、Bouygues等を列挙）
   • T-Mobileの大規模試験ではルールベース比で周波数利用効率約10%・下りスループット最大15%向上。ただし6万サイトの事業者内訳は非開示

🔺 **SoftBank Corp. Unveils "AI INNOVENDOR" Brand Concept for Global Expansion**
   企業名🏢：ソフトバンク
   SoftBank | https://www.softbank.jp/en/corp/news/press/sbkk/2026/20261215_02
   • 12/15発表。自社でAIインフラを構築・運用する「Innovator」と、その技術を世界の通信事業者へ提供する「Vendor」を掛け合わせた新ブランドコンセプト
   • 外販対象はAI-RAN製品「AITRAS」、通信向け基盤モデル「Large Telecom Model（LTM）」、AIデータセンター向けソフト「Infrinia AI Cloud OS」、HAPS等のNTNや6G向け技術など
   • MWC27 Barcelona（2027/3/1〜4）に出展し、初日に宮川CEOが基調講演でAIインフラ戦略を発表予定。提供時期・価格は未公表

## 🇯🇵 日本語メディア

🔺 **KDDI、「Xeon 6 SoC」搭載の仮想化基地局を全国展開へ**
   メディア名📰：ケータイ Watch
   Yahoo!ニュース（ケータイ Watch配信） | https://news.yahoo.co.jp/articles/72413f2d9eeafd4ac8ce9d2a86407d4459dcbb77
   • KDDIがサムスン製屋外型仮想化基地局「XDU100」を世界初採用し、O-RAN準拠のオープンRANとして2027年から全国規模で展開すると12/16に発表
   • 制御装置の基盤にIntel Xeon 6 SoCを採用し、AI処理高速化機能のAVX-512（VNNI）・AMXをCPU内蔵。外付けアクセラレータ不要でAI無線処理と省電力を両立
   • 低消費電力化と耐候性の高い屋外筐体により冷却用空調が不要に。HW/SW分離とフロントホールのオープン化でベンダー選定の柔軟性を確保

・ **ソフトバンク、グローバル展開コンセプト「AI INNOVENDOR」発表**
   メディア名📰：ケータイ Watch
   ケータイ Watch | https://k-tai.watch.impress.co.jp/docs/news/2164949.html
   • ソフトバンクが世界の通信事業者向けにAI関連技術を本格展開するブランドコンセプト「AI INNOVENDOR（エーアイ・イノベンダー）」を12/15に発表
   • MWC27 Barcelonaのブース（Hall 3）では「AI-RAN」「AIクラウド・プラットフォーム」「AIデータセンター・イネーブラーズ」「コネクテッド・フィジカルワールド」の4テーマを展示予定
   • AITRASを含むAI-RAN製品を海外キャリアに売る「Beyond Japan」戦略の具体化と位置づけられる

## 📰 業界・一般メディア（英語）

・ **AT&T says 70% of its traffic now runs on 'open-capable' platforms**
   メディア名📰：Fierce Network
   Fierce Wireless | https://www.fierce-network.com/wireless/att-says-70-its-traffic-now-runs-open-capable-platforms
   • 12/16報道。Open RAN移行開始から3年で、AT&Tの無線トラフィックの70%が「open-capable」プラットフォーム上で稼働（2023年のEricssonとの5年・140億ドル契約が基盤）
   • EchoStarから取得した600MHz帯向けに、Ericsson（600/700MHz Band 14デュアルバンド）とNokia（600MHzシングルバンド）が新無線機を供給。Nokiaが再参入
   • アナリストからは「open-capable＝真のOpen RANか」との疑問も。AvidThinkはVerizonがSamsung vRANを網の約半分に導入、T-MobileはAI-RANに注力と対比

・ **T-Mobile Advances AI-RAN Deployment on Commercial Network with Nokia and NVIDIA**
   メディア名📰：Telecom Review Americas
   Telecom Review Americas | https://www.telecomreviewamericas.com/articles/telecom-operators/t-mobile-advances-ai-ran-deployment-on-commercial-network-with-nokia-and-nvidia/
   • 12/17掲載。T-MobileがNokia・NVIDIAと組み、商用網の限定的なセルサイトでAI-RAN上に一般ユーザーのライブトラフィックを流し始めた（ハードはNVIDIA Aerial RAN Computer）
   • 性能・運用効率・スケール時の経済性を実環境で評価する段階。サイト数や周波数帯は非開示
   • 参考値：Nokia/NVIDIA単一サイト試験で上り周波数利用効率最大15%向上、Ericsson AIビームフォーミング試験で周波数利用効率約12%・ピーク時スループット16%向上

・ **IEEE GLOBECOM 2026 Industry Panels: Commercial & Standards Realities**
   メディア名📰：IEEE ComSoc Technology Blog（Alan Weissberger）
   IEEE ComSoc | https://techblog.comsoc.org/2026/12/17/ieee-globecom-2026-industry-panels-commercial-standards-realities-f/
   • 12/17掲載。GLOBECOM 2026（12/7〜11、マカオ）のパネル「AI-RAN: Bridging Innovation and Deployment Toward 6G」にSoftBank/AI-RAN AllianceのAlex Jinsung Choi氏、MediaTekのI-Kang Fu氏らが登壇。AI-RAN Allianceは130団体超に
   • 論点①アーキテクチャ結合度：AIをリアルタイムRANプロトコルスタックに組み込むか、共有エッジコンピュート上の疎結合サービスとするかで意見が分かれた
   • 論点②標準化と収益化：3GPP・O-RAN Alliance・LF OCUDU間の仕様整合で分断回避を強調。差別化接続・AIサービス集約・Sensing-as-a-ServiceでGPU投資を回収できるかを議論
