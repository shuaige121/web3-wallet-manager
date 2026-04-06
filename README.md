# Web3 钱包管理器

朋友定制的批量 Web3 钱包管理工具。基于 Tauri v2 构建，单文件免安装 Windows 原生应用。

![screenshot](docs/screenshot.png)

## 功能

### 钱包生成
- 批量生成（无上限），Web Worker 多线程不卡界面
- HD 钱包（BIP-39 助记词 + BIP-44 派生），12/24 词可选
- 靓号地址生成（自定义前缀/后缀）
- 趣味助记词模式（优先包含有趣的 BIP-39 词汇）
- 增强随机性（多源熵混合）

### 安全分片存储
- 私钥分 3 段（22+21+21 hex），地址分 3 段（14+13+13 hex）
- 助记词分 3 段存储
- 自动分包导出（每包 N 个钱包，3 个 CSV + zip 下载）
- AES-GCM 加密导出/导入（SubtleCrypto）
- 单个分片泄露无法还原完整私钥

### 批量操作
- **批量归集**（多 → 一）：自动扣 Gas，nonce 管理
- **批量分发**（一 → 多）：固定/自定义金额
- **钱包间随机互转**：模拟链上活跃度，随机金额+随机延迟
- **环形转账**：A → B → C → ... → A
- **均分转账**：选中钱包平均分配
- **跨网络任务队列**：多条链依次执行
- ERC-20 代币余额查询 + 批量转账
- Gas 预估 + 交易状态实时追踪

### 管理功能
- 钱包命名/别名，支持搜索
- 钱包标签分组（空投、做市、热钱包等）
- 地址二维码 + 一键复制
- 余额快照历史对比
- 导出地址列表（无私钥，方便分享空投名单）
- 操作日志导出

### 多网络支持
以太坊主网 / BSC / Polygon / Arbitrum / Optimism / Base / Avalanche / 自定义 RPC

### 桌面体验
- Windows Mica/Acrylic 毛玻璃背景
- 自定义标题栏 + 霓虹发光边框
- 开屏动画（粒子 + 双层旋转光环）
- 系统托盘（右键：显示/隐藏、余额小组件、退出）
- 悬浮余额小组件（always-on-top 透明小窗口）
- 亮/暗主题自动跟随系统
- GPU 加速动画，60fps 流畅

### 安全设计
- 纯前端，私钥不离开本地
- CDN 零依赖，JS 库内嵌
- innerHTML XSS 防护（escapeHtml）
- 分片合并完整性校验
- 离线检测 + 离线可用

## 安装

### 免安装版（推荐）
下载 [Releases](../../releases) 页面的 `Web3钱包管理器.exe`，双击运行。

### 从源码构建
需要：Rust 1.94+、Visual Studio Build Tools (MSVC)

```bash
# 克隆仓库
git clone https://github.com/shuaige121/web3-wallet-manager.git
cd web3-wallet-manager

# 安装 Tauri CLI
cargo install tauri-cli

# 构建
cd src-tauri
cargo tauri build
```

产出在 `src-tauri/target/release/wallet-manager.exe`

## 使用方法

1. 双击 EXE 启动（开屏动画 → 主界面）
2. 左侧分包面板：依次上传 `01_head`、`02_middle`、`03_tail` 的 `wallets.csv`
3. 自动合并还原完整地址和私钥
4. 切换到「管理」tab 查余额，「转账」tab 做批量操作

### 生成新钱包
1. 「生成」tab → 输入数量 → 点击生成
2. 可选 HD 模式（助记词派生）或靓号模式
3. 自动分包导出为 zip（每包含 3 个 CSV 分片文件）

### 批量转账
1. 「转账」tab → 选择模式（归集/分发/互转/环形）
2. 填写目标地址和金额
3. 自动 Gas 预估 → 确认 → 执行
4. 实时日志 + 交易追踪

## 技术栈

- **Tauri v2** — Rust 原生壳，WebView2 渲染
- **ethers.js v6** — 钱包生成、签名、交易
- **JSZip** — 分包 zip 打包
- **window-vibrancy** — Windows Mica/Acrylic 效果
- **SubtleCrypto** — AES-GCM 加密

## 许可证

[MIT](LICENSE)
