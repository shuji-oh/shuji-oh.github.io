---
layout: archive
title: "CV（日本語）"
permalink: /cvjp/
author_profile: true
redirect_from:
  - /portfolio/
---

{% include base_path %}

[English version]({{ base_path }}/cv/)

職歴
======
* 2025年10月 - 現在: セキュリティコンサルタント
  * アマゾン ウェブ サービス ジャパン合同会社
  * 業務内容: エンタープライズのお客様へのセキュリティアドバイザリー。ID 連携・アクセス管理を中心に、AWS 上のセキュアなアーキテクチャ設計、コンプライアンス、脅威検知のベストプラクティス導入を支援

* 2023年4月 - 2025年9月: クラウドサポートエンジニア
  * アマゾン ウェブ サービス ジャパン合同会社
  * 業務内容: AWS のセキュリティ、アイデンティティ、コンプライアンスに関するサービスのサポートエンジニアリング（AWS IAM Identity Center における SAML / OIDC 連携のトラブルシューティング等）

* 2021年4月 - 2023年3月: 日本学術振興会 特別研究員（DC2）
  * 業務内容: 車載ネットワークセキュリティの研究

* 2020年10月 - 2021年3月: 非常勤講師, 奈良工業高等専門学校
* 2018年10月 - 2021年3月: システムエンジニア（パートタイム）, みなと観光バス株式会社

脆弱性・バグ報告／OSS 活動
======
* 2026年: XML 署名ライブラリ **[moov-io/signedxml](https://github.com/moov-io/signedxml)** の脆弱性 **[CVE-2026-113729](https://www.cve.org/CVERecord?id=CVE-2026-113729)** を発見・報告（[GitHub Security Advisory](https://github.com/moov-io/signedxml/security/advisories/GHSA-5588-rp99-5fjh), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113729)）
* 2026年: 自作の LLM エージェント駆動ファジングハーネスにより **[Google V8](https://v8.dev/)** のバグを発見・報告（TurboFan の Wasm GC 最適化で `any.convert_extern` が extern → any → extern の往復時に 1.5 などの小数を 1 に切り捨てる不具合）。修正案を提示し、V8 開発者により 1 行の修正が main に取り込まれた（[Issue 594572101](https://issues.chromium.org/issues/594572101), [CL 8939690](https://chromium-review.googlesource.com/c/v8/v8/+/8939690)）
* 2026年: **[Keycloak](https://github.com/keycloak/keycloak)** へのコントリビュート（[#40558](https://github.com/keycloak/keycloak/pull/40558)）

スキル
======
* ID 連携（認証認可）
  * 職務経験: SAML、OAuth 2.0、OpenID Connect（AWS IAM Identity Center）
  * 使用経験: Amazon Cognito、Okta Identity Engine、Keycloak
* クラウドセキュリティ
  * 職務経験: AWS セキュリティサービス
  * 使用経験: Microsoft Azure（Entra ID）
* 脆弱性・バグ探索
  * 使用経験: ファジング（LLM エージェント駆動のハーネスを含む）、脆弱性分析、協調的な脆弱性開示
* プログラミング
  * 職務経験: Python、C、JavaScript、Verilog HDL、Django
  * 使用経験: Go、C++、Java、Flask、Vue.js
* インフラ
  * 職務経験: AWS
  * 使用経験: Docker、Kubernetes (GKE)、MySQL、GitHub Actions
* 言語
  * 日本語（母語）、英語（Limited Proficiency）

資格
======
* Associate CISSP - Certified Information Systems Security Professional
* AWS Certified Security – Specialty
* AWS Certified Solutions Architect – Associate
* AWS Single Sign-On Subject Matter Expert

学歴
======
* 2023年 奈良先端科学技術大学院大学 先端科学技術研究科 博士後期課程修了
* 2020年 奈良先端科学技術大学院大学 先端科学技術研究科 博士前期課程修了
* 2018年 広島市立大学 情報科学科 卒業

出版物
======
車載ネットワークセキュリティに関する研究（2017〜2023年）

  <ul>{% for post in site.publications %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

研究助成金（科研費）
======
* 2021年4月 - 2023年3月: <b><a href="https://kaken.nii.ac.jp/grant/KAKENHI-PROJECT-21J10516/">車載ネットワークにおける電圧・遅延特性を用いた高精度・低コストな送信者識別手法</a></b>
  * 日本学術振興会 科学研究費助成事業（特別研究員奨励費）

コミュニティサービス
======
* Technical Program Committee Member
  * IEEE Global Conference on Artificial Intelligence and Internet of Things (GCAIoT), 2023
