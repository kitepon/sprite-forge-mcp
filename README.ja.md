<p align="center">
  <img src=".github/og.svg" alt="sprite-forge-mcp — ローカルGPUのゲーム用スプライト生成スタジオ。人間のWebUIとAIエージェント(MCP)の二面" width="100%">
</p>

# sprite-forge-mcp

[![license: MIT](https://img.shields.io/github/license/kitepon/sprite-forge-mcp?color=blue)](LICENSE)
[![python](https://img.shields.io/badge/python-3.13%2B-3776ab?logo=python&logoColor=white)](pyproject.toml)
[![MCP](https://img.shields.io/badge/MCP-FastMCP-4c8dff?logo=anthropic&logoColor=white)](https://modelcontextprotocol.io)
[![backend: ComfyUI](https://img.shields.io/badge/backend-ComfyUI-7ee08a)](https://github.com/comfyanonymous/ComfyUI)

[English](README.md) · **日本語**

> **参考画像からキャラクターを覚えさせ、設定画や透過スプライトを描く。あなた(WebUI)でも、あなたのAIエージェント(MCP)でも動かせる。**

<p align="center">
  <img src=".github/character-bible.png" alt="sprite-forge が生成したキャラバイブル（モデルシート）— ターンアラウンド・表情・アクション・別衣装を一貫したキャラで" width="76%">
</p>
<p align="center"><sub>設定画の例：ターンアラウンド・表情・アクション・別衣装。スプライトは透過RGBAで出力できる：</sub></p>
<p align="center">
  <img src=".github/example-output.png" alt="チェッカー背景の透過RGBAスプライト出力（四隅透過・クリーンmatte）" width="92%">
</p>

`sprite-forge` はローカルの [ComfyUI](https://github.com/comfyanonymous/ComfyUI) を使うキャラクタースタジオ。参考画像を集め、**キャラLoRA**（必要なら**画風LoRA**も）を学習し、プレビューで確かめ、**設定画**をパネルごとに作り、**透過RGBAスプライト**を描く。

1つの Python バックエンドが **2つの顔**を持つ：人間向けの **WebUI** と、エージェント向けの **FastMCP サーバ**（Claude / Codex / 任意の MCP クライアント）。両者は**同じ `backend/services.py`** と同じ記録を使う。推論と学習は GPU マシンで行い、バックエンドはローカル推論をしない。

> *MCP = [Model Context Protocol](https://modelcontextprotocol.io)。Claude Code 等のエージェントにツールを差し込む公開標準。*

**状態：** 作者は、Linux サーバー上の Docker でバックエンドを、Windows の RTX 5090 機で ComfyUI と学習を動かしている。MIT。

## ComfyUI を直接使うのではダメなの？

エンジンは ComfyUI。sprite-forge はその周りを足す：

- **二つの顔・一つのロジック** — 段階的に進める WebUI **と** エージェント用 MCP サーバ。ノードグラフを手配線しない。
- **単発画像でなくキャラのパイプライン** — 参考画像 → LoRA → プレビュー → 設定画 → 新しい絵。
- **戻れる記録** — 教材・説明・LoRA・採用パネル・ジョブ履歴を、キャラと画風ごとに残す。
- **測るが、弾かない** — 四隅の透過度・画像寸法・bbox の差は数値で返し、合否はあなたが画像を見て決める。

## アーキテクチャ

```mermaid
flowchart LR
    H["🧑‍🎨 人間<br/>WebUI"] -->|HTTP / SSE| B
    A["🤖 エージェント<br/>Claude / Codex · MCP"] -->|/mcp/| B
    subgraph control["サーバー（バックエンド）"]
      B["sprite-forge backend<br/>FastAPI + FastMCP → shared services.py"]
    end
    subgraph gpu["GPU マシン"]
      C["ComfyUI<br/>Anima · LoRA · JoyAI · ToonOut · SAM 3.1 · Qwen3-VL"]
      T["sd-scripts<br/>LoRA training"]
    end
    B -->|HTTP| C
    B -->|SSH / SCP| T
```

## パイプライン — 各段階で画像を見て直す

```
① 教材      create_character → add_samples / set_caption → samples.png を確認
② LoRA      train_character_lora（指示した時だけ） → preview_character → 必要なら直して学習し直す
③ 設定画    generate_character_bible → retry_panel（候補） → adopt_panel → generate_from_bible
   画風      create_style → add_style_samples → train_style_lora（保存した画風。キャラに重ねるか、単独で描く）
```

キャラは1フォルダ（`.cache/characters/<name>/`）、画風も同じ（`.cache/styles/<name>/`）。
画風の語句はプロンプトに埋め込まない。画風は画像と LoRA で決まる。学習を始めない限り再学習しない。
既定の設定画はターンアラウンド・体型・表情・アクション・衣装・ちび・小物のパネルで、構成は編集できる。

## 要件

これは **リモートGPUオーケストレータ＝単体では何も生成しない**。必要なのは：

- HTTP で到達できる **CUDA GPU 上の ComfyUI**（開発環境は RTX 5090 32GB）。
- **[docs/models.md](docs/models.md)** のモデルとカスタムノード：Anima、Anima-Control-Pose、JoyAI-Image-Edit-Plus、ToonOut（ComfyUI-RMBG）、SAM 3.1、コメント解釈用の Qwen3-VL-32B-Instruct。
- LoRA 学習には、SSH で入れる `sd-scripts` 入りの **Windows** GPU 機（[INSTALL.md](INSTALL.md)）。
- backend 用に **Python 3.13** と `uv`（または Docker）。

## クイックスタート

```bash
git clone https://github.com/kitepon/sprite-forge-mcp.git && cd sprite-forge-mcp
uv sync
export SPRITEFORGE_COMFY_URL=http://<gpu-box>:8188
export SPRITEFORGE_BOX_SSH=<ssh-host>      # LoRA 学習用
uv run uvicorn backend.app:app --host 127.0.0.1 --port 8765
```

Docker なら `docker compose up -d --build`（`compose.yaml` の `ports` のアドレスを自分のホストに直す。公開ポートは 8766）。

- **WebUI** → `http://<host>:8765/`  ·  **疎通** → `curl <host>:8765/api/gpu`
- **MCP endpoint** → `http://<host>:8765/mcp/`（streamable HTTP。エージェントの CLI に登録する）

認証機能は無い。信頼できるネットワーク内で使う。

## MCP ツール（エージェントの顔）

MCP と REST は同じ `Services` の関数を呼び、既定値はその定義だけが持つ。

| 分類 | ツール |
|---|---|
| 状態・ジョブ | `gpu_status` · `list_loras` · `list_jobs` · `job_status` · `train_status` · `bible_status` |
| 画像・スプライト | `generate_base` · `generate_sprite` · `refine_image` · `make_mask` · `generate_variant` · `make_transparent` · `pixelize` |
| キャラクター | `create_character` · `add_samples` · `remove_sample` · `set_caption` · `character_info` · `list_characters` · `delete_character` · `set_character_style` · `set_character_strength` |
| 学習・プレビュー | `prepare_training` · `start_learning` · `confirm_learning` · `confirm_training_observations` · `train_character_lora` · `preview_character` · `preview_character_pair` · `start_preview_pair` · `preview_reviews` · `save_preview_review` · `correct_preview_interpretation` · `relearn_preview` · `grow_lora_from_preview` · `adopt_preview_lora` |
| コメント解釈 | `save_comment` · `interpret_comment` · `interpret_saved_comment` · `confirm_comment_intent` · `list_comment_intents` |
| 設定画 | `generate_character_bible` · `list_bible_panels` · `retry_panel` · `retry_all_panels` · `adopt_panel` · `redraw_panel` · `grow_lora_from_panels` · `generate_from_bible` · `get_sheet_layout` · `save_sheet_layout` · `confirm_sheet_layout` · `discard_sheet_layout` |
| 画風 | `create_style` · `add_style_samples` · `remove_style_sample` · `set_style_caption` · `style_info` · `list_styles` · `delete_style` · `train_style_lora` · `generate_image` |

## 設計原則

- **測るが、弾かない。**
- **画風はプロンプトでなく画像が持つ。**
- **GPU は待つ。時間切れにしない。**
- **手描きしない。** 言葉・マスク・点で指し、モデルに描かせる。
- **黙って代替しない。** 失敗は段階と理由を出す。

## ドキュメント

- **[INSTALL.md](INSTALL.md)** — セットアップ
- **[docs/models.md](docs/models.md)** — モデルの入手先・配置・必須ノード
- **[AGENTS.md](AGENTS.md)** — 作業規範と現在の設計方針の正本
- **[docs/](docs/)** — 設計と経緯の文書（古いものは以前の版の記述）

## ライセンス

[MIT](LICENSE)。モデル重みは**含まない**＝各自で取得（[docs/models.md](docs/models.md)）。ライセンスはモデルごと（Anima と Anima-Control-Pose は非商用モデルライセンス）。
