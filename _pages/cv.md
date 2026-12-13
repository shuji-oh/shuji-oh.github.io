---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[日本語版 / Japanese version]({{ base_path }}/cvjp/)

Work experience
======
* Oct 2025 - Now: Security Consultant
  * Amazon Web Services Japan G.K.
  * Security advisory for enterprise customers, with a focus on identity federation and access management, secure architecture design on AWS, compliance, and threat detection.

* Apr 2023 - Sep 2025: Support Engineer
  * Amazon Web Services Japan G.K.
  * Support engineering for Security, Identity, and Compliance services, including troubleshooting SAML / OIDC federation with AWS IAM Identity Center.

* Apr 2021 - Mar 2023: JSPS Research Fellow (DC2)
  * Japan Society for the Promotion of Science
  * Research on in-vehicle network security.

* Oct 2020 - Mar 2021: Part-Time Lecturer, Nara College, National Institute of Technology
* Oct 2018 - Mar 2021: Part-Time System Engineer, Minatokankobus Inc.

Vulnerability & Bug Reports / Open Source
======
* 2026: Discovered and reported **[CVE-2026-113729](https://www.cve.org/CVERecord?id=CVE-2026-113729)** in **[moov-io/signedxml](https://github.com/moov-io/signedxml)**, an XML Signature library ([GitHub Security Advisory](https://github.com/moov-io/signedxml/security/advisories/GHSA-5588-rp99-5fjh), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113729)).
* 2026: Found a miscompilation bug in **[Google V8](https://v8.dev/)** (TurboFan Wasm GC: `any.convert_extern` truncated fractional numbers such as 1.5 to 1 in an extern → any → extern round-trip) with a custom LLM agent-driven fuzzing harness; reported it with a proposed one-line fix, which V8 engineers landed in main ([Issue 594572101](https://issues.chromium.org/issues/594572101), [CL 8939690](https://chromium-review.googlesource.com/c/v8/v8/+/8939690)).
* 2026: Contributor, **[Keycloak](https://github.com/keycloak/keycloak)** ([#40558](https://github.com/keycloak/keycloak/pull/40558)).

Skills
======
* Identity Federation
  * Professional experience: SAML, OAuth 2.0, OpenID Connect (AWS IAM Identity Center)
  * Experience: Amazon Cognito, Okta Identity Engine, Keycloak
* Cloud Security
  * Professional experience: AWS security services
  * Experience: Microsoft Azure (Entra ID)
* Vulnerability Discovery
  * Experience: fuzzing (including LLM agent-driven harnesses), vulnerability analysis, coordinated disclosure
* Programming
  * Professional experience: Python, C, JavaScript, Verilog HDL; Django
  * Experience: Go, C++, Java; Flask, Vue.js
* Infrastructure
  * Professional experience: AWS
  * Experience: Docker, Kubernetes (GKE), MySQL, GitHub Actions
* Languages
  * Japanese (native), English (limited proficiency)

Certificates
======
* Associate CISSP - Certified Information Systems Security Professional
* AWS Certified Security – Specialty
* AWS Certified Solutions Architect – Associate
* AWS Single Sign-On Subject Matter Expert

Education
======
* Ph.D. in Graduate School of Science and Technology, Nara Institute of Science and Technology, 2023
* M.E. in Graduate School of Science and Technology, Nara Institute of Science and Technology, 2020
* B.E. in Computer Science, Hiroshima City University, 2018

Publications
======
Research on in-vehicle network security (2017–2023).

  <ul>{% for post in site.publications %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Grants
======
* Apr 2021 - Mar 2023: <b><a href="https://kaken.nii.ac.jp/grant/KAKENHI-PROJECT-21J10516/">車載ネットワークにおける電圧・遅延特性を用いた高精度・低コストな送信者識別手法</a></b>
  * Grant-in-Aid for JSPS Fellows, Japan Society for the Promotion of Science

Community service
======
* Technical Program Committee Member
  * IEEE Global Conference on Artificial Intelligence and Internet of Things (GCAIoT), 2023
