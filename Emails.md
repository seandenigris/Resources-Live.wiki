## Timestamps

There are situations where the Date header is in another timezone (seems to often be GMT). The date in the local TZ might appear in another header, but not necessarily be easily parsable. Since Pharo's TZ implementation is broken (i.e. it can't convert from GMT to a local historical offset due to DST), it's not straightforward to covert to local time. For now, we allow manually setting/cacheing the timestamp.

## Importing from Mac Mail

### Solution: Circumvent Mac Mail

Download directly from server via IMAP via Python imaplib!

### Other Options
- DND: only works one at a time, but not in bulk
- Cpanel: Horde can download entire folder as mbox file; Roundcube can download individual messages as eml files
- Shell script? I remember there was a problem, but don't recall exactly what it was…