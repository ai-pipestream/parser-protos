# Agent rules for parser-protos

This repo is the wire contract for the PDF parser fleet: package
`ai.protomolt.parse.pdf.v1`, service `PdfBackendService` (Probe, Parse,
Render, GetServiceInfo, ParseStream). It stands alone.

- **Not the pipestream platform.** This project has nothing to do with
  `/work/main/pipestream-ai` or the `pipestream-protos` repo. Never add this
  contract there, never import their protos here, never touch that checkout
  from this project. (History: the contract briefly lived in
  `pipestream-protos` as a `pdf-backend` module and was reverted on
  2026-09-04. Do not repeat that.)
- **Additive only, forever.** Never renumber, retype, rename, or remove a
  field, enum value, message, or RPC. New fields, families, and messages are
  always safe.
- **Twin copies.** gRParse `backends/pdf_backend_{types,service}.proto` must
  stay identical to the files here. A contract change lands in both, same
  bytes, then the three backend repos advance `PDF_PROTOS_COMMIT` and the
  per-file sha256 pins in their `CMakeLists.txt`.
- **Consumers:** gRParse (vendored copies), grpc-pdfium, grpc-qparse,
  grpc-poppler (pinned raw download from this repo at a commit).
- Remotes: `git.rokkon.com/ai-pipestream/parser-protos` (origin) and a
  GitHub mirror at `github.com/ai-pipestream/parser-protos`. Push to both;
  never force-push.

## Reviews and merges

- A `BLOCK` means a problem in the code, and the reviewer names it: the file
  and the behaviour that is wrong. CI that has not finished, a reviewer
  standing aside or recusing, and a conflict with main are not a `BLOCK`.
- Open pull requests are brought together on the `develop` branch to integrate
  and test them. `develop` reaches main only through the approval gate.
- Reviews stay on each pull request, not on the `develop` branch.
- No script checks the approval gate in this repository yet. Every change to
  main goes through a pull request and this gate, from `develop` or directly:
  two reviews of each pull request with a `PASS` at its head, posted by two
  different reviewers who did not write it, and no unresolved `BLOCK`.
  Dependency bumps keep the rule that gRParse's `AGENTS.md` gives for them.
  This comes before any other line in this repository that says to push or
  merge to `main`, or that sends pull requests to another branch.
- A new commit alone does not resolve a `BLOCK`. Its reviewer withdraws it
  with a later `PASS`, or a reviewer of the new head says in the `PASS` that
  the finding is fixed.
- A pull request keeps main as its base, and a conflict is fixed on its own
  branch, where it is reviewed.
