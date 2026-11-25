# Meridian

This branch starts at [FreeCAD PR #31040](https://github.com/FreeCAD/FreeCAD/pull/31040) (`dbfbc8adbfd486129dbb7c64eeaa6ed0bae7f416`, TopoNaming v2).
The FreeCAD changes are in the source tree. The [OCCT series](occt) contains 16 commits in six mailboxes, one per PR. Apply them in filename order to reproduce the combined kernel. The patches include the regression tests and resolve overlaps between the PRs.

## Build with the patched kernel

From the FreeCAD repository root, use Git Bash or a POSIX shell with a fresh sibling directory for OCCT.

```sh
git clone https://github.com/Open-Cascade-SAS/OCCT.git ../OCCT-meridian
git -C ../OCCT-meridian switch -c meridian 89ed87794fbbb6c065b3e905a2f4323cc73bd9b7
git -C ../OCCT-meridian am "$PWD"/contrib/meridian/occt/*.patch
git -C ../OCCT-meridian rev-parse 'HEAD^{tree}'
```

The expected tree is `73ac6b3947a89b87219caf3a00a557aa521ead1e`. The OCCT base is 8.1.0 dev1.
Build and install that OCCT checkout into a separate prefix using the [OCCT build instructions](https://github.com/Open-Cascade-SAS/OCCT/tree/89ed87794fbbb6c065b3e905a2f4323cc73bd9b7). Configure a fresh FreeCAD build with `-DOpenCASCADE_DIR=<directory containing OpenCASCADEConfig.cmake>` from that installation. Check the OpenCASCADE include and library directories in CMake's output. At runtime, use the matching shared libraries. FreeCAD does not apply the patches or rebuild OCCT automatically.

## Included revisions

| Project | Pull request | Original head |
| --- | --- | --- |
| FreeCAD | [#34602](https://github.com/FreeCAD/FreeCAD/pull/34602) | `b8dc822c5c` |
| FreeCAD | [#34671](https://github.com/FreeCAD/FreeCAD/pull/34671) | `59a6814fad` |
| FreeCAD | [#34672](https://github.com/FreeCAD/FreeCAD/pull/34672) | `84c17bcb54` |
| FreeCAD | [#34721](https://github.com/FreeCAD/FreeCAD/pull/34721) | `a24ef2598a` |
| FreeCAD | [#34737](https://github.com/FreeCAD/FreeCAD/pull/34737) | `add1b0a08e` |
| FreeCAD | [#34982](https://github.com/FreeCAD/FreeCAD/pull/34982) | `c37a449e14` |
| OCCT | [#1809](https://github.com/Open-Cascade-SAS/OCCT/pull/1809) | `6f91b570d` |
| OCCT | [#1823](https://github.com/Open-Cascade-SAS/OCCT/pull/1823) | `be1444896` |
| OCCT | [#1825](https://github.com/Open-Cascade-SAS/OCCT/pull/1825) | `4bbcadea3` |
| OCCT | [#1828](https://github.com/Open-Cascade-SAS/OCCT/pull/1828) | `2c14cf082` |
| OCCT | [#1833](https://github.com/Open-Cascade-SAS/OCCT/pull/1833) | `7bec2d752` |
| OCCT | [#1855](https://github.com/Open-Cascade-SAS/OCCT/pull/1855) | `f1ab50b02` |
