# Brand transactional email with theme templates

A theme can provide private HTML templates for the CMS email sender. Use them to brand account verification, account creation, temporary passwords, password resets, contact submissions and monitoring alerts. SMTP settings still control how the messages are delivered.

## Add a layout or message template

Place UTF-8 HTML files inside `private/emails/` in the theme package. Each file can be up to 128 KiB. Add `layout.html` for the shared design. Include `{{content}}` exactly once in the layout and put it inside a suitable HTML container. Include `{{footer}}` if you want the standard footer. Use a public URL for any image recipients need to load.

For an individual email, add one of these body templates. Include `{{content}}` once to retain the original message body, or insert the required action and message fields explicitly.

| Filename | Fields to keep when replacing the body |
| --- | --- |
| `account-verification.html` | `{{verificationUrl}}`, `{{loginUrl}}` and the generated `{{temporaryPassword}}` when supplied. |
| `account-created.html` | `{{loginUrl}}` and the generated `{{temporaryPassword}}` when supplied. |
| `temporary-password.html` | `{{loginUrl}}` and `{{temporaryPassword}}`. |
| `password-reset.html` | `{{resetUrl}}` and `{{expiresMinutes}}`. |
| `contact-submission.html` | Each populated field from `firstName`, `lastName`, `contactEmail`, `phone`, `message` and `jobTitle`. |
| `monitor-alert.html` | The `ruleName`, `metricLabel`, `threshold`, `durationMinutes`, `currentValue`, `runtimeLabel` and `timestamp` fields. |

Use plain HTML labels and place contact form and monitoring values in visible text. Keep credentials out of the package. BidoCMS supplies the message subject, sender, recipients and delivery settings.

## Activate and verify

Publish the theme to apply its private templates. Trigger a representative message with a test account or mailbox and check its layout and action links. If a custom body is missing or invalid, BidoCMS uses the original message. If the layout is missing or invalid, BidoCMS uses the standard footer.

[Set up email delivery](settings-email-notifications.md) · [Import or publish a theme](design-theme-gallery.md)
