好的，根据您当前最新的 `content.js` 和 `background.js` 代码，我重新编写了一份干净的二次开发说明。**已去重、去冗、统一版本号 1.2.0**，并修正了所有与实际代码不符的描述。

---

# 文本转二维码插件 - 二次开发说明

> **版本**：v1.2.0  
> **作者**：ls_wuzhen20  
> **协议**：CC0-1.0  
> **源码仓库**：[Gitee](https://gitee.com/cnwz/text2qr-extension)

---

## 1. 项目概述

本插件是一款基于浏览器 Manifest V3 的扩展，支持 **Chrome / Edge / Firefox**。它通过右键菜单将用户选中的文本转为二维码，以可拖拽浮窗展示，并提供：

- 多行文本输入与实时二维码生成
- 自动大写、自动格式化库位码（9/10 位字母数字自动加 `-`）
- 件码解析（26/28/29/31 前缀）与数字染色（商品码黄色、日期绿色、重量蓝色）
- **可选商品信息查询**（需加载 `productMap.js`）
- 当商品库缺失时自动降级为 **“基础版”**（隐藏商品信息，保留染色）

---

## 2. 文件结构与职责

```
插件根目录/
├── manifest.json          # 扩展清单（Manifest V3）
├── background.js          # 后台服务（右键菜单、脚本注入）
├── content.js             # 内容脚本（UI + 二维码生成 + 解析逻辑，内嵌 QRCode 库）
├── productMap.js          # 可选：商品名称映射文件（由用户自行准备）
├── qr-code-16.png         # 图标 16px
├── qr-code-48.png         # 图标 48px
└── qr-code-128.png        # 图标 128px
```

---

### 2.1 `manifest.json`

**关键权限**：

```json
"permissions": ["contextMenus", "activeTab", "scripting", "notifications"]
```

- `contextMenus`：创建右键菜单
- `activeTab`：获取当前标签页
- `scripting`：注入 `productMap.js` 和 `content.js`
- `notifications`：错误时弹出系统通知

**关键字段**：

```json
"background": { "service_worker": "background.js" }
```

---

### 2.2 `background.js`

**作用**：  
后台常驻脚本，负责创建右键菜单，并在用户点击菜单时按顺序注入脚本，最后发送消息触发浮窗。

**自定义右键菜单标题**（最常修改）：

```javascript
api.contextMenus.create({
    id: "convert-to-qr",
    title: "制码->英文输入法状态下按[&Q]",
    contexts: ["selection"]
});
```

- `title`：菜单显示的文字  
- **`&` 含义**：`&` 后的字母成为快捷键。右键菜单打开时，按下该字母键（无需组合键）即可触发菜单项。  
  - `&Q` → 按 `Q` 键执行  
  - `&C` → 按 `C` 键执行  
  - **注意**：此功能在 Windows / Linux 下有效，macOS 不支持。若不需要快捷键，直接去掉 `&` 即可。
- 修改后保存文件，刷新插件生效。

**注入顺序**：

```javascript
files: ["productMap.js", "content.js"]
```

1. `productMap.js` 先注入，定义 `window.productMap`（若存在）
2. `content.js` 后注入，根据 `window.productMap` 状态决定是否显示“基础版”

**消息通信**：  
注入完成后，通过 `api.tabs.sendMessage` 发送 `showQrFromText` 消息，携带选中的文本，`content.js` 监听该消息后创建浮窗。

---

### 2.3 `content.js`

这是插件的**核心逻辑文件**，包含全部 UI 和功能。代码结构遵循网页版 `MultiQRCodeModule` 的命名与逻辑。

#### 2.3.1 入口与初始化

- **自执行函数** `(function() { ... })()` 包裹，避免污染全局。
- **随机后缀** `SUFFIX` 生成唯一类名，避免与页面样式冲突。
- **检测商品库**：
  ```javascript
  const hasProductMap = window.productMap instanceof Map && window.productMap.size > 0;
  ```
  该变量决定：
  - 标题是否显示红色“基础版”标签
  - “显示商品信息”复选框是否可见
  - 商品信息查询是否执行

#### 2.3.2 UI 生成（`createFloatingWindow`）

浮窗包含：

- **标题栏**：显示“二维码” + 条件显示的“基础版”红字 + 关闭按钮
- **二维码列表**：滚动区域，每个二维码显示为 Canvas + 文本 + 可选商品信息
- **工具栏**：折叠面板，包含三个复选框
  - 自动大写
  - 自动格式化库位码
  - 显示商品信息（仅 `hasProductMap` 为 `true` 时显示）
- **文本输入框**：多行，实时触发二维码刷新

#### 2.3.3 核心函数一览

| 函数名 | 用途 | 依赖 productMap |
|--------|------|----------------|
| `formatLocationCode` | 将 9/10 位字母数字串格式化为 `XX-XX-XX` 或 `XX-XX-XX-XX` | 否 |
| `parseNumberSegments` | 解析件码（≥20 位数字）：按前缀（26/28/29/31）+ 总长度硬性判定商品码（5/7 位），提取日期、重量 | 否（仅用前缀+长度） |
| `buildExtraInfoHTML` | 用解析出的商品码查询 `productMap`，生成 `[商品] xxx` / `[日期]` / `[重量]` HTML | **是** |
| `colorizeDisplayText` | 对数字串染色（商品码黄色、日期绿色、重量蓝色），**始终执行** | 否 |
| `processLine` | 处理单行：支持 `;` 分隔显示文本、空格分隔多个码，应用“自动大写”和“自动格式化” | 部分（格式化时检查是否在 productMap 中） |
| `generateQRCodeCanvas` | 使用内嵌 `qrcode` 库生成 Canvas | 否 |
| `refreshQrList` | 读取输入框内容，调用上述函数生成所有二维码并渲染 | 根据 `showProductInfo` 和 `hasProductMap` |

#### 2.3.4 “基础版”判定逻辑

- **触发条件**：`hasProductMap === false`（即 `window.productMap` 未定义 / 不是有效 Map / 为空）
- **表现**：
  1. 标题显示红色 **“基础版”** 字样
  2. “显示商品信息”复选框隐藏
  3. 商品信息永不显示（`buildExtraInfoHTML` 提前返回空）
  4. **染色功能不受影响**，始终执行
- **目的**：让用户明确知晓当前未加载商品库，但核心的二维码生成和数字染色能力依然完整可用。

---

### 2.4 `productMap.js`（可选）

- **必须导出**：
  ```javascript
  window.productMap = new Map([
      ["商品条码", "商品名称"],
      ["6901234567890", "示例商品"]
  ]);
  ```
- 若文件不存在或加载失败，插件**静默忽略**，自动降级为“基础版”，不影响二维码生成。
- 可使用网页版工具的 **“条码转键值”** 模块生成该文件，或从 [商品名称库发布页](https://gitee.com/cnwz/xxcs/releases/tag/%E5%95%86%E5%93%81%E5%90%8D%E7%A7%B0%E5%BA%93) 下载示例。

---

## 3. 常见二次开发场景

### 3.1 修改浮窗外观（位置、大小、颜色）

- **位置**：`createFloatingWindow()` 中 `style` 的 `top` / `right`
- **尺寸**：`width: 360px; max-width: 90vw; max-height: 85vh`
- **颜色**：搜索 `style.textContent` 中的 `.${classes.xxx}` 类，调整 background、color、border 等

### 3.2 调整二维码参数

- **尺寸**：`generateQRCodeCanvas(text, size = 110)` 中的 `size` 默认 110px
- **纠错等级**：`qrcode(0, 'M')` 中的 `'M'` 可改为 `'L'`、`'Q'`、`'H'`
- **颜色**：`fillStyle = '#000000'` / `'#ffffff'` 可改为其他颜色

### 3.3 扩展件码解析（新增前缀）

在 `parseNumberSegments` 的 `baseLengthMap` 中添加新前缀，例如：

```javascript
const baseLengthMap = {
    '26': 20,
    '28': 23,
    '29': 23,
    '31': 27,
    '33': 29   // 新增
};
```

需确保 `总长度 - baseLen` 结果为 5 或 7。

### 3.4 自定义商品数据来源

目前从 `window.productMap` 读取。若想改为远程 API：

1. 在 `content.js` 顶部添加 `fetch` 请求，将数据存入 `productMap`
2. 在 `manifest.json` 中申请 `host_permissions` 或使用 `chrome.storage`

### 3.5 添加新用户选项（复选框）

1. 在 `ids` 和 `classes` 中声明新 ID
2. 在 `createFloatingWindow` 的 `optionsPanel` 中添加 `<label>` 和 `<input>`
3. 在 `initFromText` 中获取该复选框，绑定 `change` 事件
4. 在 `refreshQrList` 中读取其状态并应用逻辑

### 3.6 支持下载二维码图片

在 `qrItem` 中添加按钮：

```javascript
const downloadBtn = document.createElement('button');
downloadBtn.textContent = '下载';
downloadBtn.addEventListener('click', () => {
    const canvas = wrap.querySelector('canvas');
    if (canvas) {
        const link = document.createElement('a');
        link.download = 'qrcode.png';
        link.href = canvas.toDataURL();
        link.click();
    }
});
item.appendChild(downloadBtn);
```

---

## 4. 调试与测试

### 4.1 加载扩展

- **Chrome/Edge**：`chrome://extensions` → 开启“开发者模式” → “加载已解压的扩展程序”
- **Firefox**：`about:debugging` → “此 Firefox” → “加载临时附加组件” → 选择 `manifest.json`

### 4.2 调试后台脚本

- 在扩展管理页点击 **“service worker”**（Chrome）或 **“检查”**（Edge），打开 DevTools

### 4.3 调试内容脚本

- 在任意网页触发插件，然后在页面 DevTools 的 **“Sources”** 面板中找到 `content.js`（位于扩展 ID 目录下），可设置断点
- 或在 `content.js` 中添加 `debugger;`

### 4.4 常见错误

| 现象 | 可能原因 | 解决办法 |
|------|---------|----------|
| 右键菜单无反应 | Service Worker 未注册或权限不足 | 重新加载扩展，检查 `manifest.json` 权限 |
| 浮窗未出现，弹出“无法与当前页面通信” | 页面为 Chrome 内部页面（如 `chrome://`） | 换普通页面测试 |
| `productMap` 不生效 | `productMap.js` 语法错误或未导出 `window.productMap` | 检查文件内容，确保 Map 正确导出 |
| 二维码显示不全 | 文本过长或编码问题 | 缩短文本（输入框会自动截断）或调整 QR 版本 |

---

## 5. 兼容性注意事项

- **浏览器版本**：Chrome 88+、Edge 88+、Firefox 89+（需支持 Manifest V3 和 `scripting` API）
- **Safari**：不支持（未提供 `notifications` 和 `scripting` API）
- **类名随机化**：`SUFFIX` 由随机数生成，确保多个标签页互不干扰

---

## 6. 快速修改索引

| 需求 | 修改位置 |
|------|----------|
| 更改浮窗默认位置/大小 | `createFloatingWindow()` 中 `container` 的 `style` |
| 修改二维码尺寸 | `generateQRCodeCanvas` 的 `size` 参数（默认 110） |
| 调整文本截断长度 | `refreshQrList` 中 `ta.value.slice(0, 100)` |
| 增加新解析前缀 | `parseNumberSegments` 的 `baseLengthMap` |
| 更换商品数据源 | 顶部 `productMap` 的赋值逻辑 |
| 添加新选项复选框 | `createFloatingWindow` 的 `optionsPanel` |
| 修改右键菜单标题 | `background.js` 中 `contextMenus.create` 的 `title` |
| 调整防抖延迟 | `refreshQrList` 中 `setTimeout` 的延迟（300ms） |

---

## 7. 许可与致谢

- **许可证**：本项目采用 [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/)，允许任意使用、修改、再发布。
- **二维码库**：`qrcode-generator` by Kazuhiko Arase（MIT License）。
- **作者邮箱**：`me@cnwz.me`（ls_wuzhen20）
- **贡献致谢**：感谢 DeepSeek 在代码审计、架构设计与文档编写中提供的协作支持。

---

**最后更新**：2026-09-09