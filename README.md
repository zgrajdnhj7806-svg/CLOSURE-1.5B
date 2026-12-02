# CLOSURE-1.5B 项目介绍

CLOSURE-1.5B 是一个以文本为入口的开源推理与学习框架。项目研究一个问题：模型能否从语料中学到内容、分布和可迁移的逻辑，用这些经验提出新的解释，主动寻找反例，再让验证结果改变之后的推理？

架构把训练所得的表示和探索能力、当前参考文本、算法运算与可更新的运行时权重接在同一条计算流程中。输出可以附带推导树、原文坐标及所使用的权重版本。之前学到的规则可以成为下一轮探索的前提。内部定义可复用，关于领域的新结论需要独立核验，反例可以触发重新拟合和撤回。

## 现在可以运行什么

- **探索关系和条件。** 在带关系标记的文本上，系统可以提出链式和并列条件候选，优先核验能区分候选的案例，并为反复出现的结构建立可复用的中间关系。
- **从反例收窄规则。** 当一条规则被反例推翻，系统可以寻找一个明确的例外条件。固定学到的权重，只替换当前参考，可以观察结论和关键前提怎样变化。
- **写入运行时权重。** 一条独立的短文本实验路径可以从新资料拟合输出层、检查并回退更新。它用于研究新观测怎样实际改变计算结果。

## 快速试跑

在解压后的项目根目录运行。关系实验仅依赖 Python 3.11 和 NumPy。

~~~bash
python -m pip install "numpy>=2.0"
python train/reason_text.py --lesson examples/relation-learning/lesson.txt examples/relation-learning/lesson-feedback.txt --context examples/relation-learning/exceptions.txt --feedback examples/relation-learning/exceptions-feedback.txt --compare-context examples/relation-learning/exceptions-compare.txt --question "许 [可使用] 排练室。" --budget 12
~~~

这个例子里，系统从反例找出「检修」这个例外，再回答一个没有参与核验的问题。只把当前参考的「未检修」改成「检修」，同一版规则就会撤回原结论。可以在 JSON 里查看 `verification`、`answers[0].after.proof` 和 `answers[0].changed_premises`。

运行完整测试和探针需要安装项目依赖。

~~~bash
python -m pip install -r requirements.txt
python -m unittest discover -s train -v
cd code
python run_all.py
~~~

## 研究范围

这个版本的关系引擎使用形如 `主体 [关系] 客体。` 的 UTF-8 记录，核验资料由调用方提供。自由文本关系抽取、跨会话经验积累以及开放领域的迁移能力仍在研究中。1.5B 是规模目标，发布包提供源码、设计文档、实验与示例。当前样例和探针主要用合成数据检验具体机制。

项目采用 MIT 许可证，欢迎提交能复现的反例、跨领域留出任务或更强的对照实验。
