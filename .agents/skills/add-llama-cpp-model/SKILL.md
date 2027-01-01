---
name: add-llama-cpp-model
description: Use when asked to add a GGUF model to this repository's llama-server tasks. Register the model in the Taskfile and README, then verify that it starts and responds.
---

# GGUF モデルの追加

1. `origin` から最新の `main` を取得し、`origin/main` から作業ブランチを作成する。
2. 配布元のファイル一覧で、対象の GGUF、量子化形式、画像入力用の `mmproj` の有無を確認する。
3. [taskfiles/server.yml](../../../taskfiles/server.yml) に既存の命名に沿った起動タスクと API のモデル名を追加する。通常は共通の `hf` タスクと既定の起動引数を使う。`HF_REPO` の量子化タグで対象を選べない場合は、`HF_FILE` でファイル名を明示する。[README のモデル一覧](../../../README.md#server-tasks) に新タスクを追記する。
4. 新タスクを `task --dry` で確認する。使用するバイナリの `llama-server --version` に表示されるコミットが現在のサブモジュールと異なる場合や、バイナリがない場合は、[build-llama-cpp](../build-llama-cpp/SKILL.md) の手順でビルドする。モデルは既存の Hugging Face キャッシュに取得し、新タスクで短いテキスト応答を確認する。画像入力対応として追加する場合は、画像１件でも確認する。
5. PR の作成を依頼されている場合は、追加したタスク名と検証結果を添えて作成する。
