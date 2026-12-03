<p align="center">
  <img src="assets/avatar.png" width="120" alt="金鱼娘头像">
</p>

<h1 align="center">超级大肥鱼 · SuperMaxWhale</h1>

<p align="center">
  <img src="assets/logo-light.svg" width="620" alt="超级大肥鱼 SuperMaxWhale">
</p>

<p align="center">DeepSeek Harness（DSH）的 SuperMaxWhale UI 插件</p>

DeepSeek Harness（DSH）的 SuperMaxWhale UI 插件。本仓库根目录就是 **Router 集成 bundle**：一次安装 Router 模式、入口、侧栏、独立 Router 窗口和 Worker 计划看板（5 个 row，一个 bundle）。

## 在 DSH 中安装

1. 打开 **插件 → 添加插件**。
2. 粘贴本仓库地址：

   ```text
   https://github.com/maque2333/SuperMaxWhale
   ```

3. 安装后启用；如提示需要重启 DSH，重启即可。
4. 插件页会出现一个 `dsh-supermaxwhale` bundle，展开后能看到 5 个 row。

也可以在 CLI 中：

```bash
dsh plugin --profile desktop add \
  https://github.com/maque2333/SuperMaxWhale
```

## Router 集成 bundle 的运行前提

- DSH `>=0.2.1 <0.3.0`（在 DSH 0.2.2-rc.5、macOS 实测）。
- profile 里需要已有可用的 `dsh-superagent`（或对应 fork）；本 bundle 只提供 Router UI。
- 独立 Router 窗口需要本机 Electron 45.3.2 运行时；bundle 不带 273 MB 的 Electron 二进制。

## 独立插件

这 3 个插件与 `dsh-superagent` 无关，保持各自独立安装：

| 插件 | 作用 | 仓库 |
| --- | --- | --- |
| 紧凑顶栏 | 会话顶栏压成一行，对话/轨迹药丸，标题可拖动 | <https://github.com/maque2333/dsh-ui-topbar-compact> |
| 同会话双栏 | 左侧只读上下文，右侧官方对话 | <https://github.com/maque2333/dsh-ui-split-pane> |
| 本机资料 | 侧栏底部显示本机自定义头像/名称 | <https://github.com/maque2333/dsh-ui-local-profile> |

## 插件索引

在 **插件 → 发现 → 添加索引源** 中粘贴：

```text
https://maque2333.github.io/SuperMaxWhale/index.json
```

索引列出 3 个独立插件和 1 个 Router 集成 bundle。

## 许可

MIT。Router bundle 使用的 Lucide 鱼图标采用 ISC，见 `THIRD-PARTY-NOTICES.md`。