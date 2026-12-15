# ciag-poc-changelog

Minimal mirror repository used only for CI workflow security triage
verification. It reproduces three release-notes workflow patterns in a
harmless way: a changelog builder step output is interpolated into a
shell `run:` step. All payloads are inert markers (echo of a fixed
string). No upstream project code is included.
