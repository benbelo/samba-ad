# samba-ad

> Aucune IA utilisée / No AI used

Bash scripts for Samba Active Directory administration.

- `ad-deluser-complete.sh` — fully removes a user (accepts individual logins or a CSV file)
- `search-ad.sh` — queries AD attributes via `samba-tool`
- `smb-missing-users.sh` — detects users present in SAM but missing from an export
- `mail-user-expiry.sh` — sends warning emails to users whose accounts expire within 30 days
- `ipfree.sh` — finds a free IP address on a given subnet
