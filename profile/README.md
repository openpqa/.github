# OpenPQA

**Open Post-Quantum Attestation.** An open, noncommercial project with one aim: that whoever owns a machine can move its identity to post-quantum cryptography themselves, at low cost, with nothing taken on faith, and without replacing the machine or asking permission.

The argument is on the website. This organization holds what you can check.

| Where | What is there |
|---|---|
| [openpqa.org](https://openpqa.org) | The manifesto, and [where every figure in it comes from](https://openpqa.org/evidence) |
| [openpqa/openpqa.org](https://github.com/openpqa/openpqa.org) | Every file the website serves, as served, so the published page can be compared with the one you received |
| [openpqa/evidence](https://github.com/openpqa/evidence) | The documents behind the manifesto’s statements: numbered copies, one folder per revision of the manifesto, with a signed and timestamped ledger |
| Software and hardware | Nothing released yet. Each piece will get a repository of its own here when it can be demonstrated and reproduced by others |

## Checking our work

- **The site.** Compare any served file with its copy: `curl -s https://openpqa.org/ | shasum -a 256` against `index.html` in [openpqa/openpqa.org](https://github.com/openpqa/openpqa.org).
- **The evidence.** Each revision’s folder carries a checksum list, a signature and two independent timestamps. The commands are in the [evidence README](https://github.com/openpqa/evidence#checking-the-copies). Evidence key: Ed25519, fingerprint `SHA256:OExI6qMJF+aWjNm2dwOYMi/tx93a+NMbwWp4sIjwsss`.
- **A statement that does not hold.** Open an issue on the repository it belongs to, or write to us. Corrections are recorded on the evidence page, and a corrected manifesto gets a new revision number.

## Status

Founded in December 2026. Research stage. The manifesto is at revision 2, of 11 December 2026. No specification, software or hardware has been released.

## Contact

<contact@openpqa.org>. Security reports: <security@openpqa.org>, and see the [security policy](https://github.com/openpqa/.github/blob/main/SECURITY.md).
