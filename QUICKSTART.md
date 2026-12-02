# 快速开始

这份说明只回答三件事：环境怎么装（**可以用 pixi**）、基因组和其它输入填在配置的哪几个字段、怎样三步跑出引物表。更细的 01–07 阶段说明见 [docs/usage_guide.html](docs/usage_guide.html)。

## 1. 环境安装（推荐 pixi，也可用 pip）

**可以用 pixi 安装，而且很方便。** 仓库根目录已提供 `pixi.toml`，装好 pixi 后可以直接：

```bash
pixi install
pixi run python run_pipeline.py --config my_species.json --stages all
```

如果还没有 pixi，可先安装（Linux / macOS）：

```bash
curl -fsSL https://pixi.sh/install.sh | bash
```

若要从零手写环境（不必重复，因为仓库已有 `pixi.toml`）：

```bash
pixi init
pixi add python=3.11
pixi add --pypi primer3-py
```

引物设计依赖的是 PyPI 上的 `primer3-py`（不是 conda 里的 `primer3` 命令行工具）。

可选外部工具：

- **BLAST**（本流程默认不用；配置里仅预留了 `specificity.blastn_exe` / `makeblastdb_exe`）：`pixi add -c bioconda blast`
- **MFEprimer**：目前 **bioconda 没有** 可用的 4.5.x 包装。请从官方 Release 下载二进制（https://github.com/quwubin/MFEprimer-3.0/releases ，当前最新为 v4.5.2），放到 `PATH`，或在配置里把 `specificity.mfeprimer_exe` 写成绝对路径。没有 MFEprimer 也可以跑：把 `specificity.method` 保持为 `"auto"`，流程会改用内置电子 PCR。

也可以不用 pixi，改用 venv + pip：

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

然后把下文中的 `pixi run python` 换成 `.venv/bin/python` 即可。

## 2. 基因组和其它输入填在哪里

先复制一份模板，例如 `configs/example_general_plant.json`（小基因组可用 `configs/rice_small_genome_example.json`，大基因组可用 `configs/ophiopogon_example.json`），再改下面这些字段。

**必须改：**

| 配置项 | 含义 |
| --- | --- |
| `inputs.fasta` | **基因组 FASTA 路径**（唯一必填输入，可为 `.gz`；大基因组建议先解压） |
| `project.output_dir` | 结果输出目录 |
| `project.marker_prefix` | 位点 ID 前缀，如 `SSR`、`OsSSR`、`OPL` |
| `project.species_label` | 物种名称，写进报告用 |
| `project.name` | 项目名（可选但建议改） |

**可选输入：**

| 配置项 | 含义 |
| --- | --- |
| `inputs.gff` | GFF3/GTF 注释；没有就填 `null`（流程会继续跑，位点记为 `no_annotation`） |
| `inputs.te_annotation` | TE / 重复注释（BED，或 EDTA/RepeatMasker 风格 GFF）；没有就填 `null` |
| `inputs.te_annotation_format` | 注释格式，默认 `"auto"` |
| `inputs.existing_misa` | 已有 MISA 结果（文件或目录）；没有就填 `null` |
| `inputs.existing_ssr_table` | 已有 SSR 位点表；若提供，阶段 02 会优先用它，不再扫描基因组 |

注意：这些字段名就是上面这些（例如 TE 注释是 `inputs.te_annotation`，不是 `te_bed`；MISA 结果是 `inputs.existing_misa`，不是 `misa_file`）。相对路径中，输入文件相对于**配置文件所在目录**解析，`project.output_dir` 若是相对路径则相对于**当前工作目录**。

**单机 vs Slurm 的关键开关：**

| 配置项 | 建议 |
| --- | --- |
| `specificity.method` | 单机用 `"auto"`（有 MFEprimer 就用，没有就用内置电子 PCR）；也可显式写成 `"builtin"` 或 `"mfeprimer"` |
| `slurm.enabled` | 单机请设为 `false`；只有要生成 Slurm 数组脚本时才设为 `true` |
| `specificity.submit_slurm` | 默认 `false`；与 `slurm.enabled` 类似，打开后走待提交脚本路径 |
| `slurm.partition` | 仅在启用 Slurm 时填写分区名，例如 `"normal"` |
| `specificity.mfeprimer_exe` | MFEprimer 可执行文件名或绝对路径，默认 `"mfeprimer"` |

精简示例（只列出起步必看的字段）：

```json
{
  "project": {
    "name": "my_plant_ssr",
    "marker_prefix": "SSR",
    "species_label": "My species",
    "output_dir": "results",
    "threads": 4
  },
  "inputs": {
    "fasta": "/path/to/genome.fa",
    "gff": "/path/to/annotation.gff3",
    "te_annotation": null,
    "te_annotation_format": "auto",
    "existing_misa": null,
    "existing_ssr_table": null
  },
  "specificity": {
    "method": "auto",
    "mfeprimer_exe": "mfeprimer"
  },
  "slurm": {
    "enabled": false,
    "partition": ""
  }
}
```

其它参数（引物 Tm、抽样数量、间距等）可先保留模板默认值。

## 3. 三步跑起来

**第一步：复制配置并改路径。**

```bash
cp configs/example_general_plant.json my_species.json
```

打开 `my_species.json`，至少改 `inputs.fasta` 和 `project.output_dir`，有注释就填 `inputs.gff`，没有就保持 `null`。

**第二步：一键运行。**

```bash
pixi run python run_pipeline.py --config my_species.json --stages all
```

**第三步：去输出目录拿最终引物表。**

结果在配置里的 `project.output_dir`（上面示例是 `results/`）：

- `results/06_panels/panel_96well_ready.tsv`：第一轮 PCR 推荐用这张（已排 96 孔）
- `results/06_panels/panel_tier1_strict.tsv`：最严格金标准
- `results/06_panels/panel_tier2_balanced.tsv`：实用平衡版（默认最多 200 对）
- `results/06_panels/validation.json`：选板校验（先看 `ok`）
- `results/SUMMARY_REPORT.md`：中文总结

下单合成时，用表里的 `forward_5to3` 和 `reverse_5to3` 两列。
