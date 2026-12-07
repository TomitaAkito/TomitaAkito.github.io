---
title: "卒業アルバム用Video Clip自動生成の一手法"
published: true   # false->非公開
hidden: false   # true->一覧・Homeから隠蔽
title_en: "A Method for Automatically Generating Video Clips for Graduation Albums"
icon: /assets/img/research/videoclips/icon.png
color_from: "#ff7a30"
color_to: "#f59e0b"
year: 2027
order: 2
period: "2025-2026年度"
status: "修士研究"
keywords: [卒業アルバム, 自動生成, Video Clips, 画像処理, 音声解析]
tags: [卒業アルバム, 自動生成, 画像処理]
summary: "デジタル卒業アルバムに掲載する動画(ビデオクリップ)を、視覚的特徴と音声情報の統合により自動で生成する手法です。"
# links:
#   - label: "Researchmap"
#     url: "https://researchmap.jp/akitotomita"
---

<figure>
  <img src="/assets/img/research/videoclips/abstract-img.png" alt="VideoClip自動生成の一手法 研究概要">
  <figcaption>研究概要</figcaption>
</figure>

## 概要

近年、スマートフォンなどのデジタル卒業アルバムが普及しています。これにより、従来よりも多くの画像や動画像を掲載できるようになりましたが、デザイナーが数十分の動画像から手動で印象的な場面を編集・抽出しているため、多大な時間と労力を要します。
そこで本研究では、視覚的特徴および音声情報を用いてビデオクリップを生成します！

本手法では、視覚的特徴に基づく被写体の抽出・グループ化に加え、音声情報解析（発話区間推定・音声イベント検出）と視覚的余韻を考慮した適応型アンカー拡張方式を用います。これにより、会話の途中切断を防ぎつつ、笑顔や拍手・歓声などの盛り上がりやその場の雰囲気を含んだ自然なビデオクリップの自動生成を実現します。

## 背景と目的

近年、スマートフォンなどで閲覧・共有できるデジタル卒業アルバムが普及しています。これにより、従来の紙媒体と比べて多くの写真や動画像を掲載し、生徒一人ひとりに合わせたアルバムを作成できるようになりました。一方で、映像制作や従来の動画像要約技術には以下のような課題がありました：

- **手動編集の負担**：デザイナーが数十分の動画像から印象的な場面を手動で選択・編集する必要があり、多大な時間と労力を要する
- **時間的一貫性の欠如**：従来のハイライト自動生成手法の多くは重要度の高い短い区間を単純に結合するため、場面が頻繁に切り替わり、出来事の前後関係やその場の雰囲気・余韻が損なわれる
- **視覚情報のみによる限界**：人物検出や表情認識といった視覚的解析のみでは、発話の途中で動画が不自然に切断されたり、拍手や歓声などの音声に基づく盛り上がりを十分に捉えきれない

そこで本研究では、<span class="marker">視覚的特徴に基づく被写体群抽出</span> と <span class="marker">発話区間推定・音声イベント検出</span> を統合し、さらに <span class="marker">視覚的余韻を考慮した適応型アンカー拡張方式</span> を導入することで、時間的一貫性と自然な区切り・盛り上がりを両立した卒業アルバム用 Video Clips の自動生成を目指します。

## 提案手法・システム構成

<div class="callout">
  <span class="callout-icon">💡</span>
  <div class="callout-content">
    <div class="callout-title">補足</div>
    <p>ここでは提案手法について大まかに紹介しているため、詳細な数式やパラメータ設定については、各発表論文をご覧ください。</p>
  </div>
</div>

提案手法では、入力された動画像に対して **被写体群抽出** と **ビデオクリップ生成** の2段階の処理を施します。
ここでは、被写体群抽出を(1)、ビデオクリップ生成を(2)(3)(4)に分けて解説します。

### 1. 被写体群の抽出
動画像内から人物を検出し、顔特徴量や骨格情報を用いて動画全体で人物を特定・追跡します。その後、登場時間や動き・奥行き・顕著性（注目度）をもとに背景人物などを除外し、まとまりのある <span class="marker">被写体グループを抽出</span> します。

### 2. 視覚・音声情報の解析
抽出した被写体グループに対して表情スコアを算出するとともに、音声から拍手・歓声・笑い声といった <span class="marker">音声イベントを検出</span> します。また、音源分離と音声認識により人の声を抽出し、正確な発話区間を推定します。

### 3. 評価スコアの算出
注目度・表情・音声イベントを統合して各場面の評価スコアを算出します。この際、カメラの直前を横切る人物などが過大に評価されないよう、画面占有率や大きさに基づくペナルティによって不自然な区間の抽出を抑制します。

### 4. 抽出箇所の決定と出力
発話の途中で不自然に途切れないように調整しながら、全探索と適応型アンカー拡張の2つの方式を使い分けて7〜13秒の印象的な区間を決定し、会話の区切りと <span class="marker">視覚的余韻</span> を保ったビデオクリップを出力します。

## デモ・成果

一連の処理により、会話が途中で途切れることなく、笑顔や拍手などの印象的な見せ場と余韻を含んだ **7秒〜13秒のビデオクリップ** を自動で出力できます。

<!-- 【追記してください】出力例の画像やデモ動画、評価実験の結果などをここに追加できます -->

また、本手法の要素技術の一部（物体検出・表情検出・深度推定・顕著性マップ・オプティカルフロー）をブラウザ上でリアルタイムに体験できるデモページは <a href="{{ '/video-demo.html' | relative_url }}">こちら（Video Demo）</a> からお試しいただけます。

## 発表・業績

### 国際会議
- **Akito Tomita**, Koichi Nishimura, Nobutaka Hayama, Masahiro Oga, Yuta Muraki, "A Method for Automatically Generating Video Clips for Graduation Albums Based on Speech Activity Detection and Audio Event Detection", In Proceedings of the International Workshop on Advanced Image Technology 2027 (IWAIT 2027), (2027), to appear. [[学会サイト ↗](https://iwait.online/)]
- **Akito Tomita**, Koichi Nishimura, Nobutaka Hayama, Masahiro Oga, Yuta Muraki, "A Method for Automatically Generating Video Clips for Graduation Albums Based on Subject Extraction and Grouping", In Proceedings of the 2026 IEEE 15th Global Conference on Consumer Electronics (GCCE 2026), (2026). [[学会サイト ↗](https://www.ieee-gcce.org/2026/index.html)] [[大学ニュース ↗](https://www.oit.ac.jp/news/media/media20261106.html)]
- **Akito Tomita**, Koichi Nishimura, Nobutaka Hayama, Masahiro Oga, Yuta Muraki, "A Method for Automatically Generating Video Clips for Graduation Albums Using Visual Features and Appearance Times", In Proceedings of the NICOGRAPH International 2026, (2026). [[学会サイト ↗](https://www.art-science.org/nicograph/nicoint2026/)]

### 国内学会・研究発表会
- **冨田 暁翔**，西村 晃一，村木 祐太，“視覚的余韻を考慮した適応型アンカー拡張方式に基づく卒業アルバム用Video Clips自動生成の一手法”，情報処理学会 第89回全国大会 講演論文集，(2027)，to appear．
- **冨田 暁翔**，西村 晃一，葉山 恒生，大賀 将弘，村木 祐太，“発話区間推定と音声イベント検出に基づく卒業アルバム用Video Clips自動生成の一手法”，関西医科大学・大阪工業大学 第1回合同研究発表会，(2026)．[[大学トピックス ↗](https://www.oit.ac.jp/news/topics/l6l89f0000001zdc.html)]
- **冨田 暁翔**，西村 晃一，村木 祐太，“被写体抽出とグループ化に基づく卒業アルバム用Video Clips自動生成の一手法”，2026年度 第54回 画像電子学会年次大会，(2026)．[[学会サイト ↗](https://www.iieej.org/annualconf/2026nenji-top/)]
- **冨田 暁翔**，西村 晃一，村木 祐太，“顕著性と登場時間を考慮した被写体抽出に基づく卒業アルバム用Movie Clipの一手法”，情報処理学会 第88回全国大会 講演論文集，(2026)．[[論文・大会情報 ↗](https://www.ipsj.or.jp/event/taikai/88/WEB/data/pdf/6Y-02.html)]


