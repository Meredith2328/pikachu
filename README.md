<p align="center"><strong>pikachu</strong>（<code>pikapet</code>）是一个本地通知总线、像素风桌宠与健康提醒工具，统一承接 ZCode、Codex、DSH 及任意本地进程的通知。</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/a73f8905-01fa-419b-9935-9816542f2254" alt="pikachu desktop pet" width="280" />
</p>

<p align="center">
  <a href="docs/guide.md">完整文档</a> ·
  <a href="docs/guide.md#统一通知路由codex--zcode">Codex / ZCode 集成</a> ·
  <a href="docs/guide.md#dsh-集成">DSH 集成</a>
</p>

---

## 快速上手

### 安装

需要 Python 3.9+（桌宠界面使用 `tkinter`，仅 Windows；总线、提醒与适配器跨平台）：

```bash
pipx install .        # 或 pip install -e .
```

### 使用

```bash
pikachu pet                                                  # 启动桌宠（内嵌本地总线与健康提醒）
pikachu send "你好" "写代码超过一小时了，起来走走"                # 发送一条通知
pikachu codex setup                                          # 一键接入 Codex Stop 钩子
pikachu zcode setup                                          # 一键接入 ZCode Stop 钩子
pikachu dsh run "调研任务" "任务说明"                          # 包装运行 DSH 并汇报开始/完成/失败
pikachu doctor                                               # 环境自检
```

<details>
<summary>不安装包直接运行与常用子命令</summary>

在仓库根目录可将 `pikachu` 替换为 `python -m pikapet` 或 `python pikachu.py`。

```text
pikachu pet          桌宠（--subscribe-only 仅订阅外部总线，--no-reminder 关提醒）
pikachu bus          独立 HTTP + SSE 总线（默认 127.0.0.1:7452）
pikachu reminder     独立健康提醒调度器
pikachu history      查看最近消息
pikachu health       查看总线状态
pikachu harness      配置 Codex / ZCode 通知路由渠道（pika / feishu）
```

</details>

## 架构

```text
zcode / codex / dsh / 健康提醒 / 任意进程 ─► 本地总线（HTTP + SSE）─► 桌宠显示端
```

运行时数据（`token`、`port`、偏好与日志）默认存于 `%LOCALAPPDATA%\pikachu\`（其他平台 `~/.local/share/pikachu`），可通过 `PIKACHU_HOME` 覆盖。

## 文档

- [**完整使用与架构指南**](./docs/guide.md)（消息协议、健康提醒、Codex/ZCode/DSH 集成、桌宠交互、转身帧构建与测试）
