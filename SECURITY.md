# Security policy

OmaWarden handles access to a decrypted Bitwarden vault. Security fixes take
priority over features and polish.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting for this repository. Do not
open a public issue containing an exploit, credential, session key or vault
data. Include the version, steps to reproduce, observed impact and, if you
have one, a suggested fix.

## Threat model

OmaWarden keeps secrets out of the Omarchy shell UI, shell configuration,
process arguments, logs and clipboard history.

Trusted: the local user account and kernel; Omarchy, Quickshell, Pinentry,
`bw` and `wl-copy`; the Wayland compositor; the plugin's installed source.

Out of scope: malware running as the same user; debuggers or memory readers
with access to the shell, the helper or `bw`; a compromised clipboard
consumer, compositor, Pinentry or Bitwarden CLI; someone reading usernames
or item names off your screen.

## How secrets move

### Unlock

Both prompts end the same way: the password is written to a mode-`0600`
FIFO that `bw unlock --passwordfile` reads, the FIFO is deleted, the Python
buffers are overwritten, and the session key stays in the helper's memory —
passed to child `bw` processes through their environment, never their
arguments.

**Pinentry** (default). The helper runs a separate Pinentry process and reads
the password over its Assuan pipe. The master password never exists inside
the shell process.

**Native** (optional, selected explicitly in Settings). The shell draws a
themed prompt on an overlay with exclusive keyboard focus, as the lock screen
does. The password is written to the helper's stdin (never argv or the
environment), relayed to the agent over the private socket, and cleared from
each holder as soon as it moves on. The field is cleared on submit, dismiss
and session lock. QML strings are garbage-collected, so clearing them cannot
promise a physical overwrite — that is the trade-off this prompt makes.

### Search

The Bitwarden CLI decrypts full items. The helper immediately keeps only login
and card entries and reduces them to allowlisted metadata. For logins that is
the item ID, name, optional username, first safe web URL, favourite flag, type
and password/TOTP capability flags. For cards it is the item ID, name,
optional cardholder, brand, last four digits, favourite flag, type and field
capability flags. Full card numbers, security codes and expiration dates are
not indexed or returned to QML. Unlock prepares that index from the local
vault only after the unlock password and its FIFO have been cleared, and sync
replaces it. An index or sync that finishes after a lock, sign-out or profile
change is discarded. The metadata stays in memory for the life of the session
and is wiped on lock, sign-out, profile change, privacy change and exit. It is
never written to disk. The raw `bw list items` stdout is read under a fixed
byte ceiling; exceeding it terminates the whole CLI process group before JSON
projection and returns a generic error to the panel rather than CLI output.
The CLI's stderr goes to `/dev/null` and is never read.

### Recently used

The helper remembers the IDs of the last five entries copied or opened, in
memory only. They survive a lock and are forgotten on sign-out, CLI or
profile change, and exit.

While the agent owns an unlocked session, routine status polls reuse its
metadata-only status response instead of repeatedly launching the Bitwarden
CLI. Lock, sign-out, profile changes, failed status checks and inactivity
locking clear that response together with the session capability, so this
cache cannot keep an otherwise closed vault accessible.

### Status polling

Locked and signed-out background status checks may reuse a response while the
standard Bitwarden CLI profile's file metadata is unchanged, for at most five
minutes. Only inode, size, timestamps, ownership and permissions are inspected;
the profile is never opened by this check. Replacement, removal, changed
metadata, a manual refresh, or an action/configuration change causes a fresh
CLI check. `env NAME=value … bw` commands are followed with those variables
applied, unless they set `PATH` or `HOME`; other command wrappers and portable
profiles use the original short cache. This caches display status only and
grants no vault capability.

### Screen lock

When enabled, the service watches Omarchy's `omarchy.lock` service and
queues the same lock action as the panel button the moment the session locks.
A busy copy or sync cannot drop the event; the service retries until the
session key and index are gone. An open native prompt is dismissed at the
same time.

### Copy

`bw get <field>` (or `bw get item` for card fields, which have no direct CLI
command) is piped through a short-lived filter process into
`wl-copy --sensitive`. The filter reads the CLI's `--response` JSON, emits only
the requested value, closes the copy pipe and exits as soon as that JSON is
complete, so the copy finishes without waiting for the CLI to exit. `wl-copy`
gets its input only then, and only if no lock, sign-out or profile change
happened since the copy was asked for; the check and the hand-over hold the
same mutex a lock takes. The bytes go from pipe to pipe inside the kernel
(`splice`), so the value and the full card object never enter QML, IPC
responses or the long-lived agent. A lock ends a copy still under way, its
waiting `wl-copy` first, so nothing of it is offered. The clipboard
owner is terminated at the configured deadline, on the next copy, on lock and
on sign-out. `--paste-once` is not used because Omarchy's clipboard-history
watcher would consume the single paste while checking the sensitivity flag.
Copy requests must match a capability in the current index. The panel's
countdown is cosmetic; the helper owns the clipboard lifetime.

### Local protocol

The Unix socket and lock file live in a user-owned runtime directory with no
group or world permissions. The socket is mode `0600`, the lock cannot be a
symlink, and every peer's UID is checked. Requests, responses and password
frames have size limits and a protocol version; an incomplete client is
dropped after three seconds. An advisory lock keeps it to one helper per
user.

### Sign-in, sign-out, server

`bw login` runs in a terminal so credentials and two-step codes go to the
CLI's own prompt. A configured server URL is applied with `bw config server`
before login, only while signed out. `bw login` prints a session key when it
succeeds, so OmaWarden then locks the CLI, which makes that key useless, and
clears the terminal screen and scrollback. Sign-out runs `bw logout`, clears the
clipboard and wipes the session, index and recents.

### Client certificates

The optional [`tools/client-certificate.cjs`](tools/client-certificate.cjs)
preload runs inside `bw` only when you add it to the CLI command
([guide](docs/CLIENT-CERTIFICATES.md)). It reads the files named in
`OMAWARDEN_CLIENT_CERT` and `OMAWARDEN_CLIENT_KEY`, refuses a key other users
can read or one with a passphrase, and sets them on Node's default HTTPS
agent. It does nothing else.

## Deliberate limitations

- No password reveal.
- No create, edit, delete, attachments, identities or notes.
- No `bw serve`.
- No session keys in files, configuration, IPC responses or arguments.
- No copy over IPC; secrets are copied from the panel only.
- Only credential-free `http` and `https` URLs from your own vault entries
  can be opened.
