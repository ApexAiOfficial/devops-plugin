# Contributing

Reports and questions are welcome. Open an
[issue](https://github.com/ApexAiOfficial/devops-plugin/issues), or write to
support@apexaiofficial.com.

## Report a fault

Include:
- the plugin's version (`claude plugin list`) and your client's version (for Claude Code,
  `claude --version`);
- your operating system and Python version;
- what you did, what you expected and what happened;
- the line the launcher or the bridge wrote to stderr, when there is one. The
  [README](../README.md#troubleshooting) says where to find it.

Never paste a token, the contents of a control store or an evidence packet into an issue.

**Vulnerabilities** never go into a public issue: follow [`SECURITY.md`](../SECURITY.md).

## Propose a change

ApexAi develops and tests this plugin together with the DevOps engine, which is proprietary, and
publishes it here as an export. Each export replaces the files in this repository, so a pull request
is not merged here. When a proposed change is accepted, we make it by hand in the source, and it
arrives with the next export.

- For anything larger than a correction, open an issue first.
- Say what the change is for, and how you checked it.
- The launcher, the verifier and the HTTP bridge use Python's standard library only.
- Propose only what you have the right to give under this repository's
  [Apache License 2.0](../LICENSE).

## Conduct

Be respectful, and keep to the subject. Report a problem with someone's conduct here privately, by
email to support@apexaiofficial.com.
