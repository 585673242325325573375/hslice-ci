# hslice-ci

Windows 构建流水线，用于 H-Slice（SENAndrhevn23/H-Slice，0.2.4）源码的编译与迭代。

- 源码不存放在本仓库，构建时从上游 `shallow clone`。
- 改动以补丁形式放在 `patches/`，通过 workflow_dispatch 的 `patch_file` 输入应用。
- 产物：`H-Slice_0.2.4_windows`（Actions artifact，含 exe + assets）。
