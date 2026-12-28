# IT Support Knowledge Base

Practical troubleshooting workflows for Microsoft 365, Windows PCs, mobile devices, authentication, and PC reimaging.

## About this portfolio

I’m Colin Skidmore, an IT Field Engineer with Computacenter supporting BMW Group through IT-Direct. Since joining IT-Direct in June 2026, I’ve personally resolved and closed 1,000+ support tickets across desktop, mobile, application, and account access issues.

This repository translates those areas of experience into **original, general support documentation**. The workflows are starting points to adapt to an authorized environment. The worked example is fictional, not a real workplace ticket. These documents have not been validated against a specific organization’s systems and are not official BMW or Computacenter procedures.

## Start here

| Workflow | What it demonstrates |
| --- | --- |
| [Support intake and triage](#support-intake-and-triage) | Scoping a problem and selecting the next check |
| [Microsoft 365](#microsoft-365) | Separating application, connectivity, and account symptoms |
| [Windows hardware and software](#windows-hardware-and-software) | Isolating device and application faults |
| [Mobile devices](#mobile-devices) | Connectivity, applications, and enrollment boundaries |
| [Authentication and account access](#authentication-and-account-access) | Supporting push, YubiKeys, PINs, and passkeys |
| [PC reimaging](#pc-reimaging) | Preparation, recovery, and post-image validation |
| [Fictional worked ticket](#fictional-worked-ticket) | Evidence, diagnostic decisions, and closure |
| [Ticket template](#ticket-template) | Reusable support documentation |

## Support intake and triage

1. Ask what the employee is trying to do, what actually happens, and when it last worked. Capture the exact error and time, with private details removed.
2. Establish scope: one application or several; one device or several; one person or multiple people. Ask about recent changes.
3. Determine business impact and urgency using the organization’s priority rules. Check for a known incident before treating a widespread outage as a local fault.
4. Reproduce the symptom with the employee when possible. Record a baseline before changing anything.
5. Choose the lowest-impact check that can distinguish likely causes. Change one thing at a time and record the result.
6. Agree on the next step, any interruption, and a suitable workaround. Escalate with the evidence already collected when the issue exceeds your access or remit.
7. Validate the original task with the employee and document the outcome before closing.

**Ticket notes should capture:** symptom, scope, impact, evidence, actions and results, validation, and any remaining follow-up. Never record passwords, PINs, recovery codes, tokens, or unnecessary personal information.

## Microsoft 365

**Typical symptoms:** Outlook fails to open, Teams will not sign in, OneDrive stops syncing, or an Office application reports an activation problem.

| Diagnostic question | Next check | What it helps distinguish |
| --- | --- | --- |
| Are multiple employees affected? | Check approved service-status and incident channels | Service incident versus isolated issue |
| Does the same task work in the approved web application? | Compare web and desktop behavior with the employee | Desktop-client issue versus broader access problem |
| Is the expected work account selected? | Confirm account context without collecting credentials | Wrong account or tenant context |
| Is there a specific sync or storage error? | Read the client’s status and relevant error message | Sync conflict, storage limit, or connectivity symptom |
| Does only one file fail? | Test an authorized sample file and compare behavior | File-specific problem versus application-wide failure |

Save work before restarting an application. Use approved update and repair options only after the baseline checks. Before resetting a profile or changing sync configuration, confirm that local or unsynced data is protected. A successful browser test narrows the investigation; it does not by itself prove a root cause.

**Validate:** reproduce the original action, such as sending a test message, joining a test meeting, opening a document, or syncing a non-sensitive test file. Record what was tested and whether it succeeded.

**Escalate:** suspected service incidents, licensing or policy changes outside support permissions, persistent sign-in errors, or possible data loss. Include error time, affected application, scope, and checks completed.

## Windows hardware and software

**Typical symptoms:** a PC will not start, an external display is blank, a peripheral disconnects, an application crashes, or performance degrades.

1. Separate power, display, operating-system, and application symptoms. Note whether the device reaches the sign-in screen and whether the fault occurs before or after login.
2. Inspect power, cables, ports, and docking connections. If authorized, compare with a known-good cable, peripheral, or dock, changing one component at a time.
3. For software problems, establish whether the fault affects one application, one user context, or the whole device. Record application and OS versions where relevant.
4. Review relevant error messages and permitted diagnostic logs. Correlate timestamps; avoid assuming that every warning explains the reported symptom.
5. Use approved updates, diagnostics, or repairs. Confirm backups and employee impact before disruptive changes.

**Validate:** repeat the original task, reconnect affected peripherals, and confirm normal behavior after an appropriate restart when needed.

**Escalate:** physical damage, overheating, battery swelling, suspected drive failure, repeated crashes, or repairs outside your authorization. Stop using equipment showing a physical safety fault and follow the hardware handling process.

## Mobile devices

**Typical symptoms:** work applications will not sign in, email stops updating, connectivity fails, or authentication prompts do not arrive.

1. Identify the device type, OS version, ownership model, affected application, and exact symptom. Determine whether the issue occurs on Wi-Fi, cellular, or both.
2. Confirm basic connectivity and that date/time settings are appropriate. Check relevant app permissions and notification settings with the employee.
3. Compare general device connectivity with the affected work application. Review approved enrollment or compliance status if that is within your role.
4. Use an approved application update or restart when appropriate. Treat enrollment changes, removal of work profiles, and resets as separate actions with potential data impact.
5. For missing authentication prompts, follow the authentication workflow rather than repeatedly sending requests.

**Validate:** complete the affected task and confirm notifications or synchronization work as expected. A mobile device-management policy issue should be escalated with its status and timestamp, rather than bypassed.

## Authentication and account access

**Scope:** support for mobile push authentication, YubiKeys, PINs, passkeys, and login issues through approved enrollment and recovery processes.

1. Identify the affected account, application, and sign-in method. Capture the exact error without storing credential material.
2. Distinguish the credential types: a device PIN, security-key PIN, account password, and passkey are not interchangeable.
3. Verify identity through the organization’s established process before account recovery, factor replacement, or registration changes. Possession of a username alone is insufficient.
4. For push issues, check connectivity, app notifications, and expected account registration. Ask the employee to approve only a sign-in they initiated and recognize. Treat unexpected prompts as a security concern.
5. For a security key, check the supported connection method and whether the application supports the intended authentication flow. YubiKeys can support different modes; do not assume every key is configured as a passkey.
6. For setup, let the employee enter their own secrets. Use the approved registration portal and supported method. Never reset a security key casually: a reset can remove credentials and disrupt access.
7. For a lost device or key, use approved recovery and revocation procedures. Do not disable MFA as a troubleshooting shortcut.

**Validate:** test the intended application with the newly configured method. Confirm the approved recovery path is understood without collecting recovery secrets.

**Escalate:** unknown prompts, suspected account compromise, unsupported authentication modes, and any recovery action beyond your permissions. Follow incident procedures if compromise is suspected.

## PC reimaging

Reimaging is a controlled recovery or deployment action. It can erase local data and should follow an approved process.

### Before imaging

- Confirm the device, ownership, authorization, reason for reimaging, and expected interruption.
- Check whether a less disruptive repair is appropriate and record why reimaging was selected.
- Identify local data, unsynced files, and required applications. Confirm backup completion and recoverability through the approved method.
- Confirm the approved image, deployment route, connectivity, required drivers, and any organization-managed recovery requirements.

### Deployment and validation

- Apply the approved image using the authorized deployment workflow.
- Check deployment results and device identity before returning the PC.
- Validate required updates, drivers, endpoint protection, encryption status, and device-management enrollment as applicable. Do not include recovery keys in ticket notes.
- Confirm authorized account sign-in, required applications, network connectivity, peripherals, and authentication methods.
- Restore approved user data and verify it with the employee. Test a representative work task before handover.

**Closure:** record the reason, deployment outcome, checks completed, employee validation, and any exceptions or follow-up. Do not mark an incomplete deployment as fully resolved.

## Fictional worked ticket

**Scenario:** A training example involving Teams desktop sign-in. All details and outcomes below are invented for this portfolio.

| Field | Example |
| --- | --- |
| Reported symptom | Teams desktop repeatedly returns to sign-in on one PC |
| Impact | One employee cannot use desktop Teams; an approved web workaround is available |
| Scope | Other employees report no issue; the same employee can sign in through the approved browser |
| Initial hypothesis | A desktop-client or local session issue; root cause not yet established |

**Diagnostic sequence**

1. Record the error and time and check the approved incident channel. In this scenario, no matching incident is reported.
2. Test the approved Teams web application with the employee. It succeeds, reducing the likelihood of a complete account outage.
3. Verify the desktop client is using the intended work account. It is.
4. After saving work, fully exit and relaunch the desktop client using the approved process. In this fictional example, sign-in succeeds.
5. Have the employee join a test meeting and send a test message. Both succeed. Document that no credentials or authentication registrations were reset.

**Example closure note:** Teams desktop sign-in restored after exiting and relaunching the client. Employee validated a test message and meeting join. Web access remained available throughout. No account or MFA changes were made. Root cause was not confirmed; if the symptom recurs, collect client diagnostics and escalate with timestamps.

**Why this matters:** a successful workaround and a successful recovery are useful observations, but neither justifies claiming an unverified root cause.

## Ticket template

Copy this structure into an approved ticketing system and include only necessary information.

~~~text
Summary:
Reported symptom / exact error:
Time first observed / last known working:
Scope (people, devices, applications):
Business impact / priority rationale:
Relevant environment (non-sensitive):
Baseline evidence:
Checks performed and result of each:
Changes made / employee impact:
Workaround:
Validation of original task:
Outcome / root cause (confirmed or unknown):
Escalation details / owner / next update:
Employee confirmation / closure or follow-up:
~~~

## Portfolio status

Initial edition: December 2026. This repository contains documentation and a fictional case study, not a tested automation package. Future additions can include personal lab evidence, additional worked scenarios, and troubleshooting scripts after validation in a suitable test environment.

[My GitHub profile](https://github.com/colskid) · [LinkedIn](https://www.linkedin.com/in/colin-skidmore/)
