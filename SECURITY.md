# Security Policy

## Supported Versions

Only the latest release of Email Address Encoder receives security updates. Please make sure you can reproduce the issue on the current version from [WordPress.org](https://wordpress.org/plugins/email-address-encoder/) or the `main` branch before reporting.

| Version          | Supported          |
| ---------------- | ------------------ |
| Latest (1.0.x)   | :white_check_mark: |
| Older releases   | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Report them privately through GitHub instead:

1. Go to the [Security tab](https://github.com/rhubarbgroup/email-address-encoder/security) of this repository.
2. Click **Report a vulnerability**.
3. Fill out the form.

Only the maintainers can see the report. Please include as much of the following as you can:

- The type of issue (e.g. XSS, CSRF, missing authorization, ReDoS)
- The affected plugin version, WordPress version, and PHP version
- The file(s) and function(s) involved, if known
- Step-by-step instructions to reproduce the issue
- A proof of concept (e.g. a shortcode, post content, or HTTP request)
- The impact: what an attacker can do, and what access they need (anonymous visitor, subscriber, contributor, editor, …)

## What to Expect

- **Acknowledgement** within 3 business days.
- **Initial assessment** within 7 days, telling you whether we accept the report and how severe we think it is.
- **Updates** at least every 14 days until the issue is resolved.
- **Fix:** we aim to release a fix within 30 days for accepted reports, depending on complexity.

If we accept the report, we will work on a fix in a private fork, publish a [GitHub Security Advisory](https://github.com/rhubarbgroup/email-address-encoder/security/advisories), and request a CVE where appropriate. We are happy to credit you in the advisory and changelog. Let us know how you'd like to be named, or if you'd rather stay anonymous.

If we decline the report, we will explain why. You are welcome to follow up if you disagree.

Please give us a reasonable amount of time to release a fix before you disclose the issue publicly. We ask for up to 90 days from your report, or until a fix is released, whichever comes first.

## Scope

**In scope**, for example:

- Cross-site scripting (XSS) through the encoder, the `[encode]` shortcode, or its attributes
- Missing capability or nonce checks in the plugin's admin pages or AJAX handlers
- Regular expression denial of service (ReDoS) in the email-matching pattern
- Any other issue that lets a lower-privileged user or an anonymous visitor do something they shouldn't

**Out of scope:**

- **Bots or scrapers that decode the email addresses.** The plugin *obfuscates* addresses with HTML entities to stop simple email harvesters. It is not encryption, and a determined bot can always decode it. This is a known limitation, not a vulnerability.
- Issues that need administrator access or the `unfiltered_html` capability, since those users can already add arbitrary HTML and JavaScript
- Vulnerabilities in WordPress core, themes, or other plugins (report those to their maintainers)
- Reports from automated scanners with no working proof of concept
- Missing security headers or other server and hosting configuration

## Escalation

If you haven't heard back within 7 days, you may also contact the [WordPress.org Plugin Review Team](https://developer.wordpress.org/plugins/wordpress-org/reporting-plugin-security-issues/) at plugins@wordpress.org.
