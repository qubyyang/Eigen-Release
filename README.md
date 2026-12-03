# Eigen

Eigen 是一个 macOS 上的本地隐私控制台。Agent 要读文件、写文件、联网或调用子 Agent 时，Eigen 先在本机检查其中的凭据和常见个人信息，拦下后由你决定拒绝、允许一次，还是脱敏后继续。检查、规则和记录都留在这台 Mac 上，Eigen 不联网。

支持 4 个客户端：Claude Code、WorkBuddy、GitHub Copilot Desktop、VS Code Copilot。

## 截图

**概览**：三步显示当前进度：接入客户端、收到第一个事件、有请求等你决定。

![概览](screenshots/overview.png)

**待处理**：每张卡片用一句话说明哪个客户端要把哪类数据交给谁。

![待处理](screenshots/inbox.png)

**预览并决定**：左边是原文，右边是脱敏后的文本，被替换的内容在两栏里高亮。

![请求内容预览](screenshots/preview.png)

**会话记录**：按会话查看每个事件检测到什么、做了什么决定。

![会话记录](screenshots/activity.png)

截图里的姓名、证件号、电话和邮箱都是合成数据。

## 下载

**[下载 Eigen-1.1-universal.dmg](https://github.com/qubyyang/Eigen-Release/releases/latest/download/Eigen-1.1-universal.dmg)**

历史版本见 [Releases](https://github.com/qubyyang/Eigen-Release/releases)。

- 系统要求：macOS 14 或更新版本
- 架构：Universal（Apple Silicon 与 Intel）
- 安装包已用 Developer ID 签名并通过 Apple 公证，可以直接打开

## 安装

1. 打开 DMG，把 `Eigen.app` 拖入 `/Applications`。
2. 启动 Eigen。第一次启动会创建本地加密数据库，并把密钥保存在 macOS 钥匙串。
3. 在「客户端」页为要接入的客户端点「全局安装」。装一次，这台 Mac 上该客户端的所有会话都会检查。
4. 重启客户端或新开一个会话，回到 Eigen 的「概览」确认已收到事件。

请先把 App 移入 `/Applications` 再安装集成。写入各客户端的命令里有 App 的路径，App 换了位置或被删除后集成不再起作用；移动或删除前，先在「客户端」页移除集成。

只想管某个项目时，在「工作空间」添加文件夹，再到「客户端」页选中它安装项目级集成。

## 校验

```sh
shasum -a 256 Eigen-1.1-universal.dmg
```

1.1 的 SHA-256：

```
d996ab93cc78eb7c4c6afa5cbcf16496b672afe607926cb87a1896970d6fed90
```

## 使用

- 有请求需要你决定时，Eigen 发一条系统通知，写明客户端、工具、接收方和数据类型，不含原文。点击通知打开「待处理」。
- 在卡片上点「预览并决定」查看原文和脱敏文本，然后选一项：
  - **拒绝**：关闭这个请求。
  - **允许一次**：只对这一次完全相同的操作放行，会过期。
  - **脱敏一次**：下次同一操作改用脱敏后的内容。
  - **创建规则**：为这类数据和接收方定一条长期规则。
- 决定后回到客户端重新发起操作。Eigen 不会替你重放。
- 默认规则：
  - 凭据、私钥和你登记的私密内容始终拦截；发往网络、MCP 或子 Agent 时不能批准。
  - 工具直接读取 `.env`、`.ssh`、`.aws`、私钥文件或钥匙串文件时固定拒绝。
  - 居民身份证号和银行卡号默认拦截。
  - 你在提示词里亲手输入的、或只写入本机文件的邮箱、电话、车架号和统一社会信用代码默认只记录不拦截。要拦截，在「隐私规则」里为它们建「先询问」或「拒绝」规则。
- 关闭主窗口后 Eigen 留在菜单栏继续运行。退出 Eigen 会停止检查。
- 「设置」里的「本地文本脱敏」可以手动粘贴一段文本，得到脱敏结果后复制。Eigen 不读取剪贴板。

## 已知限制

- **Eigen 没有运行时，全局集成放行且不留记录。** 请让它留在菜单栏。
- 能识别的是有固定格式的内容：常见格式的密钥和 Token、私钥、数据库连接串、邮箱、电话、居民身份证号、银行卡号、车架号、统一社会信用代码，以及你登记的原文。姓名、地址、订单号、截图里的内容和没有固定格式的机密认不出来。Eigen 不能代替你自己的检查。
- 各客户端能做的不一样。Claude Code 和 WorkBuddy 可以拦截工具调用、改写参数、阻断提示词。Copilot 可以拦截和改写工具调用，但提示词只能记录，不能拦截。
- 只有 Claude Code 的拦截和提示词阻断在真实会话里验证过。WorkBuddy 按 5.11.3 安装包里的代码核对过协议，Copilot 按公开文档实现，两者都还没有在真实会话里验证。
- 远程会话、附件、编辑器自动带入的上下文，以及客户端自身超时或出错的情况不在检查范围内。

## 数据

数据保存在本机 `~/Library/Application Support/Eigen`，数据库是加密的，密钥在 macOS 钥匙串里。原文预览只在内存里短暂保留。

Eigen 不发出任何网络请求，也不会自己检查更新。新版本请到 [Releases](https://github.com/qubyyang/Eigen-Release/releases) 查看。

卸载时先在「客户端」页移除所有集成，再删除 App 和上面的目录。

## 反馈

问题和建议请提交到 [Issues](https://github.com/qubyyang/Eigen-Release/issues)。
