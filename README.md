# Falstad Circuit for Antigravity

使用内置的 Falstad CircuitJS1 仿真器绘制电路原理图、导出 PNG/SVG、生成 falstad.com 分享链接，并读取节点电压、支路电流、功率与瞬态波形。

## 前置条件

- Node.js 22+
- 本机已安装 Chrome、Chromium 或 Edge（CircuitJS1 Web 应用已随包内置）

## 工具与能力

- `falstad_draw`：根据结构化元件或 Falstad 文本绘制并导出 PNG / SVG / 分享链接
- `falstad_state`：读取当前电路快照（各元件电压、电流与命名节点电压）
- `falstad_simulate`：运行瞬态仿真并采集探针波形
- `falstad_control`：控制仿真启停、重置、步长及外部电压源
- `falstad_link`：生成可交互编辑的 Falstad 分享链接

## 可选外部配置

如需自定义设置，可将 `config.example.json` 复制到插件目录以外，并设置环境变量 `CODEX_FALSTAD_CIRCUIT_CONFIG` 指向该 JSON 文件的绝对路径。
