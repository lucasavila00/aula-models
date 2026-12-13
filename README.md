# aula-models

The model files of the voices of [aula](https://github.com/lucasavila00/aula), on GitHub Pages.

Git has no model files. The Pages workflow (`.github/workflows/pages.yml`) downloads the pinned files of `phonon/files.tsv` from Hugging Face, checks the size and the SHA-256 of each file, and deploys them at `https://lucasavila00.github.io/aula-models/phonon/<sha256>/<file>`. Each row of `files.tsv` names its license group: `apache-2.0` (Phonon 31M and the voice files) or `cc-by-nc-4.0` (Phonon 40M, gated on Hugging Face: its downloads use the `HF_TOKEN` secret). Each folder has the `LICENSE` and the `NOTICE` of its group (`phonon/NOTICE`, `phonon/NOTICE-CC-BY-NC-4.0`). A URL that starts with `./` is a file of this repository.

To add or change a file, change `phonon/files.tsv` and the pins in aula in the same change.
