# Lab 02: SAML single sign-on

**Ticket:** APP-201 (requester: Sales) — give Sales staff single sign-on to a new web app
**Goal:** Connect a SaaS app to Entra ID with SAML SSO and control who can get in
**SC-300 area:** Plan and implement workload identities (enterprise app SSO)
**Status:** Done (Dec 21, 2026)

## Why it matters
Without SSO, every app keeps its own passwords, and offboarding means hunting through every app. With SAML SSO, the app trusts Entra to sign people in, so MFA, password rules, and access removal happen in one place.

## Summary (in my words)
1. I created the enterprise app in Entra and set up Entra's side of the SAML trust: the app's Entity ID, its Reply (ACS) URL, and Entra's signing certificate.
2. I set up the app's side of the trust by giving it Entra's metadata (Entity ID, login URL, and public certificate), so it only accepts assertions signed by my tenant.
3. I assigned Alex Rivera to the app. When he opened it, the app sent him to Entra to sign in, and Entra sent back a signed assertion, so he got in without the app ever seeing his password. An unassigned user was blocked with AADSTS50105.

## How the login works (SP-initiated)
```
Alex's browser ──1. opens app──────────────▶ App (Service Provider)
      ◀──────2. redirect + SAML request──────
      ──3. sign in (password, MFA)─────────▶ Entra ID (Identity Provider)
      ◀──────4. signed SAML assertion────────
      ──5. POST assertion to ACS URL───────▶ App checks signature, Issuer, Audience → lets Alex in
```
The browser carries every message (front channel). The app and Entra never talk directly, and the app never sees Alex's password.

## Prerequisites
- Entra ID test tenant (Free tier: SAML SSO for gallery and non-gallery apps is included)
- Everyday admin account with **Cloud Application Administrator** (least role that can manage enterprise apps and SSO)
- Test user from Lab 01 (Alex Rivera)
- Test service provider: [IAM Showcase test SP](https://sptest.iamshowcase.com/) (the Microsoft Entra SAML Toolkit sample site was disabled when I ran this)

## Steps

**1. Grant the admin role (separation of duties)**
A Global Admin (not the everyday admin, and not the break-glass account) assigned **Cloud Application Administrator** to the everyday admin. An admin never grants himself power, and break-glass accounts are for emergencies only.

**2. Create the app**
Entra admin center > Enterprise apps > New application > Create your own application > *Integrate any other application you don't find in the gallery (Non-gallery)*. Name: `IAM Showcase Test SP`.

**3. Entra side of the trust**
Single sign-on > SAML > **Upload metadata file** (the SP's metadata XML). This fills in:
- **Identifier (Entity ID):** `IAMShowcase` — becomes the assertion's Audience
- **Reply URL (ACS):** `https://sptest.iamshowcase.com/acs` — the only place Entra will send the assertion

**4. App side of the trust**
Downloaded Entra's **Federation Metadata XML** (Entity ID, login URL, public signing certificate) and uploaded it to the test SP. It returned a unique SP-initiated login URL for my tenant.

**5. Assign access**
Users and groups > Add user/group > **Alex Rivera** (direct assignment; assigning a group requires Entra ID P1).

**6. Test**
Fresh private window > SP login URL > signed in as Alex (forced password change + Authenticator setup from security defaults).

## Verify
Alex landed on the app's protected page. The assertion showed:
- **NameID:** Alex's UPN (how the app knows who he is)
- **Issuer:** `https://sts.windows.net/<tenant-id>/` (my tenant specifically, not "Microsoft")
- **Audience:** `IAMShowcase` (so the assertion can't be replayed into another app)

![Alex federated into the app](screenshots/success-alex-federated.png)

## Break-it test: does assignment actually block?
My admin session carried into the test window, so the admin account (not assigned to the app) tried to sign in.

| Attempt | Result | Why |
|---|---|---|
| Unassigned user opens the app | **AADSTS50105** — blocked | *Assignment required* is on, so Entra refuses to issue an assertion. Even an admin role doesn't grant app access. |
| Assigned user (Alex) opens the app | **Signed in** | Entra authenticated him and issued a signed assertion. |

![AADSTS50105 for an unassigned user](screenshots/break-it-aadsts50105-unassigned.png)

Takeaway: Entra makes the access decision before the app ever sees the user. Read the error closely: it names the signed-in user, which showed the wrong account was in use.

## What I learned
- SAML trust is a two-way metadata exchange: Entra needs the app's Entity ID and ACS URL; the app needs Entra's Entity ID, login URL, and public cert.
- The signing cert expires (about 3 years). If nobody rolls it over, SSO breaks for everyone at once, so it needs an expiry alert.
- The public cert is safe to share; only Entra holds the private key that signs assertions.
- Apps that depend on an outside service can disappear (the sample SP I planned to use was disabled), so check the SP side when SSO breaks.
- Remove apps you no longer use. Every app is a trust relationship.

## Architect's questions
- **Source of truth:** Entra holds the identity and the access list (assignments). The app holds no passwords.
- **Policy decision / enforcement (PDP/PEP):** Entra decides (authenticates, checks assignment, issues the assertion). The app enforces by validating signature, Issuer, and Audience before letting anyone in.
- **Failure / break-glass:** If Entra or the signing cert fails, nobody gets into the app. Mitigate with cert expiry alerts and a documented rollover; keep a break-glass path for Entra itself.
- **Blast radius:** Each SAML app gets its own signing cert in Entra, so a stolen key could forge logins to that app, as any user. Cloud Application Administrator can change SSO settings and certs on every app, so that role needs MFA and few holders.
- **Tradeoff:** Central control (one place for MFA and offboarding) versus one dependency (if Entra is down, every SSO app is down).

## Clean up
The app stays for later labs (Conditional Access, claims). To remove: Enterprise apps > IAM Showcase Test SP > Properties > Delete.
