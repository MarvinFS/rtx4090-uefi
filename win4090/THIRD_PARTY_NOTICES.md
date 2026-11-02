# Notices

Le cœur vient de [JustAResearcher/gpu-unlock-ada](https://github.com/JustAResearcher/gpu-unlock-ada/tree/491925c1079435e260137b9f3526066e764de830), GPL-2.0-only, dérivé du travail antérieur cité dans ses sources. Licence reproduite dans `LICENSE`.

La couche UEFI et la fixture viennent de [impacifist/Windows-GPU-UNLOCK](https://github.com/impacifist/Windows-GPU-UNLOCK/tree/9352abd27480203ea146f766e7c96957912d148a), GPL-2.0-only. Notices complètes : `UPSTREAM-WINDOWS-NOTICES.md` ; licences annexes : `LICENSES/`.

En-têtes TianoCore EDK II, commit `c1415771ac592ad8509351c46cd3cda4f38d7d52`, BSD-2-Clause-Patent. Licence : `vendor/edk2/License.txt` ; inventaire : `vendor/edk2/headers.json`. Notices propres à chaque fichier conservées.

Les fichiers firmware NVIDIA et le payload généré restent des entrées externes aux tests, avec leurs propres conditions. Ce répertoire ne les contient pas. Les hashes et formats décrits ne représentent pas une autorisation de redistribution des binaires.

`release.c` adapts the display-ownership sequence of TOTORONG's [AD103_win_unlocker](https://huggingface.co/TOTORONG/AD103_win_unlocker) (revision `51df9c17ec89eb8486df52cc9079dde4bd1f9974`, `ownership.c` and `handoff.inc`), GPL-2.0-only.

The upstream bridge handling in `port.c` and the non-recursive and skipped display reconnect in `release.c` follow findings from [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) (commit `182c5ba`), GPL-2.0. The code is written for this app; see `CHANGES.md`.
