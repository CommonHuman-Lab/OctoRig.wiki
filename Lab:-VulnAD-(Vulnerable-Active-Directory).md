| | |
|---|---|
| **ID** | 7 |
| **Domain** | `vulnad.local` |
| **DC hostname** | `dc1.vulnad.local` |
| **Administrator** | `Administrator` / `P@ssw0rd123!` |
| **LDAP** | `ldap://127.0.0.1:389` |
| **Kerberos** | `127.0.0.1:88` |
| **SMB** | `127.0.0.1:4445` |
| **Container name** | `octorig-vulnad` |

---

## Start / Stop

```bash
./octorig.sh start 7
./octorig.sh stop 7
```

> Samba4 provisioning takes 15–30 seconds after the container starts. Wait before running attacks. Check `docker logs octorig-vulnad` if LDAP binds fail.

---

## What It Covers

A Samba4 Active Directory Domain Controller pre-seeded with the same attack paths as [VulnAD](https://github.com/safebuffer/vulnerable-AD) by @safebuffer — running entirely on Linux, no Windows license required.

---

## Seeded Attack Paths

| Attack | Detail |
|--------|--------|
| **Kerberoasting** | `mssql_svc`, `http_svc`, `exchange_svc` have SPNs registered; one has a weak password |
| **AS-REP Roasting** | 4 users with `DONT_REQUIRE_PREAUTH` set and weak passwords |
| **DCSync** | 3 users granted `Replicating Directory Changes` ACEs on the domain root |
| **Password in description** | 4 users with cleartext passwords stored in the AD `description` field |
| **Password spraying** | 8 users sharing the password `ncc1701` |
| **Default password** | 3 users with `Changeme123!` and `ChangePasswordAtLogon` set |
| **DnsAdmins abuse** | 3 users + 1 nested group added to `DnsAdmins` |
| **Bad ACLs** | `GenericAll`, `GenericWrite`, `WriteDACL`, `WriteOwner` across Normal → Mid → High group chain |

For the full attack guide and tooling examples see [VulnAD Attack Guide](VulnAD-Attack-Guide).

---

## Quick Verify

Confirm the DC is reachable after start:

```bash
ldapsearch -x -H ldap://127.0.0.1:389 \
  -D "Administrator@vulnad.local" \
  -w 'P@ssw0rd123!' \
  -b "DC=vulnad,DC=local" "(objectClass=user)" sAMAccountName
```
