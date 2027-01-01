---
name: build-llama-cpp
description: Use when asked to build or verify llama.cpp in this repository. Use the repository's Taskfile for macOS Metal, Linux CPU, or Linux ROCm/HIP builds.
---

# llama.cpp のビルド

1. 前提とサブモジュールの初期化は [README](../../../README.md#checkout-and-build) を参照する。通常は `task release:configure` と `task release:build` を使う。Linux で AMD GPU 向けのビルドを依頼された場合は `task release:hip` を使い、[ビルド詳細](references/build.md#amd-gpu-build-on-linux) に沿って実機の ROCm SDK と GPU ターゲットを選ぶ。
2. 成果物は既定の `build/`（macOS）、`build-linux/`（Linux CPU）、`build-linux-hip/`（HIP）に置く。既存の成果物と分ける場合は一時ディレクトリを作り、構成・ビルド・確認で同じ `BUILD_DIR` を使う。HIP を一時ディレクトリにビルドする場合は、[ビルド詳細](references/build.md#amd-gpu-build-on-linux) の個別タスクを使う。ビルドログを保存する場合は成果物と同じディレクトリに置く。
3. ビルドした `llama-server --version` でバージョンとコミットを確認する。Metal と HIP では `task server:list-devices` で対象 GPU の認識も確認する。HIP のデバイス確認には `BACKEND=hip` を指定する。結果には検証した環境と成果物の場所を記載する。
