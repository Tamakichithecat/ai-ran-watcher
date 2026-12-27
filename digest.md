# 📡 AI RAN Digest — 2026-12-28

収集日時: 2026-12-28 07:17 JST | 新規記事: 4件
🔴標準化:0　📄論文:1　🏢企業:0　🇯🇵国内:0　📰海外:3

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

（本日の新規記事なし。3GPP TSG#114関連は12/18〜12/26版で既報）

## 📄 論文・技術文書（IEEE Xplore等）

・ **Marrying Delay-Doppler Waveforms and Parallel Computing: Zak-OTFS on GPUs**
   著者😎：Chung-Hsuan Tung, Junyao Zheng, Shachar Kons, Anton Monk, Robert Calderbank, Tingjun Chen
   arXiv | https://arxiv.org/abs/2612.40039
   • 12/23投稿、IEEE Wireless Communications誌の6G波形特集に採録決定（要旨等の抜粋に基づく）。高速移動に強い波形候補OTFSの受信処理を、vRANでの実時間処理の観点からOFDMと比較
   • OFDMはシンボル単位で独立に処理でき演算密度が低い。OTFSはフレーム単位の結合処理で演算密度が高く、GPUの並列処理に向く
   • CPU/GPUでのベンチマークをもとに、vRANへの実装指針を提示

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

（本日の新規記事なし）

## 🇯🇵 日本語メディア

（本日の新規記事なし）

## 📰 業界・一般メディア（英語）

・ **CIS-RAN架构与标准体系取得阶段性成果，6G通智融合迈向工程验证深水区**
   メディア名📰：通信世界（騰訊新聞に転載、中国語記事）
   騰訊新聞 | https://news.qq.com/rain/a/20261224A0BSO100
   • 12/24掲載。China Mobileが主導する6G無線の重点実験室の年次会議に基づく報道。通信・計算・AIを一体化するCIS-RANの構成と標準体系づくりで「段階的成果」と説明
   • 11月に公表済みの小型基地局試作機は、BBUに中国製AIチップを内蔵。拡張ユニットで計算資源を追加し、複数局で共有できる
   • 標準の凍結を意味するものではなく、3GPP等の具体的な提案番号や性能値の記載はなし

・ **C-suite sitdown: Verizon CTO Yago Tenorio**
   メディア名📰：SDxCentral
   SDxCentral | https://www.sdxcentral.com/analysis/c-suite-sitdown-verizon-cto-yago-tenorio/
   • 12/23掲載のCTOインタビュー。RAN運用を担うマルチエージェント型AIを年内に本番投入する目標。無線から始め、約6か月以内に伝送網とコア網へ広げる考え
   • 監視役のエージェントが24時間網を見張り、専門エージェントを呼び出す構成。試作段階では5〜8時間の作業を90秒に短縮したと説明（同社の説明による値）
   • 自動化やAIを上位に載せるには、Open RANのオープンインターフェースが不可欠との見解

・ **AI-RAN on CPUs: Samsung and Intel test the GPU case**
   メディア名📰：NextGComm
   NextGComm | https://www.nextgcomm.com/samsung-intel-ai-vran-cpu-ai-ran-analysis/
   • 12/25掲載の分析記事（発表自体は既報）。Intel Xeon 6 SoCで動くSamsungのAI搭載vRANについて、商用実績と試験値を区別して検証
   • AI機能の効果は、フィールド試験で下りスループット平均約20%増、上りカバレッジ平均69%増。ただし69%は見通し内（LOS）セルに限った値
   • AI機能が実トラフィックで稼働する商用サイト数は非公表。マクロ局では当面CPU方式が現実的で、GPU方式は将来の伸びしろが大きいとの見方

（RAWは2026-12-27 10:05 JST収集分で0件、12/28分の収集前に作成。掲載4件はすべてWeb検索による追加で、いずれも12/23〜12/25公開）
