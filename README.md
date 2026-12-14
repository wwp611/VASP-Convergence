![VASP Convergence · K 点分辨率和截断能各扫描 6 个取值](docs/convergence.svg)

<h1 align="center">VASP 收敛测试 · KPOINTS 与 ENCUT</h1>

<p align="center">用两组静态计算，比较采样精度、平面波截断能与计算成本。</p>

<p align="center"><a href="k_e.sh"><b>生成并提交任务</b></a>　 · 　<a href="ke_result.sh"><b>提取计算结果</b></a>　 · 　<a href="#read-results"><b>判断收敛</b></a></p>

## 先看参数

默认共提交 **12 个独立作业**。两组测试各改变一个参数，固定另一个。脚本不会自动选择最终参数。

| 测试 | 扫描范围 | 固定条件 | 结果文件 |
| --- | --- | --- | --- |
| K 点分辨率 | 0.05、0.04、0.03、0.025、0.02、0.01 | ENCUT = 520 eV | `k-test/k-test-result.txt` |
| ENCUT | 400 至 650 eV，间隔 50 eV | K 点分辨率 0.03 | `encut-test/encut-test-result.txt` |

脚本调用 VASPKIT 的 `102 → 2` 生成 Γ 中心网格。分辨率越小，网格通常越密。不同分辨率可能生成相同的整数网格，请查看各目录下的 `KPOINTS`。

## 01　准备计算目录

在新的工作目录里放入以下文件。请使用自己有权使用的 VASP 程序和赝势文件，勿将 POTCAR 提交到公开仓库。

| 文件 | 用途 |
| --- | --- |
| [k_e.sh](k_e.sh) · [ke_result.sh](ke_result.sh) | 分别负责提交和汇总 |
| `POSCAR` · `POTCAR` | 待测结构与对应赝势，元素顺序应一致 |
| `vasp.sh` | 本集群的 VASP 作业脚本，包含资源申请与运行命令 |

运行前检查 Bash、VASPKIT、bc、seq、grep、awk 和作业提交命令。原脚本使用 `yhbatch`。使用 Slurm 的集群请按实际环境核对两处提交命令和 `vasp.sh` 的调度指令。

## 02　提交与汇总

**提交前**检查 [k_e.sh](k_e.sh) 的两段 INCAR 模板。默认 `NSW = 0`、`ISMEAR = 0`、`SIGMA = 0.01`。请根据材料与赝势调整测试范围和电子参数。

```bash
bash k_e.sh
```

> [!IMPORTANT]
> 终端显示 `DONE` 只说明提交循环已结束。请在调度系统中确认作业状态，并检查每份 OUTCAR 是否正常结束、电子步是否收敛，再运行汇总脚本。

**计算结束后**回到同一个工作目录执行：

```bash
bash ke_result.sh
cat k-test/k-test-result.txt
cat encut-test/encut-test-result.txt
```

每行依次为扫描参数、能量（eV）和总 CPU 时间（秒）。CPU 时间与作业实际经过的时间不同。

<a id="read-results"></a>

## 03　判断收敛

在同一组测试内，先用最密网格或最高截断能作为暂定参考。若每个计算胞有 $N$ 个原子，能量差可换算为：

$$
\\Delta E_i = \\frac{1000\\,|E_i-E_{\\mathrm{ref}}|}{N}\\quad (\\mathrm{meV/atom})
$$

根据任务设定容差。找到一个满足容差的参数后，继续检查所有更严格的取值是否也满足要求，再比较计算成本。如果参考点附近仍有明显变化，应扩大测试范围。最终选定的 K 点与 ENCUT 组合还需一起复核。关注力、应力或能垒时，也要检查相应物理量。

<details>
<summary><b>调整参数时，需要同步改哪些位置？</b></summary>

| 参数 | 修改位置 |
| --- | --- |
| K 点分辨率列表 | 两个脚本中的 `KLIST` |
| ENCUT 起点 | 两个脚本中的 `ENCUT0` |
| ENCUT 步长与上限 | 两个脚本中的 `seq` 和 `+250` |
| K 点测试固定截断能 | `k_e.sh` 中的 `kENCUT` |
| ENCUT 测试固定分辨率 | `k_e.sh` 第二处 VASPKIT 输入中的 `0.03` |

当前脚本里的 `MAXEN` 没有参与计算，修改它不会改变扫描范围。
</details>

<details>
<summary><b>为什么能量列出现等号、空值，或结果行重复？</b></summary>

[ke_result.sh](ke_result.sh) 取最后一条匹配 `energy  without` 的记录，并读取第 7 个空白分隔字段。该位置在常见格式下对应 `energy(sigma->0)` 的数值，但空格布局变化会改变字段编号。可选一份 OUTCAR 手动对照：

```bash
grep 'energy  without' k-test/0.03/OUTCAR | tail -1
grep 'Total CPU time' k-test/0.03/OUTCAR
```

确保各组使用同一个能量定义。脚本用 `>>` 追加结果，重复运行前请先移走或备份两份旧结果。重新提交也请使用新目录，以免混入上一次的计算。
</details>

---

[VASPKIT 使用说明](https://vaspkit.com/tutorials.html) · [VASP ENCUT](https://www.vasp.at/wiki/index.php/ENCUT) · [原始思路参考](https://www.jun997.xyz/2021/10/19/fa8dd53a80bb.html)
