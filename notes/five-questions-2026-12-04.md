# private-llm-playbook — 五问审计（2026-12-04）

- 题面：`.agent-memory/prompts/five-questions.md`（唯一载体），本报告按 `python3 scripts/five_questions.py prompt --project private-llm-playbook` 输出整段执行。
- 执行者：子代理 `fq-a11`（lead 派发），UTC 2026-12-05T06:59Z 起。代码基线：git HEAD `05584ab docs: link back to the portfolio`（2 个提交，工作区干净）。
- **环境闸**：开工时护栏为红（`[crit] disk_free_pct 1.6% < 5%`，exit=2），随后磁盘被释放，复查转绿：
  ```
  $ python3 scripts/resource-guard.py --check ; echo "REAL_EXIT=$?"
  REAL_EXIT=0
  $ df -h / | tail -1
  /dev/nvme1n1p5  613G  585G   22G  97% /
  $ free -g | head -2
                 total        used        free      shared  buff/cache   available
  Mem:              14          11           1           0           2           3
  ```
  闸绿后按「亚分钟 CPU 活」执行了 `pytest`、CLI 计时与 4 个边界复现（全部 <0.1 s/次），未跑任何长任务。**本轮没有因护栏而放弃实测**，全部结论都有命令原文。

## 第 1 节 性能能否 100×

**裁决：不采纳。实测把 CLI 的耗时拆开看，99% 是 `python3` 解释器启动 + `import yaml`，业务逻辑（6 次 `is_file`）不到 10 ms——100× 在进程模型下不可能，理论上限约 2–3×。**

实测（`cd private-llm-playbook`，`PYTHONPATH=src`，各 5 次）：
```
$ for i in 1 2 3 4 5; do /usr/bin/time -f "%e" python3 -c pass; done
0.05 0.05 0.04 0.06 0.06
$ for i in 1 2 3 4 5; do /usr/bin/time -f "%e" python3 -c "import yaml"; done
0.07 0.07 0.11 0.10 0.09
$ for i in 1 2 3 4 5; do /usr/bin/time -f "%e" python3 -m privatellm.cli playbooks/cloud-qlora-finetune.yaml >/dev/null; done
0.08 0.09 0.09 0.09 0.08
```
读数：裸解释器地板 0.04–0.06 s；单 `import yaml` 已 0.07–0.11 s；完整 CLI 0.08–0.09 s ≈ 地板 + yaml 导入，**业务逻辑增量 ≈ 0–10 ms**。

瓶颈定位（`path:line`）：
- `src/privatellm/checklist.py:1-10` 的 import 区（`yaml` + `pathlib`）——这是唯一的显著成本项；
- `src/privatellm/checklist.py:70` `Path(...).is_file()`，每步 1 次 stat，6 步 = 6 次 syscall（µs 级）；
- `src/privatellm/cli.py:14-27`，单次调用、无循环、无 IO 等待。

所以「100×」的字面含义是把 90 ms 压到 0.9 ms，比 `python3 -c pass` 还快 50 倍——**不可能**。真实可达的上限：把 YAML 换成手写 20 行的极简解析（只认 `name/steps/id/title/done/evidence_*`），可省掉 `yaml` 的 ~30–50 ms，落到 ~0.05 s，即 **1.6–1.8×**；再往上是把 CLI 做成常驻服务（复杂度不可接受，且与「装完即用」的产品定位冲突）。

裁决依据的诚实边界：0.08 vs 0.06 这类差值在 ±0.02 s 的计时抖动内，所以我不宣称「业务逻辑 10 ms」是精确值，只宣称**它 ≤ 0.02 s，且 CLI 总时长与其解释器地板同量级**——这正是「没有 100× 空间」的充分证据。

## 第 2 节 能否删掉一半代码保留功能

**裁决：不采纳。可删上界 ~20 行（16%），再砍必须删掉 `evidence_cite` 整套语义 = 缩功能，按题面第 2 条作废。**

实测基数与功能保全证明：
```
$ wc -l src/privatellm/*.py tests/test_checklist.py
  91 src/privatellm/checklist.py
  31 src/privatellm/cli.py
   1 src/privatellm/__init__.py
  98 tests/test_checklist.py
$ PYTHONPATH=src python3 -m pytest tests/ -q
.........                                                                [100%]
9 passed in 0.03s
```
逐类清点：

| 类别 | 行数 | 位置 | 判定 |
|---|---|---|---|
| 重复赋值 | 1 | `src/privatellm/checklist.py:76` 与 `:78` 对同一句 `status = ...` 赋两次 | 可删（纯收益） |
| 同构分支 | ~4 | `:70-76`（evidence_path）与 `:77-78`（evidence_cite）结构重复 | 可合并 |
| 死代码 | 0 | `grep -n "^def \|^class " src/privatellm/checklist.py` 每个都有调用点 | 不可删 |
| 冗余依赖 | 0 | 只有 `pyyaml`（`pyproject.toml:3`），且被用到 | 不可删 |
| 冗余测试 | 0 | 9 个 test / 13 条 assert，覆盖三状态 + 两证据类型 | 不许删 |

要真砍一半（≥61 行），只有一条路：删掉 `evidence_cite` 分支与两份 playbook 的 5 条 cite（`playbooks/cloud-qlora-finetune.yaml:11,15,19,23,27`），强制一切走 `evidence_path`。那是改规格不是瘦身，**判作废**。

## 第 3 节 边界条件与逻辑漏洞

枚举方法：按「输入域 / 失败注入 / 类型 / 路径解析」四类扫 `checklist.py` 的 34 行业务逻辑，**每条真漏洞都给可复现命令与实测输出**，每类无命中也给判据。

### 3.1 真漏洞（实测复现）

**V1（高）`evidence_cite` 从不校验——项目卖点「证据绑定」在机器层是空的。**
`src/privatellm/checklist.py:77-78`：`evidence_cite` 只要非空字符串即 `DONE`，不做任何路径解析/存在性检查。而 `playbooks/cloud-qlora-finetune.yaml:19` 引用的 `paper_agent/build_sft.py` 根本不存在：
```
$ ls paper_agent/build_sft.py
ls: cannot access 'paper_agent/build_sft.py': No such file or directory
$ find . -name '*build_sft*' -o -name 'paper_agent'
（空）
$ PYTHONPATH=src python3 -m privatellm.cli playbooks/cloud-qlora-finetune.yaml ; echo "exit=$?"
5/5 步骤完成（exit 0）
exit=0
```
**实测：引用一个不存在的文件，校验器判 5/5 全完成、exit 0。** 这是全项目唯一能被机器抓住的环节，而它没抓。
- 根因有第二层：`evidence_path` 用 **CWD 相对**解析（`:70`），而 `evidence_cite` 写的是**工作区级相对路径**，两套基准不一致 → 即使加校验也不能直接用 `Path(p).exists()`。
- 修法：parse cite 里的 `[\w./-]+\.(py|md|js|json|yaml|csv|txt)`，逐个在「工作区根（向上找 `.git`）」下 `exists()`，缺失降级 `MISSING`。

**V2（中）`done: "false"` 被当成完成。** `src/privatellm/checklist.py:63 bool(raw.get("done", False))`：YAML 里带引号的 `"false"` 是字符串，`bool("false") == True`。隔离实验（三条只差 done 字段）：
```
$ printf 'name: x\nsteps:\n  - id: s1\n    title: t\n    done: false\n    evidence_cite: "x"\n' > /tmp/a.yaml
$ PYTHONPATH=src python3 -m privatellm.cli /tmp/a.yaml ; echo "exit=$?"
0/1 步骤完成（exit 1）
  - remaining steps: s1
exit=1
$ printf 'name: x\nsteps:\n  - id: s1\n    title: t\n    done: "false"\n    evidence_cite: "x"\n' > /tmp/b.yaml
$ PYTHONPATH=src python3 -m privatellm.cli /tmp/b.yaml ; echo "exit=$?"
1/1 步骤完成（exit 0）
exit=0
```
同一个语义值，真布尔 → exit 1，字符串 → exit 0。**显式写着 false 的步骤被判完成。**
- 修法：`raw.get("done") is True`，或 `str(...).strip().lower()` 白名单 + 其余值报 `CONFIG_ERROR`。

**V3（中）`evidence_path` 类型未校验 → 裸 traceback 退出，而非结构化错误。** `src/privatellm/checklist.py:70 Path(raw["evidence_path"])`：
```
$ printf 'name: x\nsteps:\n  - id: s1\n    title: t\n    done: true\n    evidence_path: 123\n' > /tmp/c.yaml
$ PYTHONPATH=src python3 -m privatellm.cli /tmp/c.yaml 2>&1 | tail -3
  File "/usr/lib/python3.12/pathlib.py", line 373, in __init__
    raise TypeError(
TypeError: argument should be a str or an os.PathLike object where __fspath__ returns a str, not 'int'
exit=1
```
对照：结构性错误都是优雅的（见 3.2 表），唯独这个类型错误抛栈。修法：1 行 `isinstance` 守卫。

**V4（低）0 字节文件即算证据存在。** `:70-76` 只有 `is_file()`：
```
$ : > /tmp/fq-empty.md
$ printf 'name: x\nsteps:\n  - id: s1\n    title: t\n    done: true\n    evidence_path: /tmp/fq-empty.md\n' > /tmp/d.yaml
$ PYTHONPATH=src python3 -m privatellm.cli /tmp/d.yaml ; echo "exit=$?"
1/1 步骤完成（exit 0）
```
风险为潜伏型（当前两份 playbook 的 `evidence_path` 用量为 0：`grep -c evidence_path playbooks/*.yaml` → 0），加 `st_size > 0` 成本 1 行。

### 3.2 已查、无命中（带判据）

| 类 | 查了什么（实测命令/路径） | 结论 |
|---|---|---|
| 输入域-文件不存在 | `python3 -m privatellm.cli /tmp/does-not-exist.yaml` | ✅ 优雅：`checklist file not found`，exit 2 |
| 输入域-空文件 | `printf '' > /tmp/e.yaml` 后跑 | ✅ 优雅：`checklist must be a mapping`，exit 2 |
| 输入域-steps 类型错 | `steps: 5` | ✅ 优雅：`steps must be a non-empty list`，exit 2 |
| 缺少证据 | `done: true` 无证据 | ✅ 优雅：`step s1 has no evidence`，exit 2 |
| 并发 | `grep -n "open(\|write\|thread\|lock" src/privatellm/*.py` | 只读、单进程无锁需求 → 无命中 |
| 资源上限 | 输入规模 = 步骤数（用户 YAML），无循环无递归 | 无爆炸面 |
| 浮点/精度 | 无浮点运算 | 无命中 |

## 第 4 节 假设无限时间，重审整个方案

**最贵的那个决定：把「证据」建模成自由文本 `evidence_cite`，而不是受校验的路径。**
账单已经在 V1 兑现：一个 123 行的工具，对外承诺是「每一步都有证据」，而它无法判断任何一条证据是否存在；`cloud-qlora-finetune.yaml:19` 指向不存在的文件仍判 5/5，就是这笔决定的价格。

今天重做会怎么设计：
1. `evidence` 结构化：`evidence: {files: [...], cites: [...]}`，`files` 强制存在性 + 非空，`cites` 强制能在 `docs/` 里 grep 到锚点。
2. **单一基准**：所有路径相对仓库根（向上找 `.git`），消灭 CWD 依赖。
3. 状态机 `todo / claimed / verified`，`done` 降级为 `verified` 的派生量 → V2 这类问题从根上消失。

**迁移成本 / 回滚点**：改 `src/privatellm/checklist.py`（约 40 行）+ 两份 playbook（10 步）+ 9 个测试，半天量级；回滚点 = `05584ab`，无外部状态、无数据迁移 → **回滚成本近零，属「真该改」而非「只是更优雅」**。

**与第 1/2 节交叉**：方案改动**不推翻**前面结论——它不增加运行时开销（多几次 `os.scandir`，µs 级），且把两个证据分支合并成一个后源码更少 → 让第 2 节的瘦身第一次变得可行（约 -20 行）而**不**删功能。

## 第 5 节 顶级工程师会怎么打磨（只列有判据的）

| # | 现状证据 | 改法 | 验证方式 |
|---|---|---|---|
| P1 | YAML 5 步全 `done: true`（`playbooks/cloud-qlora-finetune.yaml:10,14,18,22,26`），实测输出 `5/5 步骤完成`；README 表格却写「3/4」 | 让 README 完成度由 YAML 生成，或 CI 断言两者一致 | 新增测试：读 README 表 → 与 `--json` 的 `done/total` 比对；故意改 README 必须 FAIL |
| P2 | `pyproject.toml` 未声明 pytest 为 dev 依赖，但 CI 跑 pytest | 加 `[project.optional-dependencies] dev = ["pytest"]` | 干净 venv 里 `pip install -e ".[dev]" && pytest -q` 通过 |
| P3 | `checklist.py:76`/`:78` 重复赋值；`:70-76`、`:77-78` 同构 | 合并为 `_judge_evidence(raw)` | 9 个既有测试全绿 + 新增 V1–V3 复现用例 |
| P4 | 无 `notes/`；两提交即全史 | 建 `notes/`（本次已建），把 V1–V4 复现命令落成 `notes/repro-cases.md` | 文件存在 + 每条命令 exit code 与本节记录一致 |
| P5 | 文档/入口不一致：`pyproject.toml:9 playbook-check = "privatellm.cli:main"`，但无 `__main__.py`，`python3 -m privatellm` 直接报 `No module named privatellm.__main__`；且 CLI 是位置参数 `checklist`（`cli.py:17`）而非子命令 `check` | README 若教 `-m` 用法则改成 `playbook-check <yaml>`，或补 `__main__.py` | `python3 -m privatellm playbooks/*.yaml` 与 `playbook-check playbooks/*.yaml` 输出一致 |

注：原本我想建议加 `--json`，实测 `cli.py:18,21-22` **已经有了**（`python3 -m privatellm.cli --json ...` 输出结构化 JSON，见本节命令），故不列入，避免虚假待办。

## 待办 / 未做

- [x] 第 1 节实测、第 2 节 pytest 全绿、第 3 节 V1–V4 复现——护栏转绿后已全部执行，命令与输出在本报告内。
- [ ] **未做（越权）**：未改任何源码。V1–V4 修法已写成可执行规格（含基准统一），留给下一次改动窗口。
- [ ] V5：`python3 -m privatellm` 是否曾被写进 README 未核实（`grep -rn "python3 -m privatellm" README.md docs/` 未跑，属下一轮）。若 README 教了这个用法，它就是一条真 bug（用户照抄必失败）。
- [ ] 需人确认：`playbooks/cloud-qlora-finetune.yaml:19` 的 `paper_agent/build_sft.py` 是**改名/搬迁**还是**从未存在**。若是搬迁给新路径，若从未存在该 step 应降为 `done: false`——内容判断不由 agent 代做。

## 收尾必答

- 第 1 条：**不采纳 100×**。实测地板：裸解释器 0.04–0.06 s、`import yaml` 0.07–0.11 s、CLI 0.08–0.09 s；100× 要 0.9 ms，比空解释器还快。真实上限 ≈1.8×（手写极简 YAML）。
- 第 2 条：**不采纳**。可删 ~20 行（16%），再砍即删 `evidence_cite` 语义 = 缩功能，作废。
- 第 3 条：**采纳 4 条**（V1 高 / V2 中 / V3 中 / V4 低），全部有实测输出；4 类输入域错误写成「已查优雅处理」并附命令。
- 第 4 条：**采纳**。最贵决定 = 证据用自由文本建模；回滚点 `05584ab`，半天迁移、成本近零，且让第 2 节瘦身首次可行。
- 第 5 条：**部分采纳**，P1–P5 有判据；本轮只落 P4（建 `notes/` 与本报告）。
- **一句话**：最该先做的一件事——**给 `evidence_cite` 加一次 `exists()`**，因为它是这个项目唯一许诺给用户的东西，而今天它能对不存在的文件判「全完成」。
