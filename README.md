# Taylor — AI Calling for Property & Small Business (iOS)

**Taylor** is a production **Flutter** iOS product: B2B voice AI for property managers and small businesses. Automated negotiation / outreach calls, tenant or company context on every call, savings tracking, and a dual-theme SaaS-style dashboard.

> **Note:** This repository is a **public product showcase**. Full application source, API keys, and backend secrets remain private (App Store / production).

## What it demonstrates

| Area | Implementation |
|------|----------------|
| Mobile | Flutter / Dart, go_router, dual light/dark theme, polished PropTech UI |
| Voice AI | **VAPI** agent with per-call context (tenant/company/payment fields) |
| Backend | **Firebase** + secure call orchestration pattern (secrets server-side) |
| Product | Campaign-style workflows, history/metrics, iOS App Store pipeline |

## Architecture (high level)

```
Flutter app (Taylor)  →  Cloud backend  →  VAPI  →  outbound calls
        │
  tenant / company context
  injected per call
```

Same professional pattern as [RYAN](https://github.com/Mr-n-MrsDePot/ryan): mobile client never holds voice-AI private keys.

## Stack

`Flutter` · `Dart` · `VAPI` · `Firebase` · `go_router` · `iOS` · `App Store Connect` · PropTech / B2B SaaS UX

## Related

- [RYAN](https://github.com/Mr-n-MrsDePot/ryan) — consumer AI calling assistant  
- [Portfolio site](https://mr-n-mrsdepot.github.io/portfolio/)  
- Profile: [Mr-n-MrsDePot](https://github.com/Mr-n-MrsDePot)