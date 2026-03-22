## 什么是 MCP Server

编辑器内置了一个 MCP Server，用来把当前运行中的 `Ongeki Fumen Editor` 暴露给外部 MCP 客户端。

它主要提供两类能力：

* 读取当前编辑器状态，例如当前激活谱面、已打开编辑器列表、谱面统计信息
* 通过受控脚本对当前谱面执行自动化操作

当前服务只监听本机回环地址，不对局域网开放。默认地址格式为：

`http://127.0.0.1:39281/mcp`

如果默认端口被占用，程序会自动尝试下一个可用端口。所以实际连接时，建议以菜单里复制出来的 URL 为准。

## 如何开启

1. 打开 `设置` -> `程序`
2. 勾选 `启用 MCP 服务器`
3. 按需设置：
   * `MCP 监听端口`
   * `允许匿名 MCP 客户端使用`
4. 重启编辑器

注意：

* `MCP` 菜单显示和自动启动是否启用，需要重启后生效
* 端口改动会在下次服务器启动时生效
* 如果关闭“允许匿名 MCP 客户端使用”，则客户端必须提供 `clientId` 或 `requestedBy`

## 菜单如何使用

启用后，主菜单会出现 `MCP` 菜单，常用项如下：

* `服务器 URL`
  * 显示并复制当前 MCP Server 地址
  * 如果服务器已停止，菜单上会显示“已停止”
* `启动 MCP 服务器`
  * 手动启动服务
* `停止 MCP 服务器`
  * 手动停止服务
* `已连接使用的客户端`
  * 查看本次程序运行期间使用过 MCP 工具的客户端
  * 可以从这里撤销某个客户端的授权

## 外部客户端如何连接

在你的 MCP 客户端里，新建一个基于 HTTP 的 MCP Server，地址填写编辑器里 `MCP` -> `服务器 URL` 复制出来的 URL。

推荐做法：

* 直接复制菜单里的 URL，不要手填
* 尽量给请求附带 `requestedBy` 和 `clientId`
* 如果客户端支持 resource discovery，可以先读取 `skill://index`

这是因为：

* 有些客户端会在首个请求时把自身名字或实例 ID 传给服务端，后续授权会更清晰
* 如果禁止匿名客户端，没传 `requestedBy` / `clientId` 的请求会直接被拒绝
* 服务端还会暴露只读的 `skill://...` 资源，供客户端读取内置说明文档

## 如何接入模型客户端使用

如果你想让模型直接操作这个 MCP Server，推荐优先接到支持 MCP 的模型客户端里。以 `Codex` 为例，可以这样配置。

### Codex CLI / IDE Extension

OpenAI 官方文档说明，Codex 在 `CLI` 和 `IDE extension` 中都支持 MCP，且两者共享同一份 MCP 配置。

最简单的方式是在终端执行：

```bash
codex mcp add ongekiFumenEditor --url http://127.0.0.1:39281/mcp
```

然后执行：

```bash
codex mcp list
```

确认已经加进去了。

注意：

* 如果你的编辑器实际端口不是 `39281`，要把上面的 URL 改成 `MCP` 菜单里复制出来的地址
* 如果端口被占用，编辑器可能会自动换到别的端口，因此不要硬编码默认端口

### 直接编辑 `config.toml`

也可以手动写到 Codex 配置里。OpenAI 官方文档给出的 MCP 配置文件路径默认是：

* `~/.codex/config.toml`

你可以添加：

```toml
[mcp_servers.ongekiFumenEditor]
url = "http://127.0.0.1:39281/mcp"
```

如果你希望某个项目单独使用，也可以写到项目级的 `.codex/config.toml`。

### 在 Codex 里怎么用

接入完成后，Codex 就可以通过这个 MCP Server 读取当前编辑器状态，或者执行运行时脚本。

推荐用法：

1. 先让 Codex 调 `editor.get_current_summary`
2. 确认当前打开的是目标谱面
3. 只读查询优先用 `editor.*`
4. 真正修改谱面时再调用 `script.compile` 和 `script.run_*`

你也可以在项目的 `AGENTS.md` 里补一句约束，减少模型忘记调用 MCP 的情况，例如：

```md
如果任务涉及当前运行中的 Ongeki Fumen Editor，请优先使用 `ongekiFumenEditor` MCP server 读取当前编辑器状态；只有在确实需要修改谱面时，才调用 `script.*` 工具。
```

### Codex 使用这个服务时的注意事项

* 首次调用会弹出授权确认窗口
* 推荐让 Codex 传 `requestedBy` 和 `clientId`
* 推荐保留 `requireConfirmation = true`
* 推荐保留 `wrapUndoTransaction = true`
* 如果你只想让 Codex 查当前谱面信息，不要一上来就跑 `script.run_*`

## 首次调用时会发生什么

第一次调用 MCP 工具时，编辑器会弹出确认窗口。

你需要确认的内容通常包括：

* 当前要调用的工具名
* 请求来源 `requestedBy`
* 客户端 ID `clientId`
* 请求预览内容

你还可以选择：

* 在本次程序运行期间，默认允许该客户端的后续请求
* 在每次脚本执行前，先备份谱面文件

如果之后想取消授权，可以在 `MCP` -> `已连接使用的客户端` 中撤销。

## 当前可用的 Tools

### 只读编辑器工具

* `editor.get_current`
  * 获取当前激活的编辑器
* `editor.list_opened`
  * 获取当前所有已打开编辑器
* `editor.get_current_summary`
  * 获取当前激活编辑器的轻量摘要
  * 包括编辑器 ID、文件路径、脏状态，以及物件数量统计

### 脚本工具

* `script.compile`
  * 编译脚本，并执行安全检查，但不运行
* `script.run_current_editor`
  * 对当前激活编辑器执行脚本
* `script.run_editor`
  * 对指定 `editorId` 的编辑器执行脚本
* `script.get_last_result`
  * 获取最近一次脚本执行结果

## 推荐调用顺序

建议外部客户端按下面的顺序使用：

1. 先调 `editor.get_current_summary`
   * 确认当前是否真的打开了目标谱面
   * 记录返回的 `editorId`
2. 编写脚本前，先调 `script.compile`
   * 先看编译错误和安全检查结果
3. 再调 `script.run_current_editor` 或 `script.run_editor`
   * 推荐带上 `expectedEditorId`
   * 推荐保留 `requireConfirmation = true`
   * 推荐保留 `wrapUndoTransaction = true`
4. 最后用 `script.get_last_result` 读取最近执行结果

## 常用参数说明

### `requestedBy`

请求来源名称。建议填写客户端名称，例如：

* `Claude Desktop`
* `Cline`
* `My MCP Test Client`

### `clientId`

客户端实例标识。建议填写一个能区分会话或实例的 ID。

### `expectedEditorId`

用于防止“当前激活编辑器已经切走了，但脚本还执行到错误目标”的情况。

### `requireConfirmation`

是否要求用户交互确认。建议默认保持 `true`。

### `wrapUndoTransaction`

是否把脚本变更包装进一次撤销事务。通常建议保持 `true`，这样在编辑器里可以更好地撤销脚本产生的修改。

### `transactionName`

脚本对应的撤销事务名称。如果不填，服务端会使用默认事务名。

## 脚本使用限制

MCP 运行时脚本不是无约束执行，当前有这些限制：

* 会进行安全检查
* 一些高风险 API / 关键字会被拦截
* 变更谱面时，要求通过 `UndoRedoManager.ExecuteAction(...)` 这类可撤销方式执行

因此更推荐的策略是：

* 纯读取需求优先使用 `editor.*`
* 真正要改谱面时，再使用 `script.*`
* 先 `compile`，再 `run`

## `skill://` 资源怎么用

如果客户端支持 MCP resources，可以先读取：

* `skill://index`

然后再按需读取具体技能文档，例如：

* `skill://ongeki-fumen-editor/index`
* `skill://ongeki-fumen-editor/SKILL.md`

这类资源是只读的，更适合给客户端提供仓库内置说明，不适合替代真正的编辑器状态读取。

## 使用建议

* MCP Server 主要面向“当前已经运行中的编辑器”
* 如果你只是想读取当前谱面概要，优先用 `editor.get_current_summary`
* 如果你要执行脚本修改谱面，务必保留确认和撤销包装
* 如果客户端很多，定期在 `MCP` 菜单里清理不再使用的授权

## 相关页面

* [10.2 编写及运行脚本](https://github.com/NyagekiFumenProject/OngekiFumenEditor/wiki/Tutorial_10_2(zh-CN))
* [13. 数据备份和抢救](https://github.com/NyagekiFumenProject/OngekiFumenEditor/wiki/Tutorial_13(zh-CN))
* OpenAI Codex MCP 文档：
  * https://developers.openai.com/codex/mcp
  * https://developers.openai.com/learn/docs-mcp
