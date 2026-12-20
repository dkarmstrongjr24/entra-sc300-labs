# Lab 01: Users and groups

**Ticket:** HR-104 (requester: HR) — onboard two new Sales hires and give them Sales group access
**Goal:** Create and manage users and groups from the Azure CLI
**SC-300 area:** Implement and manage user identities
**Status:** Done (Dec 20, 2026)

## Why it matters
New hires need accounts and the right group access on day one. Group-based access means permissions follow the role, not the person, so onboarding and offboarding stay consistent.

## Summary (in my words)
I created two new users and a group and added them to the SG-Sales-Team group while following least privilege. I verified the work and tested my User Administrator account to make sure it had no gaps that would give it elevated permissions. The biggest thing I learned is to verify every change I make so there aren't any security mistakes or gaps.

## Prerequisites
- Entra ID test tenant (Free tier)
- Azure CLI, signed in as the everyday admin account (User Administrator only, MFA on), not the break-glass account
- `az login --tenant <tenant>.onmicrosoft.com --allow-no-subscriptions`

## Steps

**1. Confirm who I am and set session variables**
```bash
az ad signed-in-user show --query userPrincipalName -o tsv
DOMAIN="<tenant>.onmicrosoft.com"
echo -n "Temp password: "; read -s TEMP_PW; echo   # hidden: not on screen, not in shell history
```

**2. Create the users** (forced password change, so only the user ever knows their real password)
```bash
az ad user create \
  --display-name "Alex Rivera" \
  --user-principal-name "alex.rivera@$DOMAIN" \
  --password "$TEMP_PW" \
  --force-change-password-next-sign-in true \
  --query "{name:displayName, upn:userPrincipalName, id:id}" -o table
# Repeated for Sam Chen (sam.chen@$DOMAIN)
```

**3. Create the security group**
```bash
GROUP_ID=$(az ad group create \
  --display-name "SG-Sales-Team" \
  --mail-nickname "sg-sales-team" \
  --description "Sales team access group (HR-104)" \
  --query id -o tsv)
```

**4. Add members by object ID** (IDs never change; names can be renamed or duplicated)
```bash
ALEX_ID=$(az ad user show --id "alex.rivera@$DOMAIN" --query id -o tsv)
SAM_ID=$(az ad user show --id "sam.chen@$DOMAIN" --query id -o tsv)
az ad group member add --group "$GROUP_ID" --member-id "$ALEX_ID"
az ad group member add --group "$GROUP_ID" --member-id "$SAM_ID"
```

**5. Remove the secret from memory**
```bash
unset TEMP_PW
```

## Verify
```bash
az ad group member list --group "$GROUP_ID" \
  --query "[].{name:displayName, upn:userPrincipalName}" -o table
```
Both Alex Rivera and Sam Chen are listed.

## Break-it test: does least privilege hold?
Goal: prove the User Administrator account can't tamper with the Global Admin (break-glass) account.

| Attempt (as User Admin, on the Global Admin) | Result | Why |
|---|---|---|
| Change `displayName` | **Allowed** | Display name is a *basic* property. Any User Admin can change it, even on a Global Admin. (Reverted.) |
| Set `accountEnabled` to `true` (already true) | No error | Likely treated as a no-op since nothing changed. Not a valid test. |
| Change `mobilePhone` (sensitive property) | **403 Authorization_RequestDenied** | User Admin can't change sensitive properties on privileged roles. |

```bash
az rest --method PATCH \
  --url "https://graph.microsoft.com/v1.0/users/$BG_ID" \
  --headers "Content-Type=application/json" \
  --body '{"mobilePhone": "+1 555 0100"}'
# Forbidden: Insufficient privileges to complete the operation.
```

Takeaway: Entra protects *sensitive* actions on privileged accounts (password, UPN, phones, alternate emails, enable/disable, delete), not every property. A silent command isn't proof of success *or* failure, so verify the actual state.

## What I learned
- Verify every change. A command that returns nothing isn't proof it did what I expected.
- Least privilege in Entra is property-level: User Admin is blocked from sensitive changes on admins, but basic attributes are still editable.
- Keep secrets out of the screen, shell history, and repos (`read -s`, `unset`, forced password change).
- In production, each user gets a unique temporary password (or a Temporary Access Pass) so one leak can't open several accounts.

## Architect's questions
- **Source of truth:** HR owns who joins. In a real company, the HR system provisions accounts automatically via SCIM. Here it's done by hand to learn the pieces.
- **Policy decision / enforcement (PDP/PEP):** Entra's role model decides what the admin may do, and Microsoft Graph enforces it on every request (the 403).
- **Failure / break-glass:** The break-glass Global Admin is kept separate, and the everyday admin can't take it over through sensitive changes.
- **Blast radius:** If the everyday admin is compromised, the attacker gets User Admin, not Global Admin. Temp passwords are never stored.
- **Tradeoff:** Temp passwords are simple but riskier. Temporary Access Pass and passwordless are safer but take more setup.

## Clean up
Users and group stay in the tenant for later labs (Conditional Access, access reviews).
```bash
# If needed:
# az ad group delete --group "$GROUP_ID"
# az ad user delete --id "alex.rivera@$DOMAIN"
# az ad user delete --id "sam.chen@$DOMAIN"
```
