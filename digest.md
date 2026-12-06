# 📡 AI RAN Digest — 2026-12-07

収集日時: 2026-12-07 07:16 JST | 新規記事: 5件
🔴標準化:1　📄論文:0　🏢企業:2　🇯🇵国内:0　📰海外:2

※ RAW 1件（2026-12-06 11:51収集）に補完4件を追加。Nokia/NVIDIA/T-Mobileの公式リリースは前日号で掲載済みのため再掲せず、新たな数値や評価を含む業界メディア記事を追加しました。

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

・ **SA#114 and RAN#114 preview: Boston gets the 6G decisions the working groups could not make**
   3GPP Explorer | https://3gpp-explorer.com/articles/sa-114-ran-114-boston-6g-preview/
   • 12/7〜11にボストンで3GPP TSG RAN#114・SA#114・CT#114が開催。WGで合意できなかった6G関連の論点をPlenaryで決着させる回
   • RAN#114の焦点は6Gのマイグレーション方式。SA（MRSS使用）以外にOption 1のsplit bearerを認めるか否かを判断予定
   • SA#114では6Gアーキテクチャで「AIエージェントを基本接続機能（登録・モビリティ・セッション管理）から切り離す」議長案を審議。各社の意見は割れている
   • AI/ML in RAN関連では、Huaweiがtwo-sided AI/MLユースケースをRel-21以降に先送りする提案（RP-262555）。Rel-21のWI承認は2027年3月の予定

## 📄 論文・技術文書（IEEE Xplore等）

（過去7日以内に公開された主要論文は該当なし）

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **Nokia and NVIDIA validate AI-RAN for real-world Physical AI applications with T-Mobile - AiThority**
   企業名🏢：Nokia / NVIDIA / T-Mobile
   NVIDIA — AI RAN (Google News) | https://news.google.com/rss/articles/CBMixAFBVV95cUxNVzNzOVo1MWN1SUZJVDFaUFJLbGl1ODdmZ3drMmJXWFlZbXNQZ2lmMlRyekVvcURhbHRTbnhDZjFVUWNOUGtqR2FXOXA4c3l1T3Z4THZ6dFZWWDRNNV91cmNPYzQ1eW9ya1JhMENXbDNPZlEzaTBFY2Z3X0Z4Tk42OFFkZ3lHY2ZLc1pScVlwb3h1MnJTSjNQeTVfNXVVcXRSdUk2MGtIeG9LTWZienAwX0w1VjlxLUlvN3FHbHBvZkhnNDNK?oc=5
   • Nokia・NVIDIA・T-Mobileが、ロサンゼルスのスタジアム（Dignity Health Sports Park）で商用網上のAI-RANによるPhysical AIアプリを検証
   • RAN処理とAI推論を同じGPU基盤（NVIDIA Aerial RAN Computer）で同時に実行し、映像解析とロボット制御をエッジで処理
   • AiThorityがNokiaの公式発表を転載した記事

🔺 **NVIDIA Advances Wireless Networks as Platforms for Physical AI**
   企業名🏢：NVIDIA
   NVIDIA Blog | https://blogs.nvidia.com/blog/wireless-networks-physical-ai/
   • GTC Washington, D.C.（12/1）で「NVIDIA Aerial Sense」を発表。5G（将来は6G）の無線信号からセンシング情報を抽出し、専用レーダーなしで物体の検知・追跡・測位を行うオープンソース群
   • 移動目標検出のAI手法「Neural MTI」により、非アクセラレーション方式比で検知精度最大1.4倍と試算
   • Booz Allenが政府系10拠点で共有AI-RANを試験。DeepSigはOCUDU向けdApps、Unikieはジャミング検知を開発
   • Northeastern大学の6Gテストベッド「Colosseum 2.0」ではGB300 NVL72とAerial RAN Computerを採用予定

## 🇯🇵 日本語メディア

（過去7日以内に公開された主要記事は該当なし）

## 📰 業界・一般メディア（英語）

・ **T-Mobile connects talking robots in latest AI-RAN test with Nokia and Nvidia**
   メディア名📰：Light Reading（Michelle Donegan）
   Light Reading | https://www.lightreading.com/ai-machine-learning/t-mobile-connects-talking-robots-in-latest-ai-ran-test-with-nokia-and-nvidia
   • スタジアム駐車場のCOW（Cell on Wheels）でプライベート5Gを構築し、1台のNVIDIA GPU基盤上でRANソフトと2つのAIアプリを共存させた
   • ロボットはNVIDIA CosmosとNemotron音声モデルでファンと会話・クイズを実施
   • Omdiaのアナリストは「あくまでデモだが印象的」と評価。会場は2028年LA五輪の会場でもあり、T-Mobileの6G戦略の一環

・ **AI-RAN gives mobile operators something they haven't had in years: a new product to sell**
   メディア名📰：Network World（Zeus Kerravala）
   Network World | https://www.networkworld.com/article/4256481/ai-ran-gives-mobile-operators-something-they-havent-had-in-years-a-new-product-to-sell.html
   • Serve Roboticsの画像認識の遅延は、AI-RAN上で276 ms、クラウドDCで502 ms（精度は同等）
   • RANと同じアクセラレーテッドHWでAIワークロードを動かすことで、通信事業者が接続以外の新商品を売れる可能性を指摘
   • 一方で、エッジGPUの電力・冷却・コストの課題や、MEC時代の失敗を繰り返さないための顧客接点確保を課題として挙げている
