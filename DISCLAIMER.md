# Disclaimer

**Read this before using anything in this repository.**

## Terms of Service risk

This project documents and (in the Pro version) automates interactions with American Airlines' internal pilot-facing portals. American Airlines' terms of service, employee agreements, and acceptable-use policies **likely prohibit automated or unauthorized programmatic access** to these systems. The authors of this project are not lawyers; you are responsible for understanding the terms you have agreed to with American Airlines.

Using the tooling described here **may**, among other things:

- Violate your employer's acceptable-use policies
- Result in account suspension or termination of employment
- Expose you to civil or criminal liability, depending on jurisdiction
- Generate evidence of activity on logged systems that the portal operator can review

## No warranty, no support for misuse

The software is provided "as is" under the MIT License. The authors make no representation that it is safe, compliant, or fit for any particular use. You use it entirely at your own risk.

## Security of your credentials

Any tool that logs in on your behalf has access to your credentials. Storing your AA employee ID and password on disk — including in `config.json` or any equivalent — creates a local attack surface. If your machine is compromised, so are those credentials. Use full-disk encryption, keep `config.json` out of backups and cloud sync, and rotate your password if you ever suspect exposure.

## Use responsibly

Don't use this to gain advantages prohibited by your contract. Don't use it against accounts or systems you don't own or have explicit authorization to access. Don't use it to scrape or redistribute information AA has not made public.

If you are unsure whether any particular use is permitted, **ask a lawyer, not an AI agent**.
