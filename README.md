# SuperMaxWhale（超级大肥鱼）

DeepSeek Harness（DSH）的 SuperMaxWhale UI 插件集合。每个插件都是独立 bundle，可在 DSH 里用「添加插件」直接安装，不需要 npm。

## 在 DSH 中安装

1. 打开 **插件 → 添加插件**。
2. 粘贴下表中的仓库地址。
3. 安装后启用；如提示需要重启 DSH，重启即可。

| 插件 | 作用 | 仓库 |
| --- | --- | --- |
| 紧凑顶栏 | 会话顶栏压成一行，对话/轨迹药丸，标题可拖动 | <https://github.com/maque2333/dsh-ui-topbar-compact> |
| 同会话双栏 | 左侧只读上下文，右侧官方对话 | <https://github.com/maque2333/dsh-ui-split-pane> |
| 本机资料 | 侧栏底部显示本机自定义头像/名称 | <https://github.com/maque2333/dsh-ui-local-profile> |
| Router 集成 bundle | Router 模式、入口、侧栏、独立窗口、Worker 计划看板（一个 bundle，5 个 row） | <https://github.com/maque2333/dsh-supermaxwhale-router> |

也可以用插件索引一次添加全部：在 **插件 → 发现 → 添加索引源** 中粘贴：

```text
https://maque2333.github.io/supermaxwhale/index.json
```

> 索引里列出的是独立插件；安装后它们会分别出现在插件页，顶栏插件不属于 `dsh-superagent`。

## 状态

当前包含 3 个独立插件和 1 个 Router 集成 bundle。Router bundle 需要 profile 里已有可用的 `dsh-superagent`；独立窗口功能还需要本机 Electron 45.3.2 运行时。

## 兼容性

DSH `>=0.2.1 <0.3.0`；在 DSH 0.2.2-rc.5、macOS 实测。

## 许可

MIT。插件各自的许可见对应仓库。
