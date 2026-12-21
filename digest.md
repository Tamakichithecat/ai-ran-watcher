# 📡 AI RAN Digest — 2026-12-22

収集日時: 2026-12-22 07:15 JST | 新規記事: 7件
🔴標準化:2　📄論文:2　🏢企業:1　🇯🇵国内:0　📰海外:2

## 🔴 標準化動向（3GPP / O-RAN / AI RAN Alliance / ITU / ETSI）

🔺 **SK Telecom joins O-RAN Alliance board**
   Mobile World Live | https://www.mobileworldlive.com/network-tech/sk-telecom-joins-o-ran-alliance-board/
   • O-RAN Allianceが12/16に発表。11/20の総会で次期2年の理事会選挙が完了し、SK Telecomが新たに理事入り
   • 議長はDeutsche TelekomのThomas Lips氏が続投
   • SKTのTakki Yu氏は、SMOと6Gでの業界連携、仮想化、接続とAIサービスを両立するAI-native RANへの移行を推進する方針

・ **Inside the 6G RAN architecture: what carries over from 5G and what's new**
   Ericsson Blog | https://www.ericsson.com/en/blog/2026/12/inside-the-6g-ran-architecture-what-carries-over-from-5g-and-whats-new
   • 12/21掲載。Ericssonの標準化担当者が3GPPの6G RAN検討状況を解説（ベンダー視点）。検討は2027年Q2に完了予定
   • 6G基地局aNBはgNBと同じ論理構造を継承。aNB間はXa、コア間はHaインタフェースで接続
   • AI/MLのデータ収集基盤はRANとOAMを接続し、モデルのライフサイクルはOAMが管理。ISACとMRSSも導入

## 📄 論文・技術文書（IEEE Xplore等）

・ **Control-Compute Governance in Agentic AI-RAN: AI Agents as Both Controllers and Workloads**
   著者😎：Le Xia, Rose Qingyang Hu, Yuan Zhou, Haijian Sun
   arXiv | https://arxiv.org/abs/2610.04578
   • 10/3初投稿、12/16に改訂版（v2）公開。以下の数値は初版で確認したもの
   • LLMエージェントとPHY処理が同一GPUを共用すると、連続推論時にLDPC復号時間が約8倍（約175µs→約1.4ms）に悪化
   • 計算資源とgNB制御を連携させる「control-compute contract」を提案。シミュレーションで時間超過スロットを最大20.7%から0.9%未満に抑制

・ **AION: Agentic Intent-Driven Orchestration for AI-Native 6G**
   著者😎：Dani Termaat, Marios Avgeris, Chrysa Papagianni
   arXiv | https://arxiv.org/abs/2612.30927
   • 12/18投稿、IEEE Networkへ投稿中。顧客・サービス提供者・網運用者のインテントを調停する6G向けエージェント型オーケストレーション
   • 推論はエージェント、実行は既存の管理基盤が担う分離構成。RAN単体ではなく網全体の管理が対象
   • 6G-Benchで140億パラメータのモデルが正答率84.1%となり、4,000億級と同等（要旨ベースの要約）

## 🏢 企業プレスリリース（NVIDIA / T-Mobile / SoftBank）

🔺 **AT&T Achieves Open RAN Goal, Building a More Flexible Network**
   企業名🏢：AT&T
   AT&T Newsroom | https://about.att.com/story/2026/att-achieves-open-ran-goal.html
   • 12/16発表の公式リリース（関連報道は12/18版以降で既報）。無線トラフィックの70%がopen-capable基盤上で稼働し、2023年12月に掲げた目標を達成
   • 1Finity製無線機がEricssonの自動化基盤（EIAP）上で一般提供段階に到達。EdgeIQ rAppでフロントホール性能を一元監視
   • 600MHz帯の新無線機はEricssonとNokiaが供給。Cloud RANと自動化をAI・6Gへの基盤と位置づけ

## 🇯🇵 日本語メディア

（本日の新規記事なし）

## 📰 業界・一般メディア（英語）

・ **Can AT&T's Open RAN Milestone Boost Its Wireless Network Performance? - Yahoo Finance**
   メディア名📰：Yahoo Finance（Zacks配信）
   Yahoo Finance（Google News経由） | https://news.google.com/rss/articles/CBMikgFBVV95cUxPMTlic1kyZ1NTejAza05peC1wWkhzZzVBZWw1M2xjSW5GbC1sTUhSSlYxbWFfS2YzZnFtbTFLN1J1ZVhwYlRuWmo0V19veFdFVnZXQnRuUEw4QklVV1oyT1VicndFTkJULXZyQnMyTlVHSmtfWkJYajB0VzcxaUkxeFh0MUluWFEwYjNOallJZENrUQ?oc=5
   • 12/19・12/20版で既報のZacks記事の別転載。AT&TのOpen RAN 70%達成を投資家向けに解説（同一記事のTradingView転載版で内容確認）
   • 競合比較では、VerizonはSamsungのvRANやEricssonのAI活用RAN自動化を採用
   • T-MobileはNokia・NVIDIAとのAI-RANを、試験室から実トラフィックを運ぶ商用網へ移行

・ **The week in AI-native telco (12-18 Dec 2026)**
   メディア名📰：TelecomTV
   TelecomTV | https://www.telecomtv.com/content/ai/the-week-in-ai-native-telco-12-18-dec-2026-56911/
   • 12/21掲載の週次まとめ。SoftBankの「AI INNOVENDOR」、Samsung×KDDIのAIネイティブOpen RANなどを紹介（いずれも既報）
   • AmdocsはRAN自動化製品に、省電力・トラフィック制御・セル停止補償を担うNVIDIAベースのエージェントを追加
   • GSMAのOpen Telco AIはAT&T開発の通信特化オープンモデル4種「OTel 2.5」を公開
