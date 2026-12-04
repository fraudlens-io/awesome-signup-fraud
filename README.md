# Awesome signup fraud (2026)

Curated links for eng / T&S fighting **promo abuse**, **residential proxies**, and **disposable mail** — with honest gaps called out.

> Maintained by [FraudLens](https://fraudlens.io). PRs welcome for high-signal links (no pure affiliate dumps).

## Understand the problem

- [Detect residential proxies (DNS / live path)](https://fraudlens.io/blog/detect-residential-proxy-dns-leak.html)
- [IP lists vs live coherence](https://fraudlens.io/blog/residential-proxies-vs-ip-reputation.html)
- [What “DNS leak” means for fraud teams](https://fraudlens.io/blog/what-dns-leak-means-in-fraud-detection.html)
- [WebRTC + ECS signals](https://fraudlens.io/blog/webrtc-ecs-signals.html)
- **Hands-on lab:** [ICE vs HTTP exit](https://fraudlens.io/lab/webrtc/) (no API key)

## Policy without killing conversion

- [Challenge without killing conversion](https://fraudlens.io/blog/challenge-without-killing-conversion.html)
- [Shadow mode pilot](https://fraudlens.io/blog/shadow-mode-antifraud-pilot.html)

## Email reputation

- [EmailRep alternatives (2026)](https://fraudlens.io/blog/emailrep-alternatives-2026.html)
- [Migrate from EmailRep](https://fraudlens.io/blog/migrate-from-emailrep.html)
- [sublime-security/emailrep.io](https://github.com/sublime-security/emailrep.io) (historical)

## Open tools / OSS magnets

- [FingerprintJS](https://github.com/fingerprintjs/fingerprintjs) — device fingerprint (OSS → Pro)
- [BotD](https://github.com/fingerprintjs/BotD) — client bot hints
- [FraudLens examples](https://github.com/fraudlens-io/fraudlens-examples) — hang + assess + OpenAPI
- [FraudLens WebRTC lab](https://github.com/fraudlens-io/webrtc-dns-lab)

## APIs / commercial (know what they measure)

- IPQualityScore, MaxMind, SEON, Fingerprint Pro — lists / graphs / device id  
  Live DNS+ICE coherence is a different layer ([compare](https://fraudlens.io/compare/)).

## SDKs

```bash
npm i fraudlens-js
pip install fraudlens
```

## Contributing

Add a link only if it teaches a **signal or playbook**. No unpaid promo walls.
