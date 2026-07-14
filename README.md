# B1 Agent Runtime 个人模块

本仓库是实训 B 方向中个人负责的 **B1 Agent Runtime** 模块提交版。仓库只保留运行 B1 所必要的代码、配置和样例数据。

说明：B1 的职责是运行时编排。为了保证 B1 可以独立复现，仓库中保留了 B1 调用所需的 B3/B4/B5 接口代码、`common/` 公共工具、`skills/` 基础工具函数和必要配置。这些文件是 B1 运行依赖，不作为个人贡献重点。

---

## 1. 模块概述

### 1.1 个人负责模块

| 项目 | 内容 |
|---|---|
| 个人模块 | B1 Agent Runtime |
| 核心入口 | `code/b1_agent_runtime.py` |
| 批量任务入口 | `code/b1_batch.py` |
| 历史压缩辅助 | `code/b1_compression.py` |
| B1 Web 演示服务 | `code/b1_webui_server.py` |

### 1.2 B1 目标

B1 负责把用户输入、系统提示词、记忆文档、工具 schema、LLM 输出和工具执行结果组织成一个完整 Agent 运行流程。

它本身不直接实现具体工具、不直接生成模型回答、不直接管理长期记忆，而是通过接口调用其他模块：

- 调用 B5 加载或保存 memory。
- 调用 B3 获取 tools schema，并执行 tool calls。
- 调用 B4 生成标准 AIMessage。
- 维护 messages、trace、checkpoint、final_answer 等运行产物。

### 1.3 已实现能力

| 能力 | 完成情况 |
|---|---|
| 基础 Agent Loop | 支持 UserMessage -> B4 AIMessage -> B3 ToolMessage -> B4 Final Answer 的闭环。 |
| 多轮对话 | 支持在同一 messages 上下文中追加多轮用户输入。 |
| 断点续跑 | 支持 `checkpoint.json` 保存轮级和工具调用级 `step_state`，并通过 `resume=true` 恢复。 |
| 批量任务 | 支持 JSON 数组输入，使用线程池并发调度多个 conversation；B4 本地模型调用加锁。 |
| 历史压缩 | 根据 `model.yaml` 中 `context.max_input_tokens` 判断是否压缩旧 messages，并将摘要加入 SystemMessage。 |
| Prompt 切换 | 支持 `prompt_switches` 按轮次切换 prompt 文件或临时 prompt 文本。 |
| CLI 多轮 | 支持 `--cli` 交互式输入、`/prompt`、`/prompt-text` 和 `/exit`。 |
| WebUI 演示 | 提供 B1 专属演示控制台，展示多轮、断点、批量、历史压缩、Prompt 切换和实时对话。 |

---

## 2. 目录结构

```text
.
├─ code/
│  ├─ b1_agent_runtime.py       # B1 主运行时
│  ├─ b1_batch.py               # B1 批量任务
│  ├─ b1_compression.py         # B1 历史压缩
│  ├─ b1_webui_server.py        # B1 WebUI 后端
│  ├─ b3_tool_layer.py          # B1 运行依赖：工具 schema 和工具执行接口
│  ├─ b4_local_agent_llm.py     # B1 运行依赖：B4 兼容入口
│  ├─ b4/                       # B1 运行依赖：B4 生成 AIMessage 的实现
│  ├─ b5_memory.py              # B1 运行依赖：记忆加载和保存接口
│  └─ common/                   # 公共 IO、路径、schema、日志工具
├─ configs/                     # B1 运行所需 tools/model/memory 配置
├─ data/                        # B1 样例输入、fixture、轻量文档和表格
├─ memory/                      # B5 样例 memory
├─ prompts/                     # SystemPrompt 模板
├─ skills/                      # B3 执行 tool_calls 时依赖的基础 Skill
├─ webui_b1/                    # B1 演示前端，保留 dist 可直接托管
├─ requirements.txt
└─ README.md
```

---

## 3. B1 与其他模块的关系

```text
用户输入
  |
  v
B1 Agent Runtime
  |-- 读取 SystemPrompt
  |-- 调用 B5 load_memory
  |-- 将记忆内容拼接到 SystemMessage
  |-- 调用 B3 get_tools_schema
  |
  v
B4 generate_ai_message
  |
  |-- 无 tool_calls: 得到 final_answer
  |
  |-- 有 tool_calls:
        B1 调用 B3 execute_tool_calls
          |
          v
        B3 调用 skills 中的工具函数
          |
          v
        ToolMessage 追加回 messages
          |
          v
        B1 再次调用 B4
```

B1 运行完成后会保存：

- `messages.json`
- `trace.json`
- `final_answer.md`
- `tool_messages.json`
- `selected_memory.json`
- `tools_schema.json`
- 必要时保存 `checkpoint.json`

---

## 4. 环境准备

### 4.1 Python 环境

推荐 Python 3.10。

```bash
conda create -n lhq_env python=3.10 -y
conda activate lhq_env
export PYTHONNOUSERSITE=1
pip install -r requirements.txt
```

如果已经在课程服务器环境中：

```bash
conda activate lhq_env
```

### 4.2 模型路径

真实模型模式使用 `configs/model.yaml`：

```yaml
model:
  model_name_or_path: /root/siton-tmp/assignment_B/Qwen3.5-4B
  tokenizer_name_or_path: /root/siton-tmp/assignment_B/Qwen3.5-4B
```

如果模型路径不同，需要修改这两个字段。`mock` 模式不加载真实模型，适合快速验证 B1 流程。

---

## 5. 输入文件说明

| 输入文件 | 作用 |
|---|---|
| `data/runtime_input.json` | B1 单任务完整运行样例，读取周末出游计划并总结。 |
| `data/b1_adv_multi_turn.json` | B1 多轮对话和断点续跑样例。 |
| `data/b1_adv_prompt_switch.json` | B1 Prompt 动态切换样例。 |
| `data/b1_adv_batch_input.json` | B1 批量任务输入数组。 |
| `data/b1_fixtures/b1_fixture_input.json` | B1 fixture 模式样例，不依赖真实 B3/B4/B5 运行。 |
| `data/docs/weekend_trip_plan.txt` | 周末出游计划，供 file_reader 读取。 |
| `data/docs/trip_budget_notes.txt` | 预算补充说明，供 local_file_search 搜索。 |
| `data/messages/tools_schema_basic.json` | fixture 和演示中使用的基础工具 schema 样例。 |

runtime input 关键字段：

| 字段 | 说明 |
|---|---|
| `conversation_id` | 会话 ID，用于输出目录和 memory ID。 |
| `user_input` | 第一轮用户输入。 |
| `system_prompt_path` | SystemPrompt 文件路径。 |
| `selected_memory_ids` | 手动加载的 memory_id 列表。 |
| `use_global_memory` | 是否加载全局 memory。 |
| `toolset` | 使用的工具集，如 `basic_tools`。 |
| `max_turns` | 最大工具调用轮次，防止工具循环无限运行。 |
| `save_memory` | 是否保存 memory：`none`、`conversation`、`global`。 |
| `turns` | 后续多轮用户输入。 |
| `resume` | 是否从 checkpoint 恢复。 |
| `prompt_switches` | 指定轮次后的 Prompt 切换配置。 |

---

## 6. 运行命令

以下命令默认从 `code/` 目录执行：

```bash
cd code
conda activate lhq_env
```

### 6.1 单任务 Agent Loop

```bash
python b1_agent_runtime.py \
  --input ../data/runtime_input.json \
  --tools_config ../configs/tools.yaml \
  --memory_config ../configs/memory.yaml \
  --model_config ../configs/model.yaml \
  --llm_mode mock \
  --outdir ../outputs/B1_single_mock
```

真实模型模式：

```bash
python b1_agent_runtime.py \
  --input ../data/runtime_input.json \
  --tools_config ../configs/tools.yaml \
  --memory_config ../configs/memory.yaml \
  --model_config ../configs/model.yaml \
  --llm_mode prompt_json \
  --outdir ../outputs/B1_single_real
```

### 6.2 多轮对话

```bash
python b1_agent_runtime.py \
  --input ../data/b1_adv_multi_turn.json \
  --tools_config ../configs/tools.yaml \
  --memory_config ../configs/memory.yaml \
  --model_config ../configs/model.yaml \
  --llm_mode prompt_json \
  --outdir ../outputs/B1_multi_turn
```

### 6.3 断点续跑

先运行多轮任务并在中途停止进程，使输出目录保留 `checkpoint.json`。

恢复时需要让输入中包含：

```json
{
  "resume": true
}
```

示例：

```bash
python b1_agent_runtime.py \
  --input ../data/b1_adv_multi_turn.json \
  --tools_config ../configs/tools.yaml \
  --memory_config ../configs/memory.yaml \
  --model_config ../configs/model.yaml \
  --llm_mode prompt_json \
  --outdir ../outputs/B1_multi_turn
```

判断是否恢复成功：

- 终端出现 `checkpoint loaded`。
- `checkpoint.json` 里的 `messages`、`tool_rounds`、`llm_calls` 被恢复。
- 已完成的工具调用会通过 `step_state.completed_tool_messages` 跳过。
- 正常完成后 `checkpoint.json` 会被删除。

### 6.4 批量任务

```bash
python b1_agent_runtime.py \
  --batch ../data/b1_adv_batch_input.json \
  --tools_config ../configs/tools.yaml \
  --memory_config ../configs/memory.yaml \
  --model_config ../configs/model.yaml \
  --llm_mode mock \
  --max_workers 2 \
  --outdir ../outputs/B1_batch
```

输出重点：

```text
outputs/B1_batch/batch_results.json
outputs/B1_batch/<conversation_id>/trace.json
outputs/B1_batch/<conversation_id>/final_answer.md
```

### 6.5 Prompt 切换

```bash
python b1_agent_runtime.py \
  --input ../data/b1_adv_prompt_switch.json \
  --tools_config ../configs/tools.yaml \
  --memory_config ../configs/memory.yaml \
  --model_config ../configs/model.yaml \
  --llm_mode prompt_json \
  --outdir ../outputs/B1_prompt_switch
```

验证：

```bash
python -m json.tool ../outputs/B1_prompt_switch/trace.json | grep -n "prompt_switch_events" -A 40
```

### 6.6 CLI 实时对话

```bash
python b1_agent_runtime.py \
  --input ../data/runtime_input.json \
  --tools_config ../configs/tools.yaml \
  --memory_config ../configs/memory.yaml \
  --model_config ../configs/model.yaml \
  --llm_mode prompt_json \
  --cli \
  --outdir ../outputs/B1_cli
```

CLI 支持：

```text
/prompt brief_agent
/prompt-text 你现在是极简回答助手，只用三句话回答。
/exit
```

### 6.7 Fixture 模式

fixture 模式只验证 B1 编排逻辑，不真实调用 B3/B4/B5。

```bash
python b1_agent_runtime.py \
  --input ../data/b1_fixtures/b1_fixture_input.json \
  --outdir ../outputs/B1_fixture
```

### 6.8 B1 WebUI

服务器运行：

```bash
python code/b1_webui_server.py --host 0.0.0.0 --port 18088
```

浏览器访问：

```text
http://服务器IP:18088/
```

WebUI 场景包括：

- 实时对话
- 多轮对话
- 断点续跑
- 批量任务
- 历史压缩
- Prompt 切换

---

## 7. 输出文件说明

| 文件 | 说明 |
|---|---|
| `messages.json` | 最终消息链，包含 system、user、assistant、tool 消息。 |
| `trace.json` | 运行轨迹，包含状态、LLM 调用次数、工具轮次、turns、压缩事件、Prompt 切换事件。 |
| `final_answer.md` | 最终回答文本。 |
| `tool_messages.json` | 工具执行结果列表。 |
| `tools_schema.json` | 当前工具集 schema。 |
| `selected_memory.json` | B5 返回的记忆文档。 |
| `checkpoint.json` | 中断时的状态快照，正常完成后删除。 |
| `turn_N/messages.json` | 第 N 轮的消息链快照。 |
| `turn_N/trace.json` | 第 N 轮的局部运行记录。 |
| `turn_N/llm_calls/` | B4 原始输出和 AIMessage 产物。 |
| `batch_results.json` | 批量任务汇总。 |

`messages.json` 和 `trace.json` 的区别：

- `messages.json` 表示模型上下文，重点是“对话里有什么”。
- `trace.json` 表示运行审计，重点是“B1 如何执行、调用了几次模型/工具、有没有压缩/切换/错误”。

---

## 8. B1 进阶功能说明

### 8.1 多轮对话

B1 将第一轮 `user_input` 和后续 `turns` 合并成 turn 队列。每轮成功后把新的 UserMessage、AssistantMessage、ToolMessage 追加到同一个 messages 中，而不是重新开始。

### 8.2 断点续跑

B1 在每轮开始前保存 checkpoint，并在工具调用阶段保存 `step_state`：

- `phase=tool_calls`：B4 已生成 AIMessage，正在执行工具。
- `completed_tool_messages`：已经完成的工具结果。
- `phase=before_next_llm`：工具已经执行完，准备下一次调用 B4。

恢复时如果发现已完成工具，会跳过对应 tool call，避免重复执行。

### 8.3 历史压缩

B1 根据 `configs/model.yaml` 中的：

```yaml
context:
  max_input_tokens: 4096
```

估算 messages 长度。超过阈值时，旧消息会被压缩为摘要并追加到 SystemMessage 中，同时保留最近若干条原始消息。压缩事件记录在 `trace.compress_events`。

### 8.4 Prompt 切换

`prompt_switches` 支持两种方式：

```json
{"after_user_turn": 1, "prompt_path": "../prompts/brief_agent.txt"}
```

或：

```json
{"after_user_turn": 1, "prompt_text": "You must answer only in English from now on."}
```

B1 会在指定用户轮次后替换当前 SystemPrompt，并在 `trace.prompt_switch_events` 中记录。

### 8.5 批量任务

批量输入是 JSON 数组，每个元素都是独立 runtime input。B1 使用线程池调度多个 conversation。由于本地 B4 模型不是线程安全的，`b1_batch.py` 对 B4 推理部分加互斥锁，保证并发任务不会同时访问同一个本地模型。

---

## 9. 已知限制

| 限制 | 说明 |
|---|---|
| integrated 模式依赖 B3/B4/B5 接口 | 个人仓库保留这些文件作为 B1 运行依赖。 |
| 真实模型依赖本地路径 | 需要根据服务器路径修改 `configs/model.yaml`。 |
| WebUI 场景偏演示 | B1 WebUI 面向验收展示，部分场景会由后端生成固定演示参数。 |
| 历史压缩触发点 | 当前主要在用户轮次进入 B4 前判断，不在每个工具返回后立即压缩。 |
| fixture 模式数据固定 | fixture 只用于验证 B1 编排逻辑，不代表真实模型决策。 |

---

## 10. GitHub 提交说明

本个人仓库不上传：

- 大模型文件
- `outputs/` 运行结果
- `node_modules/`
- `__pycache__/`

保留 `webui_b1/dist/`，用于服务器没有 Node.js 时直接托管 B1 前端。
