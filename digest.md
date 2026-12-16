# 📡 AI RAN Digest — 2026-12-17

収集日時: 2026-12-17 07:15 JST | 新規記事: 5件
🔴標準化:0　📄論文:1　🏢企業:2　🇯🇵国内:1　📰海外:1

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

（本日の新規記事なし。ITU-R SG5によるIMT-2030関連3報告（M.2576 TPR等）の承認は11月発表のため対象外）

## 📄 論文・技術文書（IEEE Xplore等）

・ **DT-Ops: Freshness-Guaranteed Operational Digital Twins for Real-Time Open RAN Control**
   著者😎：Zifan Zhang ほか（全著者名はarXivページ取得制限により未確認）
   arXiv | https://arxiv.org/abs/2612.23383
   • 12/14投稿。Near-RT RICのxAppは10ms〜1sで制御するため、不良ポリシーが数msでKPIを劣化させうる一方、現状の承認はオフライン検証＋段階展開で数日〜数週間かかる、という課題設定
   • 従来のデジタルツイン（DT）は忠実度を重視するが、チャネルのコヒーレンス時間1つ分で状態が陳腐化（stale）してしまうと指摘
   • 「正確かつ新鮮」であることを要件とし、陳腐化（staleness）に上限を保証する運用DTを提案。xAppポリシーを本番投入前にDT上で即時検証する用途を想定

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **Serve Robotics and T-Mobile Announce Strategic Partnership to Advance Physical AI with 5G-Advanced Connectivity**
   企業名🏢：T-Mobile / Serve Robotics
   Fierce Network | https://www.fierce-network.com/wireless/t-mobile-powers-serves-sidewalk-delivery-robots
   • 12/11発表の複数年契約。Serveの自律配達ロボット1,700台をT-Mobileの5G-Advanced網に接続（DoorDash・Uber Eats・Grubhub向け配達）
   • 遠隔運用、AIによる仮想監視（人手介入の削減）、ネットワーク状況を考慮したナビゲーション・フリート管理を共同開発。T-Mobileの「Kinetic Edge」戦略（接続＋分散コンピュート＋知能）の一環
   • 試験ではエッジ処理で視覚認識の遅延を45%短縮（精度は同等）と報道。12/1のNokia・NVIDIAとのスタジアムAI-RAN実証に続くフィジカルAI路線

🔺 **Samsung, KDDI broaden AI-RAN push**
   企業名🏢：Samsung Electronics / KDDI
   Mobile World Live | https://www.mobileworldlive.com/samsung/samsung-kddi-broaden-ai-ran-push/
   • 12/16発表。Open RAN・vRANを対象とする新たな5年契約を締結し、日本でのAIネイティブOpen RAN展開を加速
   • 新ベースバンド「XDU」（Intel Xeon 6 SoC搭載）をKDDIが初採用、屋外型XDU100は2027年展開予定。従来型CDUと汎用サーバの中間に位置する3つ目のアーキテクチャで、AI-RAN演算を局舎側へ寄せる狙い
   • vRANソフトはチャネル分類・リンクアダプテーション・チャネル推定・MU-MIMOスケジューラにAIを適用し、初期商用段階で上り50%・下り30%のスループット向上を見込む（ベンダー想定値）

## 🇯🇵 日本語メディア

・ **ロボットの通信は「上り」が7割に ソフトバンクが描く「フィジカルAI」時代の通信戦略、AI-RANは年度内に商用化へ**
   メディア名📰：ロボスタ
   ロボスタ | https://robotstart.info/article/2026/12/10/382720.html
   • 12/8のソフトバンク報道向けラウンドテーブルの内容。スマホは下り90%だがロボティクス・XRは上り70%と逆転、網全体の上り比率は2025年度11%→2030年度20%→2040年度30%の見込み
   • Uplink CA・UL Tx Switching導入で関東近郊の日中上りスループットが平均約71%向上。Ericssonとの商用評価でAI in RANにより周波数利用効率最大約25%・下りユーザースループット最大約50%向上
   • AI-RAN基盤「AITRAS」は2026年度中に商用化予定、Nokiaとは2027年にフィールドトライアル。通信特化AI「LTM」＋AIエージェントで1日約80万カ所の網分析、復旧対応時間90%以上短縮の事例も

## 📰 業界・一般メディア（英語）

・ **Ericsson, Orange Spain advance AI RAN over carrier's live 5G network**
   メディア名📰：Data Center Dynamics
   DCD | https://www.datacenterdynamics.com/en/news/ericsson-orange-spain-advance-ai-ran-over-carriers-live-5g-network/
   • 12/10報道。2026年7月にマドリードのOrange Spain商用5G SA網で、Ericssonの「AI-native Scheduler for Link Adaptation」を既設RAN装置にソフト追加で適用
   • ドライブテストで下りスループット20%超、周波数利用効率約10%向上。欧州初のAIネイティブ機能の商用網フィールド検証とされる
   • GPU追加不要のソフトウェア主導型AI-RANの事例。ABI Researchは20%よりも周波数効率10%改善の方を事業者は重視すべきと論評（12/11）
