# aula-models

The model files of the voices of [aula](https://github.com/lucasavila00/aula), on GitHub Pages.

Git has no model files. The Pages workflow (`.github/workflows/pages.yml`) downloads the pinned files of `phonon/files.tsv` from Hugging Face, checks the size and the SHA-256 of each file, and deploys them at `https://lucasavila00.github.io/aula-models/phonon/<sha256>/<file>`. Each folder has the Apache-2.0 `LICENSE` of the model and the `NOTICE`.

To add or change a file, change `phonon/files.tsv` and the pins in aula in the same change.
