# Claude 完整部署与订阅使用指南

> 本手册整理了从**本地隔离环境部署**、**住宅 IP 搭建**、**美区 App Store 订阅付款**到**触发 KYC 实名认证避坑通关**的全流程操作说明，以及适合拥有海外资源用户的进阶替代方案。
>
> 📄 需要离线阅读或转发给朋友？可直接下载仓库内置的 **[PDF 排版版手册](./docs/claude-deployment-guide.pdf)**。

---

## 流程总览

```mermaid
flowchart TD
    A["1. 准备材料与账号"] --> B["2. Docker 部署 Goldcage 隔离环境"]
    B --> C["3. 购买 VPS 并搭建 3x-ui 节点"]
    C --> D["4. 开启 TUN + 全局代理并测试 Claude"]
    D --> E["5. 美区 Apple ID 准备支付并在 iPhone 订阅"]
    E --> F{"是否触发 KYC 认证？"}
    F -- "未触发" --> H["7. 停用手机端，电脑端长期使用"]
    F -- "触发认证" --> G["6. 手机端持护照完成 Persona KYC"]
    G --> H
```

---

## 前置准备清单

| 准备项 | 用途说明 | 备注 |
| :--- | :--- | :--- |
| **电脑** | 运行 Docker 隔离环境及日常主力使用 Claude | 推荐配合 WorkBuddy 等 AI Agent 辅助部署与排错 |
| **苹果手机（iPhone）** | 仅用于通过美区 App Store 订阅付款，以及必要时扫码做 KYC | 订阅完成后请勿在手机端日常使用 Claude |
| **美区 Apple ID** | 用于下载 Claude App 并完成苹果内购订阅 | 可购买官方礼品卡充值余额，或绑定虚拟卡（按需选择） |
| **有效中国护照** | 若触发 KYC 实名认证时用于拍摄核验 | 暂未办理可按需再办：工本费约 120 元，现场办理约 30 分钟，邮寄约 1 周到手 |
| **住宅 IP（VPS）** | 提供纯净海外网络出口，降低封号风控 | 下文提供低成本搭建教程及海外硬件自建方案 |
| **注册邮箱 / Google 账号** | 用于注册登录 Claude 账号 | 正常注册即可，本文不再赘述 |

---

## 第一步：部署电脑端隔离 Linux 环境（Goldcage）

为了隔离本地环境且避免传统虚拟机的高资源占用，推荐在电脑的 Docker 中部署开源项目 **Goldcage**（在 Docker 内运行隔离 Linux 环境）：

1. **项目地址**：[jidouqie/goldcage (GitHub)](https://github.com/jidouqie/goldcage)
2. **推荐部署方式**：直接让 **WorkBuddy** 等 AI Agent 读取项目并协助完成部署。
3. **原理与详细说明书**：参考博主“吉豆茄”编写的官方文档：[Goldcage 使用说明书（飞书文档）](https://vvffnxnjwe1.feishu.cn/docx/PfvJda9cDoKiicxshoFcQEPUnnc)

> [!TIP]
> 后续如何在该隔离 Linux 环境中操作和使用 Claude，如遇命令行或环境配置问题，同样可以直接询问 WorkBuddy 按指引解决。

---

## 第二步：购买 VPS 与搭建住宅 IP（3x-ui）

### 1. 购买双 ISP VPS

参考博主“吉豆茄”文档中的渠道：[ZoroCloud 购买入口](https://my.zorocloud.com/aff.php?aff=3293)

按以下配置选择（见下方截图）：
- **地区**：`美国 双ISP`（标注“家宽”）
- **线路**：选择第一个 —— **美国9929&CMIN2云服务器（原生双ISP）**
- **参考套餐**：`US-Titan-Mini`（1核 E5 v4 / 1 GB DDR4 / 10 GB SSD / 50 Mbps / 400 GB 月流量，Debian 12.0，洛杉矶 NTT）
- **参考费用**：基础套餐 ¥4.80 + 1 个原生双 ISP IP ¥30.00 = **¥34.80 / 月**

![ZoroCloud 美国双ISP配置参考](./assets/zorocloud-config.png)

**客观说明**：
- **优势**：国内可直连该 VPS，搭建完成后同样支持直连；虽然 30 元档位本质属于“伪住宅 IP”（机房原生双 ISP），但实测可正常使用 Claude。
- **替代**：该 VPS 综合性能与线路质量较为一般。如果你已有更优质的 VPS 可直接替换；若在海外有电脑或亲友硬件条件，可直接参考文末[进阶替代方案](#进阶替代方案)搭建真住宅 IP。

### 2. 搭建 3x-ui 节点

- **视频教程**：参照“芝士知识”的搭建教程：[YouTube 住宅 IP 搭建视频](https://www.youtube.com/watch?v=ut3F2zhbsGI&t=902s)

> [!IMPORTANT]
> **两个关键避坑点**：
> 1. **Clash 协议兼容**：3x-ui 面板初始生成的连接协议默认无法直接接入 Clash 客户端（未开启兼容协议）。遇到此问题直接把配置情况发给 WorkBuddy，按步骤开启对应协议即可解决。
> 2. **代理模式要求**：日常使用 Claude 时，代理客户端务必开启 **TUN 模式** 和 **全局代理（Global）**。

---

## 第三步：环境测试与美区支付方式准备

1. **验证 Claude 连通性**
   - 完成 Goldcage 与住宅 IP 配置后，开启 **TUN + 全局代理**，在电脑隔离环境中打开 Claude。
   - 注册并登录账号（可使用 Google 账号），先发送几条中文对话测试连通性（正常中文对话无问题）。
2. **准备美区 App Store 付款方式**（根据自身情况选择适合的支付方式）
   - 在 iPhone 上登录**美区 Apple ID**。
   - **方式一：官网购买礼品卡**：访问 [Apple 官方礼品卡购买页](https://www.apple.com/shop/buy-giftcard/giftcard) 购买美区礼品卡，将兑换码充值到自己的美区 Apple ID 余额中。
   - **方式二：绑定虚拟卡**：办理虚拟信用卡绑定至 App Store（本文不做具体渠道推荐，可自行在 X / Twitter 搜索挑选）。

---

## 第四步：通过美区 App Store 安全订阅 Claude

### 支付渠道对比
- **网页端虚拟卡直付**：部分虚拟卡宣称支持在 Claude 电脑网页端直接订阅，但存在触发支付风控/封号的隐患（未实测，建议自行权衡）。
- **iOS 苹果内购（更稳妥）**：走 Apple 支付体系相对稳妥，即便后续账号遭遇异常封禁，也更容易通过苹果渠道申请退款。

### 手机端订阅操作步骤

1. **安装代理客户端**：在 iPhone 上下载 **Clash Mi**（免费，需提前在第二步的 3x-ui 中配好 Clash 协议）或 **Shadowrocket（小火箭）**。
2. **环境配置**：手机系统时区与语言无强制要求；若求稳妥可开启**飞行模式 + Wi-Fi**（未开实测也可通过，按需选择）。
3. **开启全局代理**：在手机代理软件中连接前面搭好的住宅 IP，并切换为 **全局模式**。
4. **下载并订阅**：在美区 App Store 下载 **Claude** App，登录你的账号并选择对应套餐完成内购订阅。

> [!WARNING]
> **如遇苹果支付风控（弹窗提示“无法完成购买”）**：
> - **原因**：美区 Apple ID 触发了苹果安全风控（礼品卡余额支付与虚拟卡支付均可能遇到）。
> - **申诉方法**：点击弹窗引导进入 Apple Support 支持页面，用英文礼貌说明是本人正常消费即可。
>   - **防查重提示**：以下模板**仅作表达思路参考**，建议尽量用自己的口头中文写完后再翻译成英文，**不要直接原样复制粘贴**，否则可能会被系统查重而影响审核通过。
>   - **参考英文（余额支付）**：`Hello, I received a "Your purchase could not be completed" error when trying to subscribe using my Apple Account balance. This account belongs to me and is for my personal use. Could you please help review and lift the restriction on my account? Thank you.`
>   - **中文对照**：“你好，我尝试用我的 Apple 账户余额订阅时收到了‘无法完成购买’的弹窗提示。这个账号是我本人正常使用的，麻烦帮我审核并解除一下账号限制，谢谢。”
>   - （若为虚拟卡支付，将余额相关表述替换为你的支付卡片即可，如 `my payment card`。）
> - **切记红线**：提交申诉后，**绝对不要再反复尝试支付、不要绑定新的支付方式、也不要继续充值余额**！耐心等待苹果官方邮件回复解除风控后，再重新点击订阅即可成功。

---

## 第五步：KYC（Persona）实名验证避坑通关指南

有传言称使用虚拟卡或余额支付容易触发 KYC 验证，但实际因人而异（有人触发、有人不触发），无需过度焦虑。若在**完成付款后**确实弹出 KYC 验证提示，只需使用有效中国护照（如尚未办理可现办）即可通过。

> [!CAUTION]
> **核心红线：Claude 的 Persona 认证流程不可返回上一步！**
> 操作前请务必逐字看清每一步，尤其是**第三步绝对不要点击 `Another method`**，否则将直接掉入几乎无解的“4 选 2”审核陷阱。

### 五步通关实操（整理自 X 实测攻略）

1. **跨端接力启动验证**
   - 在电脑端或手机 App 端找到 KYC 验证提示，点击继续验证，随后点击 **`Begin verifying`**。
   - 若在电脑上弹出，**不要用电脑摄像头硬拍**：直接复制浏览器地址栏的验证链接发送到手机，用手机自带浏览器（Safari / Chrome）打开；或在电脑端点击 **`Continue on another device`** 扫码转至手机端完成。

2. **坦荡选择国家**
   - 在国家下拉菜单中直接找到并选择 **`China`**，点击 **`Select`**。
   - 进入 `Verify your camera`（验证相机）界面时，直接点击 **`Continue`** 授权相机权限。

3. **严禁点击 `Another method`！（全网最高翻车点）**
   - 系统提示准备拍摄 **`Government ID`（政府签发的身份证件）** 时，页面上**不会**单独显示 `Passport（护照）` 按钮，底部却有一个不起眼的 **`Another method`（其他方式）** 选项。
   - **正确操作**：`Government ID` 本身就已经包含护照！**直接继续按 `Government ID` 流程操作**，千万不要点 `Another method`！
   - **踩坑后果**：一旦点了 `Another method`，系统会判定你无法提供标准证件，立即跳转至 **`Select two of the following`**（4 选 2 身份证明）地狱模式，要求同时提供两份证明文件（如身份证、驾驶证等，而中国大陆身份证/驾照通常不被系统认可，直接卡死）。

4. **手机拍摄中国护照原件**
   - 取出有效期内的中国护照原件，翻到带有**个人照片与底部机读码**的信息页。
   - 将护照平放在光线充足、无反光的桌面上，用手机取景框完整对准信息页。
   - **无需手动按快门**，Persona 系统会自动识别边框并抓拍。完成后会出现 `Front of ID` 预览图，仔细检查文字与头像是否清晰无反光；若模糊请点击 **`Retake photo`** 重拍。

5. **光线与转头——完成人脸活体检测**
   - 保持面部完整居中在取景框内，按照屏幕指示**缓慢左右转头**，系统会自动完成多角度活体抓拍（全程约 1 分钟，跟着引导稳住节奏即可）。
   - 抓拍结束后页面显示 **`Verifying`（正在核验）**，保持页面开启切勿关闭或刷新。等待约 1–2 分钟后，页面自动刷新并提示 **`Congratulations, you are done!`**，即代表 Persona 实名核验 100% 通关。

### 补救方案：万一误点进入“4 选 2”怎么办？

如果不慎点错选项导致卡死，不必慌张：
1. 在当前认证网站页面内寻找支持/申诉通道（可开启浏览器网页翻译查找）。
2. 提交工单说明自己操作失误选错了国家/证件类型，且页面无法返回重选，请求重置认证流程。
   - **防查重提示**：以下内容**仅作参考**，请尽量用自己的口头语言改写后再翻译成英文提交，**避免直接复制模板导致被查重**。
   - **参考英文**：`Hi, I accidentally selected the wrong option during the identity verification process, and the page does not allow me to go back and re-select. Could you please reset my verification session so I can restart it? Thank you.`
   - **中文对照**：“你好，我在身份认证过程中不小心选错了选项，而且页面不支持返回重选。请问能否帮我重置一下这次认证，让我重新开始？谢谢。”
3. 通常几个小时内即可重置完成，收到重置通知后严格按照上述五步重新完成认证即可。

---

## 第六步：订阅完成后的日常安全规范

> [!TIP]
> **支付完成后，立刻停止在手机端使用 Claude！**

- **防 IP 泄漏**：手机端极易因切换蜂窝网络、代理掉线或忘记开全局而暴露真实 IP，导致账号风控封禁，得不偿失。
- **自动续费机制**：通过 App Store（或虚拟卡）成功订阅后，系统每月会自动扣款续费（只需确保美区 Apple ID 余额充足即可），完全无需再次打开手机端 Claude。
- **日常使用**：今后仅在电脑端的 **Goldcage 隔离环境 + 住宅 IP（全局 + TUN 模式）** 下安心使用 Claude。

---

## 进阶替代方案

如果你在海外拥有硬件或亲友资源，可跳过上述繁琐的代理与隔离步骤（“超能力”玩法）：

1. **最精简终极方案（海外现成电脑 + UU 远程）**
   - 直接在海外的电脑上安装并完成 Claude 订阅，国内使用 **UU 远程** 等低延迟远程桌面软件连接操作，最省心、最稳定。
2. **零月租真住宅 IP 方案（海外亲友 + N100 小主机）**
   - 在闲鱼购买一台 **Intel N100 小主机** 寄给海外亲友插电联网，即可直接拥有一台真正的海外实体家宽主机。
   - 随后同样参考“芝士知识”的视频教程部署代理服务，既省去了每月租用住宅 IP 的持续费用，又拥有更高的 IP 纯净度。

---

## 参考链接汇总

| 资源名称 | 链接地址 | 用途 |
| :--- | :--- | :--- |
| **Goldcage 项目仓库** | https://github.com/jidouqie/goldcage | Docker 部署轻量级隔离 Linux 环境 |
| **吉豆茄使用说明书** | https://vvffnxnjwe1.feishu.cn/docx/PfvJda9cDoKiicxshoFcQEPUnnc | Goldcage 部署原理与详细图文教程 |
| **芝士知识搭建教程** | https://www.youtube.com/watch?v=ut3F2zhbsGI&t=902s | 3x-ui 住宅 IP / 自建家宽代理教学 |
| **ZoroCloud VPS 购买** | https://my.zorocloud.com/aff.php?aff=3293 | 选购美国原生双 ISP VPS（约 ¥34.80/月） |
| **Apple 官方礼品卡** | https://www.apple.com/shop/buy-giftcard/giftcard | 购买美区苹果礼品卡为 App Store 充值 |
