# SnmpLens MIB index

The index [SnmpLens](https://github.com/SnmpLens/SnmpLens) uses to answer "which MIB defines this OID?" and to fetch
that MIB with everything it imports.

Each [release](../../releases) is one build: `mib-index.gz`, and for each source `mib-symbols-<source>.gz`, the name,
OID and kind of every definition its modules hold, each file with its Ed25519 signature (`.sig`), and a report of what
changed since the previous build.

## What it holds

For each module of each source: the file that is the module, its SHA-256, its size, the modules it imports and the
OID subtrees it defines. Facts, and no MIB: the files belong to their authors, and SnmpLens downloads one from its
source, at the commit the index names, only when someone asks for it, then checks it against the checksum.

The sources, and what each says of its files, are declared in
[`pkg/mibindex/sources.json`](https://github.com/SnmpLens/SnmpLens/blob/main/pkg/mibindex/sources.json).

## How it is built

Every Monday, [`publish.yml`](.github/workflows/publish.yml) runs SnmpLens's
[`mib-index.yml`](https://github.com/SnmpLens/SnmpLens/blob/main/.github/workflows/mib-index.yml):

1. Each source is fetched as it is that day, its MIB folders only.
2. SnmpLens's own MIB engine reads every file the way the application reads its library, with no secret and no
   write permission.
3. If a module changed, a second job signs the index with this repository's key, checks the signature against the
   key SnmpLens embeds, and releases it with a provenance attestation.

A build is reproducible: `go run ./tools/mibindex fetch -at mib-index.gz -dir DIR`, then `build`, in a checkout of
SnmpLens, gives the same modules.

## Checking a release

```sh
gh attestation verify mib-index.gz --repo SnmpLens/mib-index
go run ./tools/mibindex verify mib-index.gz mib-index.gz.sig   # in a checkout of SnmpLens
```

## License

The index and the files of names are dedicated to the public domain under [CC0 1.0](LICENSE): anyone may use them for
anything, without asking. It covers what this repository publishes, facts about MIBs, and not the MIBs themselves,
which belong to their authors.
