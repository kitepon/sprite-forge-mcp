# INSTALL — sprite-forge-mcp セットアップ

このリポジトリは推論を持たないオーケストレータ。生成は **ComfyUI を動かす CUDA GPU マシン**が行う。

## 構成

- **backend**（FastAPI＋FastMCP、WebUI も配信）：Python 3.13。Docker でも `uv` でも動く。
- **GPU マシン**：ComfyUI。LoRA 学習もする場合は **Windows** で、SSH/SCP で入れるようにする。

## 1. GPU マシン

1. ComfyUI を入れ、[docs/models.md](docs/models.md) のモデルとカスタムノードを配置する。開発環境は RTX 5090 32GB。
2. LAN 越しに使う場合は ComfyUI を `8188` で公開し、backend から `curl http://<gpu-box>:8188/system_stats` が返ることを確かめる。

### LoRA 学習（任意）

- sd-scripts を `C:\sd-scripts` に置く。
- Python 仮想環境を `C:\sf\venv` に作り、sd-scripts の依存と CUDA 版 torch を入れる。
- このリポジトリの `box/*.py` を `C:\sf\` に置く。
- LoRA の出力先が作者の環境と違うので、backend 側の `SPRITEFORGE_BOX_LORAS` に ComfyUI の `models\loras` を指定する。

## 2. backend

```bash
git clone https://github.com/kitepon/sprite-forge-mcp.git && cd sprite-forge-mcp
uv sync
export SPRITEFORGE_COMFY_URL=http://<gpu-box>:8188
export SPRITEFORGE_BOX_SSH=<ssh-host>   # 学習する場合。鍵認証
uv run uvicorn backend.app:app --host 127.0.0.1 --port 8765
```

backend は `.env` を読まない。環境変数は [.env.example](.env.example) にある。

Docker の場合は `compose.yaml` の `ports` のアドレスを自分のホストに直してから `docker compose up -d --build`（公開ポート 8766）。Compose は `.env` の値を差し込み、`SPRITEFORGE_SSH_DIR`（既定 `/home/kite/.ssh`）の鍵をコンテナへ渡す。制作データは `.cache/` に残る。

認証機能は無い。信頼できるネットワーク内で使う。

## 3. 動作確認

- `curl <host>:8765/api/gpu` が GPU の状態を返す（Docker は 8766）。
- WebUI：`http://<host>:8765/`
- MCP：`http://<host>:8765/mcp/`（streamable HTTP）
