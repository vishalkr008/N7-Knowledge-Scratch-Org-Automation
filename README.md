# N7 Salesforce Knowledge Scratch Org Automation

A GitHub Actions workflow that provisions a Salesforce Developer Edition scratch org, enables Salesforce Knowledge, verifies that the Knowledge object is available, sets a custom password, and emails the access details using Gmail SMTP.

> **This package contains the workflow and setup documentation only.** It does not contain Salesforce credentials, Gmail credentials, passwords, or an authenticated Salesforce org.

## What the workflow does

1. Starts manually from GitHub Actions (`workflow_dispatch`).
2. Authenticates to the Dev Hub using the `SFDX_AUTH_URL` GitHub Environment secret.
3. Creates a Developer scratch org with Salesforce Knowledge and `EnableSetPasswordInApi` enabled.
4. Checks that `Knowledge__kav` exists before continuing.
5. Sets the scratch org administrator's password using the `SCRATCH_ORG_PASSWORD` secret.
6. Sends a professionally formatted HTML email with a plain-text alternative, including the login URL, username, password, org alias, org ID, Knowledge status, and lifetime.
7. Publishes a password-free run summary in GitHub Actions.

## Package contents

```text
.
├── README.md
├── SETUP.md
└── .github/
    └── workflows/
        └── create-knowledge-scratch-org.yml
```

## Requirements

- A GitHub repository where you can add workflow files and GitHub Environment secrets.
- A Salesforce Dev Hub org with scratch-org creation enabled.
- Salesforce CLI access to that Dev Hub so you can generate its SFDX auth URL.
- A Gmail account with 2-Step Verification enabled and a Google App Password available for SMTP.
- Permission to create and manage the GitHub Environment used by this workflow.

## Quick setup

1. Extract this ZIP archive.
2. Copy `.github/workflows/create-knowledge-scratch-org.yml` into the same path in your GitHub repository.
3. In GitHub, open **Settings → Environments** and create an environment named exactly `Salesforce-Scratch-Org`.
4. Add the five required secrets listed below to that environment.
5. Commit and push the workflow file to your repository's default branch (the examples below use `main`).
6. Open **Actions → Create Salesforce Knowledge Scratch Org → Run workflow**, enter the inputs, and start the run.

For detailed commands, secret creation, and troubleshooting, see [SETUP.md](SETUP.md).

## Required GitHub Environment secrets

Create these as **Environment secrets** under `Salesforce-Scratch-Org`, not as plaintext values in the YAML file.

| Secret | Purpose |
|---|---|
| `SFDX_AUTH_URL` | Salesforce CLI SFDX auth URL for the intended Dev Hub. |
| `ADMIN_EMAIL` | Recipient address for the scratch-org access email. |
| `GMAIL_USER` | Gmail address used as the SMTP sender. |
| `GMAIL_APP_PASSWORD` | Google App Password for SMTP authentication. |
| `SCRATCH_ORG_PASSWORD` | Password to set for the new scratch-org administrator. |

The workflow validates that the custom password is at least 8 characters and contains uppercase, lowercase, and numeric characters. Salesforce's own password policy may impose additional requirements. The password is not printed in workflow logs, but it is included in the access email by design.

## Workflow inputs

| Input | Required | Description |
|---|---:|---|
| `scratch_org_name` | Yes | Scratch org display name, 3–40 characters; letters, digits, spaces, and hyphens. Defaults to `N7 Knowledge Developer Org`. |
| `scratch_username` | No | Optional email-style Salesforce username. Leave blank to let Salesforce generate one. This is **not** the password field. |
| `duration_days` | Yes | Scratch org lifetime: 1, 7, 14, or 30 days. Default is 7. |

## Important security notes

- Never commit `SFDX_AUTH_URL`, Gmail App Passwords, or Salesforce passwords to the repository.
- Do not paste secret values into issues, pull requests, chat messages, or workflow logs.
- The access email contains a password. Send it only to a mailbox controlled by the intended recipient and do not forward it.
- Change the scratch-org password after first sign-in, especially if the demo password is reused anywhere else.
- A scratch org is temporary and will expire after the selected number of days.
- The workflow uses the Dev Hub credentials supplied in `SFDX_AUTH_URL`. Verify that this is the intended Dev Hub before running it.
- The workflow's display labels and default alias prefix use `N7`; update those references if adapting the workflow for a different project or Dev Hub.

## Troubleshooting

### `SFDX_AUTH_URL is missing`

Check that the secret exists in the `Salesforce-Scratch-Org` environment and that the workflow's job references that exact environment name.

### Gmail authentication or email delivery fails

Confirm that `GMAIL_USER` is the Gmail sender account and that `GMAIL_APP_PASSWORD` is a valid Google App Password for that account. Do not use the normal Gmail sign-in password. Confirm that `ADMIN_EMAIL` is spelled correctly and check Spam/Junk.

### Password validation fails

Set `SCRATCH_ORG_PASSWORD` to a value meeting the workflow's minimum checks and the Salesforce org's password policy. Never place the password in the workflow YAML.

### Username validation fails

Leave `scratch_username` blank to use Salesforce's generated username, or enter a valid email-style username. Do not enter the password in this field.

### Knowledge verification fails

The workflow checks for `Knowledge__kav`. If it is not available, review the scratch-org creation output and confirm that the target Dev Hub supports the requested Knowledge feature.

### Workflow does not appear in Actions

Confirm that the workflow file is committed under `.github/workflows/` on the repository's default branch and that GitHub Actions is enabled for the repository.

## Customization

- Change the default org name in `scratch_org_name.default` in the workflow file.
- Change the email branding by editing the HTML template in the `Set custom password and send professional access email` step.
- Change the sender display name by editing `N7 Salesforce DevOps` in that step.
- If you rename the GitHub Environment, update `jobs.create-knowledge-scratch-org.environment.name` to match exactly.

## License

No license is included in this package. Add a license file if you intend to distribute or reuse the workflow under specific terms.
