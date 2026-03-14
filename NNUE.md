NNUE files are currently served through [Google Drive](https://drive.google.com/drive/folders/1d4HROM-7nbSpkQGt4e4TMEcmcVa00XoE?usp=sharing), which contains all past NNUE files, as well as a brief document with an overview of all past changes. In versions with incbin (since July 15, 2024), a NNUE net will be directly embedded into the Prolix executable, and is used by default. 

## Compatibility between Prolix versions

Prolix NNUE inference is backwards compatible (with minor code changes), but not forwards compatible. As of the writing of this page, the major cutoffs in architecture support are output buckets (September 2, 2024), horizontal mirroring/input buckets (February 10, 2025), and multilayer (February 5, 2026).

## Training and Data Origins

NNUE files have been trained with various versions of [bullet](https://github.com/jw1912/bullet) and [bullet-legacy](https://github.com/jw1912/bullet/tree/legacy), using original data [generated](https://github.com/sscg13/Prolix/blob/main/src/datagen/datagen.cpp) by Prolix.

## Compatibility with Oranj

Prolix and Oranj currently are both able to support each other's single layer NNUE architectures. Run the [converters](https://github.com/sscg13/Prolix-tools) to translate nets from one format to the other.