# 📡 AI RAN Digest — 2026-12-21

収集日時: 2026-12-21 07:15 JST | 新規記事: 4件
🔴標準化:0　📄論文:1　🏢企業:1　🇯🇵国内:2　📰海外:0

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

（本日の新規記事なし。TSG RAN#114・SA#114の結果および3GPP Highlights Issue 13は12/18〜12/20版Digestで既報）

## 📄 論文・技術文書（IEEE Xplore等）

・ **Waveforms as an Operating System: A Signal-Channel Abstraction for AI-RAN**
   著者😎：Hanju Yoo, Minjae Ko, Songkuk Kim, Chan-Byoung Chae, Robert W. Heath, Jr.
   Yonsei Univ. / UC San Diego（プロジェクトページ） | https://kmsiapps.github.io/papers/waveforms-as-operating-system/
   • 12/15にarXiv（eess.SP）公開、IEEE Wireless Communications掲載予定。I/Qシンボルを直接扱うAI-RANモデルはAWGN等の固定統計で学習されるが、実環境のチャネル・同期・等化・RF歪みは学習分布と一致しないと指摘
   • 波形設計を「OS」に見立てた抽象化層を提案。拡散（spreading）・置換・位相ディザリングでAI側から見た誤差統計を不変化し、RF側の信号統計も整える
   • 重い裾の入力ではシンボル混合によりDFT-s-OFDM比で低CCDF点のPAPRを約6dB改善。USRP X310の2×2 MIMO実機試験で、コーデック再学習なしにOFDM・DFT-s-OFDMより意味復元性能が向上

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **AIがAIを設計する通信エリア最適化技術を全国の通信網に導入**
   企業名🏢：KDDI / KDDI総合研究所
   KDDI News Room | https://newsroom.kddi.com/news/detail/kddi_nr-1276_4868.html
   • 12/16発表。基地局パラメーターを自律最適化する「分散型AI（分散強化学習）」のモデル設計を自動化する独自Agentic AIを開発し、全国の商用網に導入
   • 最適化対象の基地局設定と目標品質を入力するだけで、複数のサブエージェントが特徴量を選定・加工。別エージェントが商用網での取得可否や技術情報との整合を検証し、ハルシネーションを抑制
   • 特徴量選定を含むモデル設計期間を約1カ月→約1週間（80%削減）。今後は品質基準の設定や最適化対象局の選定にも適用拡大予定

## 🇯🇵 日本語メディア

🔺 **人混みや屋内でもつながる5Gへ――KDDIが通信品質への取り組みを説明、AI搭載基地局を2027年導入**
   メディア名📰：ケータイ Watch
   ケータイ Watch | https://k-tai.watch.impress.co.jp/docs/news/2165343.html
   • 12/16の説明会。5G基地局約13.1万局（2026年3月末）、5G SA基地局約12.5万局で人口カバー率90%超。全国平均レイテンシはNSA 23ms→SA 19ms、30ms超の割合は23%→9%に改善
   • 2027年にIntel CPU搭載のサムスン製AI搭載基地局を世界初導入。端末ごとの電波状態を推定して無線リソースを効率配分。Sub6 2波＋3.5GHz帯対応の小型局「WideBand-MMU」も主要駅等へ
   • 分散型AIで混雑時の上り速度60%向上、AIエージェントでモデル設計期間80%削減、量子技術による干渉最適化で低速通信の発生頻度約80%減少と紹介

・ **ソフトバンクのAI-RANから電力・海底ケーブルまで？4領域で分けるべき「構想」と「導入条件」とは？**
   メディア名📰：DXマガジン
   DXマガジン（Google News経由） | https://news.google.com/rss/articles/CBMiVEFVX3lxTE14MGtSZ0kxZHF0WW15ekpUV3N3M2pSWHNjanlUVldCeUtTaVZpbHRfSHhFd3hQc29JLTVXWV9YR2NmWjcxa1hXa0dnRTBOSjRHZTlXaw?oc=5
   • 12/15発表の「AI INNOVENDOR」でソフトバンクが掲げた4領域（AI-RAN／AIクラウド・プラットフォーム／太陽光・蓄電池や海底ケーブル等のAIデータセンター・イネーブラーズ／コネクテッド・フィジカルワールド）を整理する解説記事
   • 見出しのとおり、各領域を「構想段階」と「導入に必要な条件」に分けて読むべきと論じる内容（本文は取得制限により未確認、見出しと関連発表からの要約）
   • AI-RAN領域ではAITRAS（2026年度中商用化予定）とLarge Telecom Modelが外販の柱。具体的な提供時期・価格は未公表のまま（AI INNOVENDOR自体は12/18・12/19版Digestで既報）

## 📰 業界・一般メディア（英語）

（本日の新規記事なし。週内の主要英語記事はAI-RAN論説〈Fierce〉、AT&T Open RAN、TelecomTV週次まとめ等を12/18〜12/20版Digestで既報）
