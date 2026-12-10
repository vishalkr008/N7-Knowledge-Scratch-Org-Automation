# Detailed setup guide

Follow these steps in order. Keep all credentials in GitHub Environment secrets; never add them to the workflow YAML.

## 1. Add the workflow to your repository

Extract the ZIP. From the extracted folder, copy the workflow into your repository so the final path is:

```text
.github/workflows/create-knowledge-scratch-org.yml
```

For an existing local repository, the equivalent shell commands are:

```bash
# Run this from the root of your cloned repository.
mkdir -p .github/workflows
cp /path/to/extracted-package/.github/workflows/create-knowledge-scratch-org.yml \
  .github/workflows/create-knowledge-scratch-org.yml

git diff --check
git add .github/workflows/create-knowledge-scratch-org.yml
git commit -m "Add Salesforce Knowledge scratch org automation"
git push origin main
```

Replace `/path/to/extracted-package` with the actual extracted folder path. If your default branch is not `main`, push to the correct branch.

## 2. Confirm the Salesforce Dev Hub

On a trusted machine where Salesforce CLI is already authenticated, list the connected orgs and verify which alias is your intended Dev Hub:

```bash
sf org list --all
```

This workflow is configured to create an authenticated Dev Hub alias of `N7-DevHub` inside the GitHub runner. It expects `SFDX_AUTH_URL` to belong to the intended Dev Hub. For the N7 project, use the auth URL for the Dev Hub alias `n7`.

Generate the SFDX auth URL locally:

```bash
sf org auth show-sfdx-auth-url --target-org n7
```

Copy the resulting `force://...` value directly into the GitHub Environment secret in Step 4. Treat it as a password: anyone who obtains it may be able to authenticate to the Salesforce org. Do not commit it, paste it in chat, or save it in a public text file.

If your local alias is not `n7`, replace `n7` in the command with the correct authenticated Dev Hub alias. Do not use a production org or a Dev Hub that is not authorized for this project.

## 3. Create the GitHub Environment

1. Open your repository on GitHub.
2. Go to **Settings → Environments**.
3. Select **New environment**.
4. Enter this exact name: `Salesforce-Scratch-Org`.
5. Save the environment.

The workflow references this environment by exact name. If you choose a different name, also update the `environment.name` value in the YAML.

## 4. Add the required Environment secrets

Open **Settings → Environments → Salesforce-Scratch-Org → Add environment secret**. Add each of the following:

| Name | Value to enter |
|---|---|
| `SFDX_AUTH_URL` | The `force://...` auth URL generated in Step 2 for the intended Dev Hub. |
| `ADMIN_EMAIL` | The mailbox that should receive the new scratch-org credentials. |
| `GMAIL_USER` | The Gmail account that will send the notification. |
| `GMAIL_APP_PASSWORD` | A Google App Password for the Gmail sender account. |
| `SCRATCH_ORG_PASSWORD` | The custom password to set on each newly created scratch-org administrator. |

### Generate a Gmail App Password

1. Sign in to the Google account used as `GMAIL_USER`.
2. Enable 2-Step Verification if it is not already enabled.
3. Open the Google Account security settings and create an App Password for this workflow.
4. Copy the generated App Password into `GMAIL_APP_PASSWORD`.
5. Do not use your regular Google account password.

Google may restrict App Password availability for some managed or protected accounts. If the option is unavailable, use an approved SMTP relay or mail provider and adjust the email step accordingly; do not weaken account security.

### Choose the scratch-org password

Enter the desired password into `SCRATCH_ORG_PASSWORD`. The workflow checks for a minimum of 8 characters plus uppercase, lowercase, and a digit. Salesforce can enforce stricter org-specific rules, so use a strong, unique value that meets those rules. The password is intentionally emailed to `ADMIN_EMAIL`; keep access to that mailbox restricted.

## 5. Run the workflow

1. Open the repository's **Actions** tab.
2. Select **Create Salesforce Knowledge Scratch Org**.
3. Click **Run workflow**.
4. Fill the inputs:
   - **Scratch org name:** for example, `N7 Knowledge QA Org`.
   - **Scratch username:** leave blank for Salesforce to generate a username, or enter an email-style Salesforce username.
   - **Scratch org lifetime:** choose 1, 7, 14, or 30 days.
5. Click **Run workflow**.

The username input is not a password. The password comes only from the `SCRATCH_ORG_PASSWORD` Environment secret.

## 6. Verify the result

A successful run should show these actions in sequence:

- Authenticate to Dev Hub n7
- Create scratch org using Dev Hub n7
- Verify Knowledge is available
- Set custom password and send professional access email
- Publish scratch-org summary

Check the configured recipient mailbox, including Spam/Junk. The email is branded **N7 Salesforce DevOps** and includes the Salesforce login URL, username, password, scratch-org alias, org ID, lifetime, Knowledge verification status, and provisioned time.

The GitHub Actions step summary intentionally does not display the password. If the password-setting or SMTP step fails, the workflow fails and logs the error message without printing the secret value.

## 7. Security and cleanup

- Treat the emailed credentials and SFDX auth URL as secrets.
- Do not reuse the demo password for personal, work, or production accounts.
- Change the scratch-org password after first login if the org will be kept for further work.
- Delete the scratch org when the demo is finished, or let it expire automatically.
- Review and rotate the GitHub Environment secrets if a credential may have been exposed.

## 8. Adapt the package for another project

Before reusing this workflow outside N7:

1. Replace the Dev Hub auth URL with the correct Dev Hub's SFDX auth URL.
2. Decide whether to keep or change the `N7-DevHub` CLI alias, org alias prefix, sender display name, and email branding.
3. Keep the GitHub Environment name and workflow YAML in sync.
4. Re-check the scratch definition settings and Knowledge feature availability for the target Dev Hub.
5. Run one short-lived test scratch org and verify the email before relying on it for team use.
