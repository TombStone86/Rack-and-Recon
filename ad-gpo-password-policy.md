# Enforcing a Password Policy in Active Directory with Group Policy

## Objective

Build and verify a working password policy in a home-lab Active Directory domain: create a Group Policy Object (GPO), link it correctly, and confirm it's actually enforced on a domain-joined client — not just configured, but proven to work.

## Lab Environment

- **Domain controller:** Windows Server 2022, running the domain
- **Domain-joined client:** Windows 11 machine
- **Test account:** a standard (non-admin) domain user

## Setup Steps

### 1. Create and Link the GPO

In Group Policy Management Console (GPMC), right-clicked the organizational unit (OU) holding the test user → **"Create a GPO in this domain, and Link it here..."** — this creates and links the GPO in one step rather than creating it unlinked first.

### 2. Configure Password Policy Settings

Edited the GPO and navigated to:
**Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy**

Set:
- Minimum password length: 12 characters
- Password must meet complexity requirements: Enabled
- Enforce password history: 5 passwords remembered

### 3. The Gotcha: Account Policies Don't Work Like Other GPO Settings

This is the part that actually matters. Most GPO settings apply to whatever OU you link them to. **Password/account lockout/Kerberos policy is a special case** — Windows only honors Account Policies for *domain* user accounts from a GPO linked at the **domain root**, never from a GPO linked to an OU, regardless of where the user account lives in the directory. An OU-linked password policy GPO only affects *local* accounts on machines physically located in that OU — not domain accounts logging into them.

This is a well-known trap for anyone new to AD, and it's exactly the kind of thing that's easy to miss if you just follow a tutorial's screenshots without understanding *why* GPO settings are split between Computer and User configuration trees, and why some settings ignore OU-level linking entirely. (Real organizations that need different password policies for different groups use **Fine-Grained Password Policies / PSOs** instead, which target users or groups directly rather than OUs.)

Fixed by removing the OU link and linking the GPO at the domain root instead, giving the whole domain one consistent policy.

### 4. Verification — and Two Unrelated Problems Along the Way

Ran `gpupdate /force` on the client to pull the new policy immediately rather than waiting for the normal refresh cycle, then attempted to set the test account's password to something that violated the policy (short, no complexity) to confirm it would be rejected.

**Problem 1 — Kerberos time skew.** The attempt failed with a generic "username or password incorrect" error, even though the password being entered was correct. Kerberos (the authentication protocol behind domain logons) rejects authentication outright if the client and domain controller clocks differ by more than 5 minutes — and it reports that failure identically to a wrong password, giving no hint that time is the actual issue. Checked the client's clock: it was off by exactly one hour. Root cause: the client's **time zone** was set incorrectly (one zone off from the domain controller and the actual location). Since these lab VMs get their hardware clock from the hypervisor in UTC, a wrong time zone setting doesn't just make the displayed clock wrong — it throws off the OS's internal UTC calculation too, which is what Kerberos actually checks. Corrected the time zone and forced a resync (`w32tm /resync /force`), which fixed it.

**Problem 2 — local admin vs. domain admin confusion.** Needed to run a password-policy test as an administrator, so elevated a Command Prompt — but kept getting "Access is denied" when trying to reset the test account's password. Running `whoami` on that elevated session revealed the account being used for elevation was a **local** administrator account on the client machine (`CLIENTNAME\localadmin`), not a domain account. Local admin rights have zero authority over anything in Active Directory — completely separate security boundary. Switched to the domain's built-in Administrator account (`DOMAIN\Administrator`) for elevation, which resolved it immediately.

### 5. Successful Verification

With both issues resolved, ran:
```
net user <testaccount> <weak-password> /domain
```

Result:
```
The password does not meet the password policy requirements. Check the minimum password length, password complexity and password history requirements.
```

That's the confirmation the GPO is enforced — not just sitting in GPMC looking correct, but actually validated by the domain controller against a real password-change attempt.

## What I Learned

- A GPO "working" in the console and a GPO actually *enforcing* something are two different claims — only testing against a real client proves the second one.
- Account Policies are the one category of GPO setting that ignores normal OU-based linking entirely; this is a common first-timer mistake precisely because every *other* GPO setting works exactly how you'd intuitively expect.
- "Username or password incorrect" is a notoriously unhelpful Kerberos error message — it's worth knowing that clock skew produces an identical symptom to a wrong password, so it's a go-to early check rather than something to dismiss.
- Local administrator rights and domain administrator rights are unrelated privilege boundaries, even though UAC prompts for both can look identical on screen.

## Tools & Technologies

Active Directory, Group Policy Management Console (GPMC), Group Policy Objects (Computer Configuration / Account Policies), Kerberos authentication, Windows Time service (`w32tm`), `net user` / command-line AD administration
