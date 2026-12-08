# Third-party notices ? Lecture Agent v0.1.4 R8

The corresponding release assets include a copy of the license and notice files found in the verified distribution. The index covers third-party components separately from Lecture Agent?s private application code.

- **Phonon-2 model weights** ? Fermion Research, derived from NVIDIA?s Parakeet TDT 0.6B v3. Distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The vendor notice records the upstream retraining and quantization. Lecture Agent redistributes the verified model container unchanged. [Fermion model card and license](https://huggingface.co/FermionResearch/Phonon-2)
- **Fermion runtime code** ? Apache 2.0. The package retains Fermion?s code license and attribution. [Upstream code license](https://github.com/fermionresearch/phonon/blob/main/LICENSE)
- **PDFium/pypdfium2** ? BSD-style PDFium license and third-party notices. pypdfium2 is available under Apache 2.0 or BSD-3-Clause. Review the bundled build licenses and acknowledgements. [pypdfium2 licensing](https://github.com/pypdfium2-team/pypdfium2#licensing)
- **Fonts and Python dependencies** ? The archive preserves the bundled Anek OFL notice and license files for the packaged dependencies.
- **FFmpeg and libsndfile** ? The PyAV Windows wheel contains FFmpeg shared libraries, including x264 and x265 dependencies. The exact R8 avcodec binary reports LGPL version 3 or later. The bundled SoundFile runtime uses libsndfile 1.2.2 and includes its COPYING file. A top-level wheel license or notice archive alone does not establish compliance for all included binaries. Public distribution is on hold until the exact corresponding source, build information, codec license provenance and license notices have been verified and supplied as applicable. [FFmpeg guidance](https://www.ffmpeg.org/legal.html)

The v0.1.4 release download is held in draft. This index describes the reviewed artifact, rather than a blanket clearance of all dependency redistribution requirements.
