# MTA-STS for smartsupp.email

GitHub Pages serves the [MTA-STS policy](https://mta-sts.smartsupp.email/.well-known/mta-sts.txt) from the root of `main`. The policy uses `enforce` mode with a one-day cache lifetime and covers both Mailgun EU MX hosts.

## DNS rollout

1. Point `mta-sts.smartsupp.email` at `smartsupp.github.io.` with a CNAME.
2. Publish `v=TLSRPTv1; rua=mailto:devops@smartsupp.com` as a TXT record at `_smtp._tls.smartsupp.email`.
3. Check that the policy URL returns HTTP 200 over trusted HTTPS and serves the `enforce` policy directly. Then publish `v=STSv1; id=20261216a` as a TXT record at `_mta-sts.smartsupp.email`.

When changing the policy, publish the file first, verify it over HTTPS, and then update the DNS policy ID.
