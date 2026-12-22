# 📡 AI RAN Digest — 2026-12-23

収集日時: 2026-12-23 07:15 JST | 新規記事: 6件
🔴標準化:1　📄論文:1　🏢企業:0　🇯🇵国内:1　📰海外:3

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

🔺 **3GPP CT #114 sets a February start for its architecture-dependent 6G work**
   6G Futures (Guy Daniels) | https://6gfutures.substack.com/p/3gpp-ct-114-sets-a-february-start
   • 12/20掲載。12/7〜8にボストンで開かれたTSG CT#114の分析記事（議長報告のドラフトに基づく）
   • SA2の6Gアーキテクチャは未確定だが、CT1のNASなど依存する検討は暫定合意を基に2027年2月から着手可能に
   • 6Gコアのユーザプレーンは2候補に絞り込み。AIプロトコル検討でのCT1の役割は合意に至らず、WGへ差し戻し

## 📄 論文・技術文書（IEEE Xplore等）

・ **Learning to Coexist: Asymmetrically Constrained Multi-Agent Reinforcement Learning for Conflicting Applications in Open RAN**
   著者😎：Yeonseo Jeong, Wonhyeok Ko, Songnam Hong
   arXiv | https://arxiv.org/abs/2612.25260
   • 11/10投稿、12/17にarXivで公開（要旨ベースの要約）。Open RANで省電力と負荷分散のアプリの制御が競合し、品質が劣化する問題を扱う
   • 制御設定を交換せずに共存させる分散型マルチエージェント強化学習「ACCORD」を提案
   • シミュレーションでは、サービス要件を満たしつつルールベースより省電力で、集中制御と同等の性能

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

（本日の新規記事なし。RAWで本区分だったAT&T関連記事は、Zacks配信の投資家向け記事のため「業界・一般メディア」に掲載）

## 🇯🇵 日本語メディア

・ **エリクソンモビリティレポート2026年11月版の日本語版が公開、生成AIトラフィックに増加の兆し**
   メディア名📰：BUSINESS NETWORK
   BUSINESS NETWORK | https://businessnetwork.jp/article/39247
   • 12/22掲載。生成AIの通信量比率は18カ月で0.06%から0.31%へ約5倍に増加（1社のデータ）
   • 下り/上り比は一般的な約90対10に対し、生成AIは約70対30と上りの比重が大きい
   • 6G契約数は2032年末に5億9000万件超の予測。MRSS（5Gとの周波数共有）の活用で世界人口の20%をカバーする見込み

## 📰 業界・一般メディア（英語）

・ **Intel bets CPUs can carry AI-RAN while Nvidia pushes GPUs**
   メディア名📰：Fierce Network
   Fierce Network | https://www.fierce-network.com/wireless/intel-bets-cpus-can-carry-ai-ran-while-nvidia-pushes-gpus
   • 12/22掲載。Intelは、Xeon内蔵のvRAN Boost・AVX・AMXで現在のAI-RAN処理の大半を担えると主張。将来のGPU追加の余地は残す
   • VerizonはSamsung製vRANをXeon 6（Granite Rapids-D）で商用展開し、マクロ局とC-RAN拠点に導入済み
   • アナリストは、当面の競合をAMD、6Gに向けた長期的な脅威をNVIDIAと分析

・ **Marvell can avoid doomsday in 5G after Nokia, Samsung setbacks**
   メディア名📰：Light Reading
   Light Reading | https://www.lightreading.com/5g/marvell-can-avoid-doomsday-in-5g-after-nokia-samsung-setbacks
   • 12/17掲載。RAN用チップでNokiaはNVIDIA製GPU、SamsungはIntel製CPUへ移行し、Marvellの立場が弱まっている
   • 一方、Virgin Media O2の試験ではMarvell製ASICでもAI機能により周波数利用効率が20%向上
   • GPU型RANがNokiaの売上を大きく押し上げるのは2030年以降とのアナリスト見解も紹介

・ **Can AT&T's Open RAN Milestone Boost Its Wireless Network Performance? - The Globe and Mail**
   メディア名📰：The Globe and Mail（Zacks配信）
   The Globe and Mail（Google News経由） | https://news.google.com/rss/articles/CBMi4wFBVV95cUxOSldBZG9HYjJiN3hyMFNXTGFKbTcycnVnQTZIOE5lbm5BbjV0VHMtbnRjSzh1N3pSRHhUcTVzV0FYNnk5NC1mQU53VUh1UHBHX0dDTy1tLTdFWTFpcEplVXh0MXRtQVhkeHVKV21DMFpFNHc0MlBaQk9TcXk0X3Z5MVVkaXByNjdvcEJiWFFBMmp1cnd0dm4xYjFBMWFRUXJsdUVLU0xkWWJaUEtNaDg2RHJKa2FkV1J5aHQwanhvOUVnSk42LTVMdC1QV0czbW9qZ3g0by1Scmp6WmNhQXNIM09aaw?oc=5
   • 12/19〜12/22版で既報のZacks記事と同題の別転載（リンク先本文は未取得、Zacks版の公開要旨に基づく）
   • AT&Tは無線トラフィックの70%をOpen RAN対応基盤で運用する目標を達成。Ericssonとの協業によるもの
   • トラフィックは3年で2倍超、年率約30%で増加。AIと6Gを今後の機会と位置づけ
