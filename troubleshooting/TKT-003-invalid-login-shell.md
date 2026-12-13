# TKT-003 · User created with an invalid login shell

| Field | Value |
|---|---|
| Category | Linux / user accounts |
| Status | 🟡 Found while reviewing the lab for this repository; fix documented, not yet applied to the VM |

← [Troubleshooting log](README.md)

## Summary

User `John` was created with the login shell `/in/bash` instead of `/bin/bash`. `useradd` only showed a warning and created the account anyway, so the problem went unnoticed during the lab.

## Symptoms

When creating the user:

```
$ sudo useradd -m -g Creativo -s /in/bash John
useradd: Warning: missing or non-executable shell '/in/bash'
```

The command was then retried with the correct path, but the account already existed:

```
$ sudo useradd -m -g Creativo -s /bin/bash John
useradd: el usuario «John» ya existe        (user 'John' already exists)
```

`getent passwd` confirms the wrong shell is still set:

```
John:x:1003:1002::/home/John:/in/bash
```

![getent output](../assets/accounts/linux-getent-users.png)

## Impact

With an invalid shell, John can't open an interactive session (console or SSH): the login fails because there is no shell to start. Typical ticket: *"my password is right but I can't log in"*.

## Root cause

A typo in the `-s` argument. `useradd` treats a non-existent shell as a warning, not an error, and the retry failed because the account already existed, so the first (wrong) version stayed.

## Resolution

```bash
sudo usermod -s /bin/bash John
getent passwd John        # should end in /bin/bash
```

## Prevention / notes

- **Read warnings, not just errors.** The command "worked", but it didn't do what was intended.
- **When a retry says "already exists", fix with `usermod`**: the first attempt already created the account.
- **Verify after every bulk change.** The `getent passwd` output I captured already showed the problem. I just didn't read it line by line.
- **Script it.** Creating users from a list with a script removes this kind of typo.
