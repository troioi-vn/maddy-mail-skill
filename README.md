# Maddy Mail skill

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
