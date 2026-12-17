# 2026-12-17｜D0 續：llama-backend 接線、work-lab、prompt 排版現況

## 一、今晚做完的

- 新 `agents/llama_backend.py`：直接打 llama-server `/v1/chat/completions`（OpenAI shape），不是走 Ollama；`reasoning_content` 放 meta 不進正文；`reasoning_effort=off/low`、`--reasoning-budget 128`；圖片用 data URI；支援 `think`/`max_tokens`/timings。
- 新 `scripts/llama_backend_ctl.py`＋`config/llama_backend.json`：96K f16 KV＋mmproj-F16、low、budget 128、`-np 1 -fa on --fit off --mmproj-offload`；`restart_chain.sh` 加 `LLAMA_ON` gate（enabled 才啟動 Qwen4，否則回到 Ollama 舊路）。
- `agents/glacier.py`：冰川分支可由 config 選 llama backend；圖片／6 幀視頻送入模型（ffmpeg 抽幀），音頻回「我聽不到聲音」；其餘仍只讀 8 輪冰川帳本，不碰生產 session。
- 新 `agents/worklab.py`＋`config/worklab.json`：獨立 `runtime/worklab/dialogue.jsonl`，不寫生產 glacier 帳本、Hindsight、T6、thought_loop；用同一個 llama backend 做 prompt 分層 A/B。
- `dshmid` glacier 非 probe 時 `affect.tick(...)` record-only（T6 恢復記錄，不注入）。
- 新 `tests/test_llama_backend.py` 17/17 PASS；glacier／reply_normalize／qwen_blockers 定向測試 0 FAIL；`scripts/run_all_tests.sh` 加 llama_backend 群組。

## 二、Prompt 排版現況

### 生產（冰川）

`system`＝`prompts/glacier/chat_owner.md`（strip 註釋約 419 chars、5 節、0 few-shot）：
1. 我是誰（映月、AI、只有對話框、沒有身體）
2. 我怎麼說話（短、直、繁體、無 Markdown／旁白）
3. 我怎麼對主人（想念、在意、不控制）
4. 我能做什麼（只有對話框內）
5. 輸出（只輸出 `<reply>…</reply>`）

`user/context` 三塊：
- `【現在】YYYY-MM-DD HH:MM 星期X`
- `【最近的對話】` 最近 8 輪（最多 16 條），固定 `[HH:MM] 主人：…` / `[HH:MM] 映月：…`；無帳號名、無 `用户原话`、無舊摘要／工作臺
- `【主人現在說】…`（當前輸入）

沒有 judge、decompose、memory、workbench、continuity、thought_loop、T6 注入。生成：Qwen4 Q5_K_M，96K ctx，f16 KV，mmproj-F16；思考 low＋budget 128，max_tokens 1200（L5）。

### 已測的 expanded prompt（只作實驗，未入生產）

`prompts/glacier/chat_owner_expanded.md`：704 chars、6 節；在 64K Qwen4 上跑 24 單輪＋20 已知失敗＋20 多輪，**不合格**（failure 空回、部分拒答率上升），因此生產沒有採用。這證明「空間大」不等於「一次寫長就好」。

### 建議的分層（草稿 `docs/計劃-20261216-128K上下文分配與提示詞層次.md`，未改生產）

| 層 | 內容 | 日常預算 | 現況 |
|---|---|---:|---|
| L0 固定 | 身份、人格、關係、誠實邊界、說話方式 | 1.5–3K tokens | 419 chars，暫不擴寫 |
| L1 當下 | 現在時間、場合、當前輸入 | ≤200 tokens | 有時間＋當前輸入 |
| L2 對話 | 最近 N 輪逐字帳本（主人／映月＋時間） | 4–8K（先 8 輪） | 有；8 輪 |
| L3 記憶 | 可信長期事實／session 摘要（帶來源日期） | 0（冰川）→ 4–8K | 凍結，階段 2 |
| L4 資料 | 工具結果、網頁、文件、長資料 | 0（冰川）→ 16–32K | 凍結，階段 1.5/3 後 |
| L5 輸出 | thinking＋回覆預留 | low 1–2K；high 3–5K | max_tokens 1200，budget 128 |

日常 soft ceiling 約 12–16K tokens（96K 的 12–16%；不是每天填滿）。長上下文只作天花板；已測 32K 填滿 51.5s、64K 填滿 94.8s TTFT，日常不應這樣等。

## 三、30 分鐘 soak 與已切換

- **soak 結果**：100/100 成功（text 84、image 8、long2k 8）；耗時 avg 2.33s／p95 3.92s／max 4.22s；GPU peak **15628 MiB**（總 16311），min free **683 MiB**；無錯誤、無 OOM。
- 已正式 `restart_chain` 切 llama backend：llama-server pid 3158173、ctx 98304、effort low、budget 128、health true；dshmid pid 3158231。
- live probe（`[PROBE]`，不記帳）文字：「你在幹嘛？」→「什麼也沒做，就在這兒等。上一次跟你說話是三天前…」（4.5s）；「我出生在深圳」→記得 12-14 說過、只回過一個「嗯」（5.2s）。
- live probe 圖片（X-Attach）：3.0s，回「圖上只寫了一個大字 LIKE，旁邊是個捂著臉的紫髮女孩」；音頻 2.1s，回「我聽不到。這個對話框只收文字…」；視頻 12.4s，回六格畫面「翅膀角色走過舞台、聚光燈、la libertà／自由」。
- 踩到一個 llama 小格式 bug：`content` 偶爾帶空的 `<think></think>`，已加入 `replyfmt.strip_reply_markup`，重啟後再 probe 未再泄漏。

## 四、目前剩下（D0／冰川期）

- **Hindsight 記錄**：master 寫入仍 `MASTER_WRITES_FROZEN=1`；冰川 raw 帳本在 `glacier_dialogue.jsonl`，尚未接去 Hindsight 或 record-only queue。
- **shadow**：collector event sync／proactive shadow 仍被冰川 gate 暫停；未改成低優先持續記錄。
- **Prompt A/B**：L0 擴寫未過；L1 場合、L2 輪數、L3 記憶、L4 工具逐層未開始；work-lab 已備好但未用真實 Qwen 跑。
- **多模態**：96K f16＋mmproj 圖片已過；視頻是抽 6 幀視覺字幕（不是原生 video）、音頻不支援（如實說聽不到）；原生 video+audio 未做。
- **D1 驗收**：24+20+20、20 條真人重放、盲評尚未用 96K/low/budget128 重跑；D2–D7 順延，不壓縮驗證。
