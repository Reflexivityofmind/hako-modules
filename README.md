# 模块目录

[模块索引](modules-index.json)按文件名排列。已有订阅可能直接使用根目录的文件地址，更新内容时保留原路径。停用的模块也要先核对订阅方，再决定是否迁移。

- `file` 是仓库相对路径。新建或改名时同步更新索引。
- `group` 取自 EgernLocal 文件名中的分类。其他文件留空。
- `status` 中的 `disabled` 仅表示文件名带有停用标记，`unknown` 表示启用情况待核实。实际状态以客户端为准。
- `source` 和 `last_sync` 分别记录可公开的上游地址和最近一次确认同步的日期（YYYY-MM-DD）。未核实的字段保留 null。不要写入私人订阅地址或授权参数。

从仓库根目录核对索引，重复项或遗漏都会导致断言失败。

```sh
python3 -c 'import json, pathlib; assert sorted(r["file"] for r in json.load(open("modules-index.json"))) == sorted(p.name for p in pathlib.Path(".").glob("*module"))'
```
