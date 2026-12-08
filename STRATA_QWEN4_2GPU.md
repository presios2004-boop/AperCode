# Strata（Docker）で Qwen4-35B-A3B を RTX 2 枚で動かす手順

確認した環境: Strata 0.2.28（build 0.1.75.2）、Docker イメージ `ghcr.io/niko1221/strata:latest-cuda13`、
RTX 5060 Ti 16GB × 2、RAM 64GB、Linux Mint。確認日 2026-12-06。

## 要点

| 項目 | 内容 |
|---|---|
| 使うモデル | **GGUF 版 `UD-Q4_K_XL`**（Unsloth）。配布パック（Compact / Balanced / Ultra の `.strata`）は使わない |
| 2 枚になる理由 | パック用エンジン `strata-q4-lite` は 1 枚専用（0.2.28 でも未対応。GitHub #7880 #8000 #8011）。GGUF 版のエンジンはレイヤー分割ができる |
| 2 枚の指定 | 環境変数 `GPU_ROLES=1=main,0=helper` |
| MTP（下書き） | 環境変数 **`DRAFTING=mtp`**。`on` は使えない（値は `auto / mtp / dflash2 / off`） |
| 結果 | 0〜20 層を CUDA0、21〜39 層を CUDA1 が受け持つ。デコード 150〜155 tok/s、MTP の当たり 83〜84%（400 トークン） |
| 設定の元 | Docker 版は起動のたびに環境変数から設定（preset）を書き直す。**設定は環境変数で渡す** |

コンテナはモデルごとに分けて持つ。

| コンテナ名 | 中身 |
|---|---|
| `strata` | Qwen3.8-Flash-Next（IQ3_S、Vision あり） |
| `strata-qwen4` | Qwen4-35B-A3B（UD-Q4_K_XL、2 枚、MTP、Vision あり） |

同じポート（127.0.0.1:8080）と GPU を使うので、同時には動かせない。GPU 版の Ollama も止めておく。

### 重要: コンテナごとに `PRESET` と `API_KEY` を分けて持たせる

Docker 版は、環境変数で渡した設定を preset（既定の名前は `docker`）に保存し、渡していない項目は保存した値を使う。
2 つのコンテナが同じ preset を使うと、片方を起動したときにもう片方のモデルが書き換わる
（実際に、Qwen3.8 のコンテナが Qwen4 を読み込んで起動した）。
preset の名前を変えると新しい API キーが作られることがあるので、キーも環境変数で固定する。

| コンテナ | 環境変数（モデル関係） |
|---|---|
| `strata` | `MODEL=IQ3_S` `CONTEXT=128k` `KV=q4_0` `VISION=on` `DRAFTING=auto` **`PRESET=qwen38`** `API_KEY=...` |
| `strata-qwen4` | `FAMILY=qwen4-35b-a3b` `MODEL=UD-Q4_K_XL` `CONTEXT=131072` `KV=int8` `VISION=on` `DRAFTING=mtp` **`PRESET=qwen4`** `API_KEY=...` |

どちらにも `GPU_ROLES=1=main,0=helper` を入れる。

---

## 1. 設定ファイルを 2 つ作る（Qwen3.8 用・Qwen4 用）

API キーは表示しない。今のコンテナ（`strata`）の環境変数とキーを引き継ぎ、モデルと preset の名前を足す。

```bash
docker stop ollama 2>/dev/null
mkdir -p ~/strata-q4 && cd ~/strata-q4
KEY=$(docker exec strata strata launch --show-key --preset docker 2>/dev/null | tail -1)
[ ${#KEY} -ge 16 ] && echo "キー取得 OK" || echo "キーが取れません（ここで止める）"
docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' strata \
  | grep -v -E '^(FAMILY|MODEL|MODEL_PATH|CONTEXT|KV|VISION|DRAFTING|PRESET|API_KEY|PATH)=' > base.env
grep -q '^GPU_ROLES=' base.env || echo 'GPU_ROLES=1=main,0=helper' >> base.env

# Qwen3.8 用
cp base.env strata-q38.env
printf '%s\n' MODEL=IQ3_S CONTEXT=128k KV=q4_0 VISION=on DRAFTING=auto PRESET=qwen38 >> strata-q38.env
echo "API_KEY=$KEY" >> strata-q38.env

# Qwen4 用
cp base.env strata-q4.env
printf '%s\n' FAMILY=qwen4-35b-a3b MODEL=UD-Q4_K_XL CONTEXT=131072 KV=int8 VISION=on DRAFTING=mtp PRESET=qwen4 >> strata-q4.env
echo "API_KEY=$KEY" >> strata-q4.env

rm base.env; chmod 600 strata-q38.env strata-q4.env
grep -v API_KEY strata-q38.env | grep -E '^(MODEL|DRAFTING|GPU_ROLES|VISION|PRESET)='
grep -v API_KEY strata-q4.env  | grep -E '^(FAMILY|MODEL|DRAFTING|GPU_ROLES|VISION|PRESET)='
```

- 設定ファイルには API キーが入るので、人に渡したり公開したりしない（`chmod 600` 済み）。
- `GPU_ROLES` の main は、レイヤー分割の最後の段（出力・MTP）を受け持つカード。2 枚が同じ型なら、PCIe の帯域が広い方を helper にしてよい（ログの `link xx GB/s` で確認できる）。
- `MODEL=IQ3_S` が複数のモデル系列にあると言われたら、`strata-q38.env` に `FAMILY=qwen` を足す。

## 2. コンテナを作り直して、Qwen4 を起動する

ポート・データの指定は今のコンテナに合わせる
（`docker inspect strata` で確認。この PC では `-p 127.0.0.1:8080:8080 -v strata-data:/data`）。
モデルはデータ（`strata-data`）に残るので、コンテナを消してもダウンロードし直しはしない。

```bash
docker stop strata strata-qwen4 2>/dev/null; docker rm strata strata-qwen4 2>/dev/null
# Qwen3.8 のコンテナは作るだけ（起動しない）
docker create --name strata --gpus all -p 127.0.0.1:8080:8080 -v strata-data:/data \
  --env-file ~/strata-q4/strata-q38.env ghcr.io/niko1221/strata:latest-cuda13
# Qwen4 のコンテナを作って起動する
docker run -d --name strata-qwen4 --gpus all -p 127.0.0.1:8080:8080 -v strata-data:/data \
  --env-file ~/strata-q4/strata-q4.env ghcr.io/niko1221/strata:latest-cuda13
docker logs -f strata-qwen4
```

- Qwen4 の最初の起動でモデルをダウンロードする（20GB 以上）。新しい preset の最初の起動は調整（tuning）が入って少し長い。
- `Drafting: MTP` と `Strata is serving.` が出たら、Ctrl+C でログの表示を抜ける（コンテナは止まらない）。

## 3. 2 枚と MTP が効いているか確かめる

```bash
# 起動オプション: --layer-split と --mtp が付いているか
docker exec strata-qwen4 sh -c 'grep "engine started" /data/state/strata/launch/docker.engine.log | tail -1 \
  | grep -o -E "\-\-mtp[^ ]* [^ ]+|\-\-spec [0-9]+|\-\-layer-split [^ ]+"'
# 2 枚で分けたか（Qwen4 は 40 層なので最後は 39）
docker exec strata-qwen4 sh -c 'grep "layer split: layers" /data/state/strata/launch/docker.engine.log | tail -1'
nvidia-smi --query-gpu=index,memory.used,memory.total --format=csv
```

期待する表示:

```
--layer-split auto
--mtp /data/Strata-data/models/qwen4-35b-a3b/mtp-rt
--spec 3
strata serve: layer split: layers 0-20 (CUDA0), 21-39 (CUDA1), one hand-off per window
```

nvidia-smi で 2 枚とも 12〜13GB ほど使っていれば、両方にモデルが載っている。

実際に文章を作らせて、読み込まれているモデル・MTP の当たり・速さを見る（キーは表示しない）:

```bash
KEY=$(grep '^API_KEY=' ~/strata-q4/strata-q4.env | cut -d= -f2-)
curl -s http://127.0.0.1:8080/v1/models -H "Authorization: Bearer $KEY" | grep -o '"id": "[^"]*"'
curl -s http://127.0.0.1:8080/v1/chat/completions -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Pythonでクイックソートを書いて説明して"}],"max_tokens":400}' | head -c 200; echo
docker exec strata-qwen4 sh -c 'grep "generated in" /data/state/strata/launch/docker.engine.log | tail -2'
```

- モデルの id が `qwen4-35b-a3b-ud-q4_k_xl` になっていること。
- `400 generated in 2583 ms (154.8 tok/s), drafts accepted 226 of 268` のように、`drafts accepted` が 0 より大きければ MTP が効いている。
- `suffix drafts: ...` の行は別の仕組み（繰り返しの当て込み）なので、MTP の判断には使わない。

## 4. 切り替え

```bash
# Qwen4 にする
docker stop strata && docker start strata-qwen4
# Qwen3.8 に戻す
docker stop strata-qwen4 && docker start strata
```

切り替えたら、上の `/v1/models` で読み込まれているモデルを確かめる。

LLM 比較ベンチ（`bench/llm_compare.py`、v2.13.5 以降）では、
「Strata / Qwen4-35B-A3B」「Strata / Qwen3.8-Flash-Next」の「これに切り替え」で同じことをする
（期待するモデルが読み込まれるまで「使える」にしない）。

AperCode から使うときのモデル名は `qwen4-35b-a3b-ud-q4_k_xl`（Qwen3.8 は `qwen3.8-flash-next-iq3_s`）。

---

## うまくいかないとき

| 症状 | 原因と対処 |
|---|---|
| 1 枚しか使わない（設定に `"gpu": 1` のように番号 1 つ） | 配布パック（`*-balanced` など）を使っている。`MODEL=UD-Q4_K_XL` にする |
| `layer split` の行が出ない | `GPU_ROLES` が無い。設定ファイルに `GPU_ROLES=1=main,0=helper` を入れてコンテナを作り直す |
| 起動オプションに `--mtp` が無い | `DRAFTING` が無いか `on` になっている。`DRAFTING=mtp` にしてコンテナを作り直す |
| `--mtp` はあるのに `drafts accepted 0 of 0` が続く | 2 枚に分けたときに MTP が外れる不具合（#7893）。`strata-q4.env` に `STRATA_MTP_KEEP=1` を足して作り直す |
| Qwen3.8 のコンテナなのに Qwen4 が起動する（またはその逆） | 2 つのコンテナが同じ preset を使っている。それぞれに `PRESET`・`MODEL` を入れて作り直す（上の「重要」） |
| preset を分けたら API キーが変わった | 設定ファイルに `API_KEY=` を入れて作り直す（AperCode の接続先のキーと同じにする） |
| `/data/install/*.json` を手で直しても戻る | Docker 版は起動のたびに環境変数から設定を書き直す。設定は環境変数で渡す |
| 画像の読み込み（Vision）で起動しない | `VISION=off` にして切り分ける |
| GPU のメモリが足りない（out of memory） | GPU 版の Ollama など、ほかに GPU を使うものを止める。`CONTEXT` を 65536 に下げる |

コンテナを作り直すとき（設定ファイルを変えたあと）:

```bash
docker stop strata-qwen4 && docker rm strata-qwen4
docker run -d --name strata-qwen4 --gpus all -p 127.0.0.1:8080:8080 -v strata-data:/data \
  --env-file ~/strata-q4/strata-q4.env ghcr.io/niko1221/strata:latest-cuda13
```

Qwen3.8 のコンテナも同じ形（名前 `strata`、設定 `strata-q38.env`）。

## 参考

- GitHub Issues: #7880（Qwen4 が 2 枚を使わない）、#8000（q4_lite は 1 枚だけ）、#8011（GGUF 版はレイヤー分割できる）、#7893（分割時に MTP が外れる）
- Strata の `docs/MULTI_GPU.md`（レイヤー分割と GPU の役割）
- コンテナ内の `/opt/strata/entrypoint.sh` の先頭に、Docker 版が読む環境変数の一覧と値がある（`PRESET` の説明は 27 行目あたり）
