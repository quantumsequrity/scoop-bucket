# Scoop packages of Quantum Sequrity

For Windows 10 or newer and Windows Server 2016 or newer.

| Package | What it does |
|---|---|
| [qnsqy-cbom](https://github.com/quantumsequrity/qnsqy-cbom) | Finds out where classical cryptography is being used in your systems, and what to use instead. It writes a Cryptography Bill of Materials (CBOM), fully offline. |

```powershell
scoop bucket add quantumsequrity https://github.com/quantumsequrity/scoop-bucket
scoop install qnsqy-cbom
qnsqy-cbom scan .
```

[Scoop](https://scoop.sh) downloads the archive of the [signed release](https://github.com/quantumsequrity/qnsqy-cbom/releases) and compares its SHA-256 with the one in this repository.

The tool also comes through npm, Homebrew, apt and dnf, and as a container image: [all ways to install it](https://github.com/quantumsequrity/qnsqy-cbom#install).

Apache-2.0
