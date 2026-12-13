# Satark — an on-device scam checker for UPI payments

> **"Is this a scam?"** Share any suspicious message, screenshot, link or QR code to Satark and get a clear answer in seconds. It runs entirely on your phone, works offline, and never uploads your messages.

**Track:** FinTech and Commerce · **Team:** solo · **Status:** idea stage (Round 1), prototype in progress

---

## The problem

*"Your KYC is expiring, update now or your account will be blocked."*

Most of us ignore messages like this. But for people who started using UPI recently, or for our parents and grandparents, they look real. Fake KYC alerts, "digital arrest" threats, fake refund QR codes and spoofed bank messages all work the same way: create panic, then push the person to pay or share an OTP. By the time a bank steps in, the money is usually gone.

The few tools that check messages for scams send your text to their servers. That means uploading private bank SMS to a third party, which is exactly what people should *not* be doing.

## Who it's for

- **People new to UPI** who can't yet tell a real bank message from a fake one
- **Older users**, and the family members who end up helping them
- **Small shopkeepers** who accept QR payments all day and get targeted with fake "payment received" and refund tricks

## What Satark does

### 1. Share to check
Got a suspicious SMS, WhatsApp message, link or screenshot? Share it to Satark from the Android share menu, the same way you'd share a photo. No copying and pasting, and no switching apps.

### 2. Scan to check
About to pay a QR code? Scan it with Satark first. It decodes the UPI payment link and flags:
- "Refund" or "receive money" QRs that actually **take** money from you
- Payee names that don't match who you think you're paying
- UPI IDs that look suspicious

### 3. A clear verdict, with reasons
Satark answers **Safe**, **Suspicious** or **Scam**, and shows exactly why:

| Red flag | Example |
|---|---|
| Asks for an OTP or PIN | "Share the OTP to complete verification" |
| Threat or urgency | "Your account will be blocked in 2 hours" / "arrest warrant issued" |
| Fake or look-alike link | `sbi-kyc-update.xyz` instead of the bank's real website |
| Impersonation | Claims to be a bank, police, courier or government department |
| Payment trick | A "refund" that is actually a collect request |

### 4. Spoken verdict
The result can be read aloud in **Hindi or English**, for people who aren't comfortable reading long text on a phone.

## How it works

```mermaid
flowchart LR
    A[Suspicious SMS, WhatsApp,<br/>link or screenshot] -->|Share menu| C
    B[QR code] -->|Camera scan| C
    C[Read the content<br/>ML Kit text recognition<br/>+ barcode scanner] --> D
    D[On-device check<br/>small AI model<br/>+ scam-pattern rules] --> E
    E[Verdict<br/>Safe / Suspicious / Scam<br/>+ red flags] --> F[Spoken in<br/>Hindi or English]
```

Everything in this diagram happens **on the phone**. There is no server, no account and no upload.

## Why the phone is central

| Phone capability | What Satark uses it for |
|---|---|
| **Camera** | Scanning QR codes; reading text from screenshots |
| **On-device AI** | Deciding whether the content is a scam, locally and privately |
| **Voice** | Reading the verdict aloud in Hindi or English |
| **OS integration** | Android's share menu: one tap from wherever the scam arrives |

Because nothing leaves the device, Satark **works in airplane mode** and your bank messages stay private. When the content is about your money, that privacy matters.

## Tech stack

| Part | Tool |
|---|---|
| App | Android (Kotlin) |
| Text from screenshots | Google ML Kit Text Recognition (on-device) |
| QR decoding | Google ML Kit Barcode Scanning (on-device) |
| Scam check | Small on-device classifier (TensorFlow Lite), or Gemini Nano on supported phones, combined with rule checks for UPI IDs, links and scam phrases |
| Spoken verdict | Android Text-to-Speech |

## Prototype demo plan

The prototype will be demoed live **with the phone in airplane mode**, to show that it really runs on the device:

1. A fake KYC SMS is shared to Satark and flagged as a **Scam**, with the red flags highlighted.
2. A tampered "refund" QR code is scanned and caught **before** any payment.
3. The warning is spoken aloud in Hindi.

## Build plan (prototype round, Dec 16–20)

| Day | Goal |
|---|---|
| Day 1 | Android project, share-menu entry, camera QR scanning |
| Day 2 | Text from screenshots, UPI link parsing, rule-based red flags |
| Day 3 | On-device model for scam classification, verdict screen |
| Day 4 | Hindi/English spoken verdict, polish the UI |
| Day 5 | Test with real-world scam examples, record demo, buffer |

## What's next

- **Automatic checks:** flag suspicious incoming messages without the user having to share them
- **More Indian languages** for both reading and speaking
- **Community reports:** let users report new scam patterns without sharing personal data

## Privacy

Satark is built on one rule: **your messages never leave your phone.** No account, no server, no analytics on message content.

---

*Built solo for the iQOO Builders Cup 2026, FinTech and Commerce track.*
