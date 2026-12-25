# 📡 AI RAN Digest — 2026-12-26

収集日時: 2026-12-26 07:16 JST | 新規記事: 4件
🔴標準化:1　📄論文:1　🏢企業:1　🇯🇵国内:1　📰海外:0

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

🔺 **Progress at Boston plenaries**
   3GPP | https://www.3gpp.org/news-events/3gpp-news/boston-news3
   • 12/21掲載の3GPP公式まとめ（TSG#114の結果は12/18〜12/24版でも報道ベースで既報）
   • RAN#114は6G RANへの移行方式として、従来のMRSS（5Gとの周波数共有）に加え「Option 1」を承認。MRSSや6Gをすぐ展開できない場合に既存の5G NR設備を活用する狙い
   • 周波数帯や展開構成をまたいで6G無線リソースを組み合わせる方法でも合意し、Rel-21の6G RAN作業項目に反映
   • SAは、基本的な接続手順を新たなAI機能に依存させないことで合意。AIは網運用やサービス意図の処理を支援できる

## 📄 論文・技術文書（IEEE Xplore等）

・ **Are You an Agent? MAC-Layer Detection of LLM-Agent Traffic with O-RAN dApps**
   著者😎：Valerio Triolo, Emilio Paolini, Luca Valcarenghi
   arXiv | https://arxiv.org/abs/2612.36490
   • 12/22投稿（検索で得た要旨等の抜粋に基づく）。LLMエージェントの通信を、gNB内のO-RAN dAppがMAC PDU単位の送受信リズムから検出する手法を提案
   • OpenAirInterfaceに独自のE3サービスモデルを実装。暗号化で中身が見えない通信も判別対象とし、専用のスケジューリングやスライシングへの応用を想定
   • 30秒の観測窓、誤検知率5%の条件で、CNNの検出率は98.5%。背景トラフィックが最大の条件でも85.3%を維持

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **10 Ways T-Mobile Woke Up America in 2026**
   企業名🏢：T-Mobile US
   T-Mobile Newsroom | https://www.t-mobile.com/news/un-carrier/10-ways-t-mobile-woke-up-america-in-2026
   • 12/23発表の年間総括（個別の成果は発表済みで、新規の技術発表ではない）。数値はいずれも同社公表値
   • Ericssonとのニューヨーク市での実網試験では、AIビームフォーミングにより混雑時間帯の下り速度が約16%、周波数利用効率が12%向上
   • 10月にNokia・NVIDIAと商用網で世界初とするAI-RAN通話に成功し、12月にはGPU搭載のAI-RANを一部の商用サイトに導入。サイト数の記載はなし

## 🇯🇵 日本語メディア

・ **「SKテレコムとNVIDIA、仮想空間で通信網の設計効率化」など5本**
   メディア名📰：日経クロステック
   日経クロステック | https://xtech.nikkei.com/atcl/nxt/column/18/02928/122100129/
   • 12/7〜13に移動通信関連の企業・組織が発表したニュース5本のまとめ（本文は取得できず、RAWの紹介文に基づく）。AI-RANや6G上でのAIアプリ・モビリティーの動作検証、上り速度の向上策などを扱う
   • 見出しの件に対応するとみられるNokiaの12/9発表では、SK Telecomの商用5G網の一部をNVIDIA Aerial Omniverse Digital Twin上に再現
   • 同発表によると、受信信号強度（RSRP）は実測値と平均92%の精度で一致。現地での走行試験や導入リスクの削減を狙う（ https://www.nokia.com/newsroom/nokia-and-sk-telecom-collaborate-on-ran-digital-twin-using-nvidia-technology-to-advance-ai-native-networks/ ）

## 📰 業界・一般メディア（英語）

（本日の新規記事なし。12/19〜12/26の検索で見つかった主な記事は12/20〜12/25版で既報）

（RAWは2026-12-25 10:58 JST収集分で、12/26分の収集前に作成）
