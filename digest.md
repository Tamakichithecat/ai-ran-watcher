# 📡 AI RAN Digest — 2026-12-16

収集日時: 2026-12-16 07:16 JST | 新規記事: 4件
🔴標準化:0　📄論文:1　🏢企業:2　🇯🇵国内:0　📰海外:1

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

（本日の新規記事なし。RAN#114の結果は前日号を参照）

## 📄 論文・技術文書（IEEE Xplore等）

・ **Digital Twin for 5G AI-RAN: Sim-to-Real Gap Measurement and Optimization**
   著者😎：Peihao Yan, Ruxin Lin, Qijun Wang, Huacheng Zeng
   arXiv | https://arxiv.org/abs/2612.22701
   • 12/14投稿、IEEE INFOCOM 2027採録。地図ベースのレイトレーシング伝搬シミュレータとフルスタックO-RANプラットフォームを結合し、商用運用中の5G O-RANのデジタルツインを構築
   • 実測と比較し、チャネルレベル・ネットワークレベルの「Sim-to-Real Gap」を初めて体系的に定量化。瞬時のチャネル応答には大きな不一致が残る一方、上位レイヤ指標では差が小さいという層ごとの違いを示す
   • 環境・無線パラメータをベイズ最適化で校正する「DTPO」を提案。AI-RANの学習データ生成やポリシー事前検証にデジタルツインを使う際の信頼性評価の土台となる

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **Ericsson says AI RAN is live at more than 60,000 commercial sites**
   企業名🏢：Ericsson
   RCR Wireless（Google News経由） | https://news.google.com/rss/articles/CBMid0FVX3lxTFAzSjc3d2tCT3kwX3oxb1NhelZfMzV3bmkxYnBtci1ZUE5fTWpVSjZESFRSajJrYk11R3VqOFJ0X3lqUmV2bUhGRVBoNU9kVVNQSS1NcjFaMXVmTi03di15TUk0bFRqTTdKbUV5ZmJGeENpVWtQdy1F?oc=5
   • 12/11に韓国・仁川の「6G Vision Fest 2026」で発表された内容の報道。AI in RANが北米・欧州・アジア・中東の商用網で6万サイト超で稼働、15件超の商用展開・フィールドトライアル
   • 下りスループット最大25%、周波数利用効率最大15%向上（ベンダー公表の最大値）。Massive MIMOサイトの90%超がソフトウェア有効化でAI対応可能、2026年末までにAI対応無線機を約160機種展開
   • 推論はEricsson Silicon上で実行し追加消費電力はほぼゼロと主張。GPU追加型ではなく既設HW活用型のAI-RAN路線（公式発表の詳細は前日号を参照）

🔺 **Nvidia to equip open AI-RAN research hub at Yonsei under South Korea government deal**
   企業名🏢：NVIDIA
   DIGITIMES | https://www.digitimes.com/news/a20261209VL205/nvidia-government-hardware-equipment-ericsson.html
   • 12/9報道。韓国科学技術情報通信部（MSIT）とNVIDIAがAI-RAN・6G研究協力のMoUを締結し、延世大学（ソウル）に共用のAI-RAN研究ハブを設置
   • NVIDIAは資金ではなく大規模な研究用ハードウェアを現物提供。国内の中小通信機器・AI・ソフトウェア企業や大学・研究機関が共用テストベッドとして利用する想定
   • 同週にNVIDIAはKTとも、GPUベースAI-RAN（AI Aerial）で自動運転・ロボット等のフィジカルAIを支える検証で協力。KTは来年から一部施設でGPUを試験導入予定

## 🇯🇵 日本語メディア

（本日の新規記事なし）

## 📰 業界・一般メディア（英語）

・ **The week in AI-native telco (5-11 Dec 2026)**
   メディア名📰：TelecomTV
   TelecomTV | https://www.telecomtv.com/content/ai/the-week-in-ai-native-telco-5-11-dec-2026-56872/
   • 週次まとめ。韓国関連が中心で、NVIDIA×KTのフィジカルAI向けAI-RAN協力、NVIDIA×MSITの延世大AI-RANハブ、Samsung×KT/SKTの私設AI-RANによるロボット実証を紹介
   • Nokia・NVIDIA・SK Telecomが6G Vision Fest 2026で、NVIDIA Aerial Omniverse Digital Twinベースの「RAN Digital Twin」を披露。網変更を仮想環境で事前検証する用途
   • VerizonがSamsungの次世代vRANを商用網に導入（容量2.5倍、電力効率1.75倍とベンダー公表）。Ooredoo KuwaitもAI-RANを5G-Advanced商用網に導入し下り最大15%改善と報告
