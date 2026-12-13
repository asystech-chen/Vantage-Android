# 补丁来源分类

- 基线: `1fbf5d9b`（IronFox 159.0 导入）
- 当前: `4e6060ce`
- 生成时间: 2026-12-13
- 补丁总数: 157

完整逐条数据见 `patches/origin.csv`。

## 汇总

| 来源 | 数量 | 升级时怎么处理 |
|---|---:|---|
| 上游 IronFox，未改动 | 152 | 直接随 IronFox 更新 |
| 上游 IronFox，Vantage 改过 | 3 | 每次升级单独 merge 我们的增量 |
| Vantage 新建 | 2 | 我们自己的补丁，每次升级 rebase |
| 基线有、当前已删除 | 0 | 确认是否还有意保留 |

## 需要单独处理的补丁

| 来源 | 文件 | 目标 | 分类 | 改动提交 | 说明 |
|---|---|---|---|---|---|
| upstream-modified | `a-c-configure-default-search-engines.patch` | gecko | Privacy | `33fe0d3c` | 给 AC 的通用搜索引擎列表加回 Bing/Baidu/Sogou/360/SM（中文用户默认搜索） |
| upstream-modified | `a-s-configure-default-search-engines.patch` | application-services | Privacy | `b12b11a9` | 给 Application Services 的 Remote Settings 增加两个搜索引擎记录 |
| upstream-modified | `fenix-ironfox-oled-theme.patch` | gecko | User Interface | `b12b11a9` | OLED 主题样式名 IronFox_OLEDTheme → Vantage_OLEDTheme（品牌重命名） |
| vantage-new | `gecko-disable-telemetry-init.patch` | gecko | Mozilla | `b12b11a9` | 关闭 mach 的 Glean 遥测初始化，避免 futex 死锁导致 configure 挂起 |
| vantage-new | `gecko-mozconfig-bash.patch` | gecko | Build System | `b12b11a9` | Debian/Ubuntu 的 /bin/sh 是 dash，强制用 bash 解释 mozconfig |

## 覆盖层（Vantage 真正的主战场）

| 状态 | 文件数 |
|---|---:|
| 新增 | 232 |
| 修改 | 112 |
| 删除 | 54 |

按目录：

- `patches/fenix-overlay`: 313
- `patches/gecko-overlay`: 72
- `patches/a-c-overlay`: 7
- `patches/a-s-overlay`: 6

## 升级检查清单

1. 先更新 IronFox 的 152 个上游补丁（保持原样）。
2. 对 3 个 `upstream-modified` 补丁，逐个比对我们的增量是否还在。
3. 对 2 个 `vantage-new` 补丁，确认在新基线上仍能应用。
4. 最后 diff 覆盖层：新增 232、修改 112、删除 54，重点看上游同名文件有没有冲突。
