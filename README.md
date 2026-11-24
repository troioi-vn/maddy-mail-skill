# Maddy Mail skill (archived)

This skill is archived and no longer maintained. It was withdrawn from ClawHub
on 2026-11-24.

Driving Maddy's CLI over SSH needs admin access to the mail server, which is
far more than an agent needs for reading and sending its own mail. Use an IMAP
skill instead, such as
[imap-smtp-email-maddy-fix](https://github.com/troioi-vn/imap-smtp-email-maddy-fix),
which also works with Maddy.

---

An agent skill for reading and sending mail on a self-hosted
[Maddy](https://maddy.email) server you administer. It drives Maddy's own
`imap-msgs` CLI over SSH for listing, reading, adding and deleting messages,
and sends through SMTP submission with STARTTLS.

Use it only for mailboxes on servers where you hold admin access and are
authorized to read mail as the operator. For ordinary IMAP access, use an
IMAP skill instead.

- Skill: [`maddy-mail/SKILL.md`](maddy-mail/SKILL.md)
- Helper: [`maddy-mail/scripts/maddy-mail`](maddy-mail/scripts/maddy-mail) (Python 3, needs `ssh`)
- Tested against Maddy 0.9.8

## License

MIT, see [LICENSE](LICENSE).
