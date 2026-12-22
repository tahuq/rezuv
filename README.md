# bawoc

bawoc is an explainer for `ssh_config`, computing the effective options for a destination and attributing every value to its source.

## Why it is hard

OpenSSH lets the earliest occurrence win, contrary to what people expect. A wildcard stanza placed first quietly defeats later specific ones, so your intended identity goes unused.

## Usage

```sh
bawoc db-replica
bawoc --only user,port admin@bastion
bawoc --lint ~/.ssh/config
```

Given a host, it lists non-default settings alongside their origin.

## Resolution

It follows includes where they appear, tests `Match` criteria and expands `%h` style placeholders. Conditions that would execute programs are skipped and marked unknown, unless you explicitly permit them. Options that accumulate, such as identity files and forwards, are listed in the order they will be tried.

## Lint findings

- A wildcard block that shadows a later, more specific one.
- Key paths that are missing or too permissive.
- Agent forwarding enabled for every host.
- Host key checking disabled.
- Aliases defined twice.

## Why agent forwarding is flagged

Anyone with root on the remote machine can use a forwarded agent to sign as you for as long as the session is open. For reaching a host behind another, `ProxyJump` gives the same convenience without exposing the agent, and the warning says so.

## Too many authentication failures

If the agent holds many keys, a server may disconnect before the right one is offered. It tallies what would be tried and recommends restricting identities when appropriate.

## Privacy

It reads configuration files and checks permissions on keys without opening their contents. Nothing is contacted. Use `--redact` before sharing; names become stand-ins but the shape remains visible.

## Comparing with ssh -G

`ssh -G` prints the final values but not where they came from. bawoc agrees with it and adds the origin, and `--verify` runs both and reports any difference.

## Exit status

Returns 0 if resolved, 1 on warnings, 2 on unreadable configuration.

## Canonicalisation

With `CanonicalizeHostname` enabled the client rewrites a short name into a full one and then reads the configuration a second time. This second pass can activate blocks that did not match before, which explains settings that seem to come from nowhere. bawoc prints both passes and marks which values appeared in the second.

## System wide files

Machine level settings come second and merely supply gaps. Distributions often add their own snippets there, and they are attributed like any other source so that an unexpected setting can be traced to a package.

## Portability

Options that only one vendor's build understands are noted when the file may be shared between machines. `IgnoreUnknown` is suggested as the remedy.

## Installing

It needs only the standard library and an existing OpenSSH client for the optional comparison, and it never edits any file it reads.
