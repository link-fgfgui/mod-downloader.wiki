可下载模组的主程序（以下简称“主程序”）接收 mod-downloader 浏览器插件（以下简称“插件”）发送的模组数据时，需遵循以下标准：

**1. 通信协议与接口**
* **监听地址**：`127.0.0.1`
* **网络协议**：`TCP`，端口 `18801`
* **HTTP 请求**：`POST /`
* **Header**：`Content-Type: application/json`（注：插件不会触发跨域，主程序无需处理 `OPTIONS` 预检请求）。
* **响应要求**：为避免触发插件端的 10s 超时机制，建议主程序在接收到请求后，**优先完成 HTTP 响应**（返回状态码 `200` 及任意文本），再进行后续的下载或解析操作。

**2. 数据载荷 (Payload) 示例**
主程序将接收到一个 JSON Array，格式如下：
```json
[
  { "p": "mr", "id": null, "slug": "ae2", "file": "" },
  { "p": "cf", "id": null, "slug": "jei", "file": "123456" }
]
```

**3. 字段解析逻辑**
主程序需遍历 JSON 数组中的各个 Object，并按以下规则解析：
* **`p` (平台标识)**：
  * `"mr"` -> 请求 Modrinth 平台 API。
  * `"cf"` -> 请求 CurseForge 平台 API。
* **`id` (项目 ID)**：**建议优先解析**。若不为 `null`，则类型必为 `String`，对应平台的 Project ID。
* **`slug` (项目简称)**：当 `id` 为 `null` 时的**回退（Fallback）选项**。类型必为 `String`，对应两个平台的 Slug。
* **`file` (文件/版本 ID)**：**可选解析**。对应 Modrinth 的 `version_id` 或 CurseForge 的 `file_id`。类型必为 `String`，但可能为空字符串 `""`。

**4. 测试资源**
* **Edge 插件商店**：[mod-downloader](https://microsoftedge.microsoft.com/addons/detail/mod-downloader/pdekglaobkjmdhnhpgkecmhhefaaeemp)
* **GitHub 源码仓库**：[mod-downloader-chrome-plugin](https://github.com/link-fgfgui/mod-downloader-chrome-plugin)
