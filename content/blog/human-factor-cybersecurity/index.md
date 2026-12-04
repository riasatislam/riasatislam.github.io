---
title: "Why People Are Still the Weakest Link in Cybersecurity"
seo:
  title: "The Human Factor in Cybersecurity | Social Engineering"
date: 2026-12-04
slug: "human-factor-cybersecurity"
url: "/blog/human-factor-cybersecurity/"
authors:
  - admin
summary: "What breach data, the Bybit theft and the move to post-quantum cryptography reveal about social engineering and the decisions that keep people safe."
description: "What breach data, the Bybit theft and the move to post-quantum cryptography reveal about social engineering and the decisions that keep people safe."
image:
  alt_text: "The Human Factor. A hand pauses over a smartphone with an approval symbol."
newsletter_signup: true
tags:
  - Cybersecurity
  - Social Engineering
  - Post-Quantum Cryptography
  - AI
  - Human-Computer Interaction
categories:
  - Cybersecurity
draft: false
---

In February 2025, people authorised to move funds for the cryptocurrency exchange Bybit approved what appeared to be a routine transfer. The wallet interface misrepresented the transaction. The FBI attributed the theft of about $1.5 billion in digital assets to North Korea. What interests me, as someone who studies how people use technology, is the decision the signers thought they were making. The system received a valid approval from the people authorised to give it.[^bybit]

## How often does an attack come down to people?

Verizon found a human element in **62% of the confirmed breaches** it studied for its 2026 report. Social engineering specifically accounted for **16%**, making it the third most common breach pattern. Exploitation of software vulnerabilities was the leading initial entry point, at **31%**. Those figures answer different questions. An incident can begin with a software flaw and culminate in a loss because someone was misled.[^verizon]

The financial impact is harder to overlook. In the first half of 2026, phishing, social engineering and transfer fraud accounted for **85.3% of incurred losses in cyber insurer Resilience’s own portfolio**. Mandiant’s investigations give us another view. Voice phishing was the second most common initial access method it observed in 2025, at **11%**, ahead of email phishing at **6%**. If your security training mostly covers suspicious emails, think about what it prepares someone to do when the phone rings.[^resilience][^mandiant]

In the October 2026 Binance breach, the company said a fake job interview gave attackers access to an engineer’s work computer. At MGM Resorts in 2023, reporting pointed to impersonation at the IT helpdesk. MGM estimated a hit of about $100 million to a measure of quarterly operating earnings. In each case the moment that mattered looked like an ordinary interaction. An interview candidate expects a task. A helpdesk worker expects someone to need their account back.[^binance][^mgm]

## Why stronger cryptography still matters

On 2 December, the US National Security Agency called on operators of national security systems to accelerate the move to post-quantum cryptography. Eight companies, including OpenAI, Anthropic, Microsoft, Google, Apple and Cloudflare, backed a faster transition. US agencies said recent discoveries disclosed by AI companies affect some cryptography already in use. Their public assessment put the findings short of an immediate, widespread threat.[^pqc]

Cloudflare shows why the work takes time. When it terminates TLS for a website, the browser’s secure connection ends at Cloudflare’s edge. As of 3 December, Cloudflare said **73% of browser connections to its network** already used post-quantum encryption. Those connections still used classical certificates to prove the website’s identity. Cloudflare brought its target for completing the transition forward from **2029 to 2027**.[^cloudflare]

## Why people are still the weakest link

Post-quantum cryptography is designed to protect against attacks on the maths that underpins encryption and digital signatures. An attacker who can persuade an authorised person to sign a transfer has another way to get a genuine signature. That route survives a cryptographic upgrade because it uses the authority we deliberately give people to do their jobs.

If you build software, pick a sensitive action such as resetting an account or approving a large payment. Ask what someone could get a legitimate user to do with the access they already have. Show approvers the action, the recipient and the amount. Give high-risk requests a way to be checked independently and make sure one hurried decision can be caught before it becomes irreversible.

If someone calls out of the blue and asks you to move money or approve a prompt in your banking app, hang up and contact your bank through the app or the number on your card. The app can be genuine and the caller can still be lying about what the approval will do.[^banking]

People remain the weakest link because they hold the authority an attacker wants. We should give protecting their judgement the same urgency we give upgrading our cryptography. **If one convincing lie can turn a legitimate user into the person who carries out the attack, protecting that person’s ability to stop and check is part of securing the system.**

[^bybit]: FBI, [*North Korea Responsible for $1.5 Billion Bybit Hack*](https://www.fbi.gov/investigate/cyber/alerts/2025/north-korea-responsible-for-1-5-billion-bybit-hack), and Bybit, [*Security Incident Timeline*](https://www.bybit.com/en/learn/this-week-in-bybit/bybit-security-incident-timeline).
[^verizon]: Verizon, [*2026 Data Breach Investigations Report*, key findings](https://www.verizon.com/business/resources/T655/reports/2026-dbir-data-breach-investigations-report.pdf#page=12) and [initial access findings](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds).
[^resilience]: Resilience, [*2026 Midyear Cyber Risk Report* claims summary](https://cyberresilience.com/newsroom/press-release/resilience-claims-data-shows-human-error-drove-majority-of-cyber-losses-in-first-half-of-2026).
[^mandiant]: Mandiant, [*M-Trends 2026*, Executive Edition](https://cloud.google.com/security/resources/m-trends-executive-edition).
[^binance]: Binance, [*Binance Details Fake Job Interview Attack*](https://www.binance.com/en/square/post/11-09-2026-binance-firechat-binance-details-fake-job-interview-attack-and-unveils-security-overhaul-with-57-north-korea-linked-threats-blocked-this-year-386405742985504).
[^mgm]: Financial Times reporting via Ars Technica, [*A Phone Call to Helpdesk Was Likely All It Took to Hack MGM*](https://arstechnica.com/security/2023/09/a-phone-call-to-helpdesk-was-likely-all-it-took-to-hack-mgm/), and MGM Resorts, [5 October 2023 SEC filing](https://www.sec.gov/Archives/edgar/data/789570/000119312523251667/d461062d8k.htm).
[^pqc]: NSA, [post-quantum transition advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), [US agencies’ joint statement](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf), and [joint industry statement](https://openai.com/index/joint-statement-post-quantum-cryptography/).
[^cloudflare]: Cloudflare, [*Cloudflare Will Be Fully Post-Quantum in 2027*](https://blog.cloudflare.com/project-quantum-leap/).
[^banking]: Take Five to Stop Fraud, [*Protect Yourself*](https://www.takefive-stopfraud.org.uk/protect-yourself/).
