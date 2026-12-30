# MTA-STS policy for itprotects.com

This repository publishes the MTA-STS policy (RFC 8461) for `itprotects.com` with GitHub Pages.

- Policy file: [`.well-known/mta-sts.txt`](.well-known/mta-sts.txt)
- Custom domain: `mta-sts.itprotects.com`
- Current mode: `testing` (sending servers report problems but still deliver)

The policy uses CRLF line endings, as RFC 8461 requires. `.nojekyll` makes GitHub Pages serve the `.well-known` folder.

To change the policy, edit the file, keep CRLF line endings, and update the `id` in the `_mta-sts.itprotects.com` TXT record so senders fetch the new policy.
