---
name: update-llama-cpp
description: Use when asked to update this repository's llama.cpp submodule to the latest official release. Verify the build and run a smoke test with a lightweight GGUF model.
---

# llama.cpp の更新

1. `origin` から最新の `main` を取得し、更新した `origin/main` を起点に作業ブランチを作成する。llama.cpp サブモジュールを上流の最新の正式リリースに更新する。
2. [build-llama-cpp](../build-llama-cpp/SKILL.md) の手順に従い、更新後のビルドを確認する。
3. ビルドしたバイナリを軽量な GGUF モデルで起動し、短い応答を生成できることを確認する。
4. PR の作成を依頼されている場合は、更新先のバージョンと検証結果を添えて PR を作成する。
