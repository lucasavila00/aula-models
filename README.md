# aula-models

The pins of the model files of the voices of [aula](https://github.com/lucasavila00/aula).

aula loads these files from its asset host, `https://aula.lucasavila.com/aula-models/phonon/<sha256>/<file>`: a Cloudflare R2 bucket behind the Cloudflare CDN (aula #1523). Git has no model files.

`phonon/files.tsv` pins each file: its SHA-256, its size, its name, its source URL and its license group. `apache-2.0` is Phonon 31M and the voice files. `cc-by-nc-4.0` is Phonon 40M, which is gated on Hugging Face. Each folder on the asset host has the `LICENSE` and the `NOTICE` of its group (`phonon/NOTICE`, `phonon/NOTICE-CC-BY-NC-4.0`). A URL that starts with `./` is a file of this repository.

aula's `packages/dev-scripts/phonon-voices.ts` reads `phonon/files.tsv` and writes aula's table of the Phonon voices.

To add or change a file: change `phonon/files.tsv`, upload the file to the bucket at `aula-models/phonon/<sha256>/<file>` with `Cache-Control: public, max-age=31536000, immutable`, and change the pins in aula.
