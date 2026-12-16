### 0.0.4







* add FetchContent-based instructions for using MulleVideo as a CMake subproject
* document that closing an already-closed AVI writer is a no-op that returns YES
* document that JPGCDataWithQuality: converts non-RGBA images to RGBA before encoding



* Replace the CMake FetchContent subproject integration with mulle-sde and clib based add instructions
* Point the mulle-sde links at mulle-sde.github.io and note that MulleVideo is part of MulleUI



* add BRAIN.md manifest and TOC.md index describing the mulle-video howto bundles
* correct stale `asset/dox/TOC.md` references to `asset/dox/api/toc/index.md` in coder, debugger, and verifier howtos
* rewrite AGENTS.md into a compact command map covering build, style, memory, and mulle-objc rules



* JPEG encoding now converts the source image to RGBA before handing it to the encoder, fixing garbled or failed encoding for images not already in RGBA format
* closing a movie writer more than once is now a safe no-op, preventing a NULL dereference when finalization closes an already-closed writer

### 0.0.3






* add CMake subproject integration instructions listing all required dependencies as git submodules
* rename build-time dependency mulle-objc-list to mulle-objc-tools

### 0.0.2

Various small improvements

### 0.0.1

Various small improvements
