# Privacy Policy — Together App

**Effective Date:** 2026-06-06
**Last Updated:** 2026-06-06

## 1. Introduction

Together ("the App", "we", "us", or "our") is a couples companion application that helps partners stay connected through a shared virtual room, AI-assisted messaging, and interactive features. This Privacy Policy explains what personal data we collect, how we use it, and your rights regarding your data.

Together is operated by an independent developer based in Malaysia. You can contact us at **khootaipping@gmail.com**.

**This App is intended only for users aged 18 or above.** By creating an account, you confirm that you are at least 18 years old.

## 2. Data We Collect

### 2.1 Account Data
- Email address
- Password (stored only as a cryptographic hash — we never see your plain-text password)
- Nickname
- Optional: gender, birthday, language preference

### 2.2 Profile and Couple Data
- Couple relationship link (the ID of your partner's account)
- Avatar selection and customization
- Room decorations, pets, and interaction history (interactions such as feeding, gifting, etc.)

### 2.3 Communication Data
- Chat messages exchanged between you and your partner
- Notes and reminders you create within the App
- AI character setup (nickname, personality description, conversation style samples you provide)
- Imported chat data — when you upload prior chat exports (WhatsApp, Facebook Messenger, or Instagram) to train your AI partner; these are parsed locally in your browser, only a distilled style profile is stored on our servers (not the original messages), and you can delete it at any time

### 2.4 Device and Technical Data
- Firebase Cloud Messaging (FCM) push notification token
- App version, OS version, device type (for crash diagnostics)
- IP address (collected by our backend provider for security and abuse prevention; not used for ad tracking)

### 2.5 In-App Purchase Data (Future, V1.1+)
- Google Play purchase order IDs and verification tokens
- We do **NOT** receive or store your credit card or payment details — these are processed entirely by Google Play.

### 2.6 Advertising Data (Future, V1.1+)
When AdMob advertising is enabled in a future version, Google AdMob may collect your Advertising ID for ad personalization and frequency capping. You can opt out at any time via your device's **Settings → Privacy → Ads → Reset Advertising ID** (Android) or by disabling Ads Personalization.

## 3. How We Use Your Data

We use your data to:
- Operate the App's core features (chat, shared room, partner linking, notes)
- Generate AI assistant responses based on your conversation context and personalization settings
- Deliver push notifications for new messages, reminders, and partner activity
- Provide customer support and respond to your inquiries
- Detect, prevent, and respond to abuse, fraud, and security incidents
- Comply with applicable legal obligations

**We do NOT sell your personal data to third parties.**

## 4. Third-Party Services

We rely on the following service providers. Each handles your data under its own privacy policy:

### 4.1 Supabase (Backend & Database)
We use [Supabase](https://supabase.com) to store account data, chat messages, room state, and notes. Our Supabase project is hosted on AWS infrastructure in the **Asia Pacific (Singapore)** region.

### 4.2 DeepSeek (AI Chat)
We use [DeepSeek](https://www.deepseek.com) as our AI language model provider. When you chat with your AI partner character, your message and a window of recent conversation context are sent to DeepSeek's servers, which are located in **mainland China**, to generate the AI reply.

**Important — international transfer notice:** Because DeepSeek's servers are in China, your AI chat data crosses borders when AI replies are generated. By using the AI chat feature, you consent to this international transfer. If you do not wish your messages to be processed by DeepSeek, please do not use the AI chat features.

### 4.3 Cloudflare R2 (Content Delivery)
We use [Cloudflare R2](https://www.cloudflare.com/products/r2/) to deliver static assets (character images, room decorations, pet animations). This service does not receive your personal data — only generic, anonymous file requests.

### 4.4 Firebase Cloud Messaging (Push Notifications)
We use Google's [Firebase Cloud Messaging](https://firebase.google.com/products/cloud-messaging) to deliver push notifications. FCM receives your device token and the notification payload (sender, preview text). Subject to Google's [privacy policy](https://policies.google.com/privacy).

### 4.5 Google Play Billing (Future)
For in-app purchases (V1.1+), transactions are processed entirely by Google Play Billing. We receive only purchase confirmations and order IDs.

### 4.6 Google AdMob (Future)
When AdMob is enabled (V1.1+), Google AdMob will deliver advertisements in accordance with its [own privacy policy](https://policies.google.com/privacy).

## 5. International Data Transfers

Your data may be processed and stored in the following jurisdictions:
- **Singapore** (Supabase / AWS) — primary account and chat database
- **Mainland China** (DeepSeek) — AI chat content only, transiently for response generation
- **United States** (Firebase, Cloudflare control plane) — push notifications and asset metadata

By using the App, you consent to these international data transfers. We rely on the contractual commitments of our service providers to protect your data.

## 6. Data Retention

We retain your account data for as long as your account is active. When you delete your account:
- All your personal data, messages, notes, and chat history are **permanently deleted** within 30 days.
- Backups containing your data are purged in the next rotation cycle (typically within 90 days).
- Anonymized aggregate statistics that cannot identify you may be retained for service improvement.

To delete your account, open the App and go to **Settings → Delete Account**.

## 7. Your Rights

Depending on your jurisdiction (e.g., Malaysia PDPA 2010, EU GDPR, California CCPA), you may have the following rights:

- **Access** — Request a copy of the personal data we hold about you
- **Correction** — Update inaccurate or outdated information through the App's profile settings or by emailing us
- **Deletion** — Delete your account and personal data through the in-app Delete Account flow
- **Portability** — Receive a machine-readable copy of your data by emailing us
- **Withdrawal of consent** — Stop using AI features at any time

To exercise any of these rights, contact us at **khootaipping@gmail.com**. We respond within 30 days.

## 8. Data Security

We protect your data with:
- HTTPS/TLS encryption for all data in transit
- Password hashing — plaintext passwords are never stored
- Row-level security (RLS) on database tables — couples cannot access other couples' data
- Asymmetric JWT (ES256) for session authentication
- Regular review of third-party providers' security posture

No system is 100% secure. If a data breach occurs that affects your data, we will notify you within 72 hours via in-app notification and/or email, as required by applicable law.

## 9. Children

Together is **strictly for users 18 years and older**. We do not knowingly collect data from children under 18. If we discover that we have collected data from a person under 18, we will delete it immediately.

If you believe that a child has provided us with personal data, please contact us at **khootaipping@gmail.com** and we will take prompt action.

## 10. Changes to This Policy

We may update this Privacy Policy from time to time. The "Last Updated" date at the top will reflect any changes. For significant changes, we will notify you via in-app notice or email before the changes take effect.

Your continued use of the App after changes are posted constitutes acceptance of the updated policy.

## 11. Contact Us

For questions about this Privacy Policy or how we handle your data:

- **Email:** khootaipping@gmail.com
- **Country:** Malaysia
