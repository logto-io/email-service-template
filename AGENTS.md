# Agent Notes

This repository contains sample Logto email templates.

## Project structure

- `html-templates/`: Source HTML templates, one file per Logto email template usage type.
- `email-config.json`: Generated connector-ready JSON array. Each `content` field contains the escaped HTML from the matching file in `html-templates/`.
- `README.md`: User-facing project documentation.

Treat the files in `html-templates/` as the source of truth. Regenerate `email-config.json` after changing any HTML template.

## Template mapping

| Usage type | HTML source |
| --- | --- |
| `SignIn` | `html-templates/sign-in-template.html` |
| `Register` | `html-templates/register-template.html` |
| `ForgotPassword` | `html-templates/forgot-password-template.html` |
| `OrganizationInvitation` | `html-templates/organization-invitation-template.html` |
| `Generic` | `html-templates/generic-template.html` |
| `UserPermissionValidation` | `html-templates/user-permission-validation-template.html` |
| `BindNewIdentifier` | `html-templates/bind-new-identifier-template.html` |
| `MfaVerification` | `html-templates/mfa-verification-template.html` |
| `BindMfa` | `html-templates/bind-mfa-template.html` |

Verification-code templates must keep `{{code}}`. The organization invitation template must keep `{{link}}`.

## Regenerate `email-config.json`

Run this from the repository root:

```bash
node <<'NODE'
const fs = require('fs');

const templates = [
  ['SignIn', 'Logto SignIn Template', 'html-templates/sign-in-template.html'],
  ['Register', 'Logto Register Template', 'html-templates/register-template.html'],
  ['ForgotPassword', 'Logto ForgotPassword Template', 'html-templates/forgot-password-template.html'],
  ['OrganizationInvitation', 'Logto OrganizationInvitation Template', 'html-templates/organization-invitation-template.html'],
  ['Generic', 'Logto Generic Template', 'html-templates/generic-template.html'],
  ['UserPermissionValidation', 'Logto UserPermissionValidation Template', 'html-templates/user-permission-validation-template.html'],
  ['BindNewIdentifier', 'Logto BindNewIdentifier Template', 'html-templates/bind-new-identifier-template.html'],
  ['MfaVerification', 'Logto MfaVerification Template', 'html-templates/mfa-verification-template.html'],
  ['BindMfa', 'Logto BindMfa Template', 'html-templates/bind-mfa-template.html'],
];

const entries = templates.map(([usageType, subject, file]) => ({
  usageType,
  contentType: 'text/html',
  subject,
  content: fs.readFileSync(file, 'utf8'),
}));

fs.writeFileSync('email-config.json', `${JSON.stringify(entries, null, 2)}\n`);
NODE
```

## Validate generated JSON

Run this from the repository root:

```bash
node <<'NODE'
const fs = require('fs');
const data = JSON.parse(fs.readFileSync('email-config.json', 'utf8'));

if (data.length !== 9) {
  throw new Error(`Expected 9 templates, got ${data.length}`);
}

for (const item of data) {
  if (item.contentType !== 'text/html') {
    throw new Error(`${item.usageType} has invalid contentType`);
  }

  if ('type' in item) {
    throw new Error(`${item.usageType} should use contentType, not type`);
  }

  const variables = [...item.content.matchAll(/\{\{[^}]+\}\}/g)].map((match) => match[0]);

  if (item.usageType === 'OrganizationInvitation') {
    if (variables.some((variable) => variable !== '{{link}}')) {
      throw new Error(`${item.usageType} contains unexpected variables: ${variables.join(', ')}`);
    }
  } else if (variables.some((variable) => variable !== '{{code}}')) {
    throw new Error(`${item.usageType} contains unexpected variables: ${variables.join(', ')}`);
  }
}

console.log('email-config.json is valid.');
NODE
```

## Notes for future edits

- Keep the JSON key as `contentType`, not `type`.
- Avoid adding extra Handlebars variables unless Logto email connectors support them.
- Keep public asset URLs under `https://logto.io/` unless intentionally replacing them with customer-owned assets.

## Commit lint

This repository does not use Husky or project-level npm dependencies for commit linting. Conventional commit checks run in GitHub Actions via `.github/workflows/commit-lint.yml`.

The workflow validates both the pull request title and every commit subject in the pull request. This matters because the repository may use squash merge, regular merge, or rebase merge.

## JSON validation

`email-config.json` is validated in GitHub Actions via `.github/workflows/validate-email-config.yml`.

The workflow runs on pull requests and pushes to `main` or `master`. It checks that the JSON parses, contains exactly the 9 expected usage types, uses `contentType: "text/html"`, and only contains the supported template variables.
