# mta-sts

The MTA-STS policy for startbook.co.uk, served by GitHub Pages at https://mta-sts.startbook.co.uk/.well-known/mta-sts.txt.

MTA-STS tells other mail servers how to deliver email to startbook.co.uk: only over an encrypted connection with a valid certificate, and only to the mail servers the policy lists (Google Workspace: `aspmx.l.google.com`, `*.aspmx.l.google.com`). Mail servers learn that the policy exists from the `_mta-sts.startbook.co.uk` TXT record, then fetch it from the address above.

The policy is in `enforce` mode (since 2026-12-16; `testing` before that, with no failures reported): mail servers that support MTA-STS refuse to deliver email when a check fails. **So before changing the domain's MX records, put the new mail servers in the policy and change the `id` first**, or email could stop arriving.

Mail servers that support TLS reporting send daily reports to tls-reports@startbook.co.uk, as set by the `_smtp._tls.startbook.co.uk` TXT record.

The site serves nothing but the policy, so https://mta-sts.startbook.co.uk/ shows a 404. That is expected.

## Changing the policy

1. Edit `.well-known/mta-sts.txt` and push.
2. Change the `id` in the `_mta-sts.startbook.co.uk` TXT record. The ids are the date and a counter, such as `20261201T1`. Mail servers keep a copy of the policy for up to `max_age` seconds (now 604800, which is 7 days), and fetch a new one sooner only if the `id` changes.

Keep `CNAME`, which gives the site its address, and `.nojekyll`: without it, GitHub Pages leaves out the `.well-known` folder, since Jekyll skips folders whose names start with a dot.
