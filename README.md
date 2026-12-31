# VisionFlow — Visual Screen Rule & Desktop Automation Studio

<p align="center">
  <strong>Native Windows visual screen-region monitoring, priority rule studio, AI rule generation, and portable <code>.vfpack</code> presets.</strong>
</p>

<p align="center">
  <a href="https://ai-game-world.com">Website (ai-game-world.com)</a> •
  <a href="https://ai-game-world.com/demo/">Interactive Practice Bench</a> •
  <a href="https://afdian.com/a/VisionFlow">Afdian (爱发电官方主页)</a> •
  <a href="https://github.com/yshd0324/VisionFlow/releases/latest">Download Latest Release (v2.2.2)</a> •
  <a href="#中文简介">中文简介</a>
</p>

---

## Overview

**VisionFlow** is a general-purpose Windows desktop automation studio powered by pure screen-pixel computer vision — no memory reading, no code injection, and no Python installation required.

- **Bilingual UI (`English` ↔ `简体中文`)**: Auto-detects Windows display language on first launch, with instant 1-click **`EN / 中文`** switching across login, Visual Calibrator, and Rule Studio.
- **4 Universal Visual Primitives**: Calibrate **Progress Bars (`bar[*]`)**, **Button Slots**, **Watch Zones**, and **Icon Templates (`icon[*]`)** on any Windowed / Borderless Windowed Windows application.
- **Visual Priority Rule Engine**: Drag-to-order rules with nested `AND / OR / NOT`, duration debounce (`for`), state flags, locks, Mode A/B toggle (`F9`), manual-key yield protection, and a global high-priority emergency channel.
- **Record → AI Prompt → Auto-Validated Rules**: Record real interactions, export a structured prompt to ChatGPT / Claude / DeepSeek / Kimi, and import validated rule JSON in one click.
- **Portable `.vfpack` Format**: Export your calibrations, icon templates, and rule sets into a single `.vfpack` archive to back up, migrate PCs, or load external preset packs.
- **1-Day Automatic Free Trial**: Download free and register your unique username inside the app — eligible new PCs automatically receive a 1-day full-feature trial (1 per PC).

## Download & Installation (Windows 10 / 11 64-bit)

1. Go to [**Releases → Latest (`v2.2.2`)**](https://github.com/yshd0324/VisionFlow/releases/latest) and download **`VisionFlow_v2.2.2.zip`**.
2. Extract the archive to a regular folder (e.g. `D:\VisionFlow`). Do **not** launch directly from inside the ZIP.
3. Double-click **`Start_VisionFlow.bat`** (or `启动工具.bat`) to start VisionFlow.
   - *Windows SmartScreen note*: VisionFlow is natively compiled and currently unsigned with a commercial EV certificate. If Windows Defender SmartScreen prompts on first launch, click **More info → Run anyway** and whitelist the extracted folder.
4. Register a free username inside the app (leave the license key blank on a new PC to activate the automatic 1-day free trial).
5. **Practice in 3 Minutes**: Open our browser-based [**Interactive Practice Bench**](https://ai-game-world.com/demo/) (live progress bars, cooldown buttons, alert icons & Freeze mode) to try calibration, rule building, and AI recording right away!
6. Manage renewals or activate plans anytime at **[ai-game-world.com](https://ai-game-world.com/#pricing)**.

### Integrity Verification (v2.2.2)

```text
File:   VisionFlow_v2.2.2.zip
SHA256: 7e2d6388e7e269d31bedf399dc0e23c229c185668ec3a409d43dc55faefe7285
```

Verify in Windows PowerShell:

```powershell
Get-FileHash .\VisionFlow_v2.2.2.zip -Algorithm SHA256
```

---

## 中文简介

**VisionFlow（视界流）** 是一款基于纯屏幕图像识别的通用 Windows 视觉规则与桌面自动化工作室（Nuitka 原生编译，免装 Python，解压即用）。

### 核心特性
- **4 种通用视觉元件**：支持任意 Windows 窗口实时抓取，自由命名并框选 **数值条 (`bar[*]`)**、**按钮槽位**、**监控区域** 与 **图标模板 (`icon[*]`)**。
- **可视化优先级规则编辑器**：拖拽排序优先级，支持 `AND / OR / NOT` 嵌套条件、持续时间防抖、状态旗标、防打断保护锁、模式 A/B 热键切换与高优先级紧急通道。
- **操作录制 + AI 辅助生成规则**：白名单录制已绑定按钮的真实操作，一键导出提示词给 DeepSeek / 豆包 / Kimi / ChatGPT / Claude，粘贴回复即可自动校验导入。
- **`.vfpack` 配置包一键导入 / 导出**：将全部校准图、模板与规则打包为单个 `.vfpack` 文件，方便备份、换机或加载外部场景配置包。
- **新设备自动 1 天免费体验**：下载软件后留空卡密直接注册用户名，系统自动为首次使用的电脑开通 1 天完整免费体验（每台电脑限 1 次）。

### 快速开始
1. 前往本仓库右侧 [**Releases**](https://github.com/yshd0324/VisionFlow/releases/latest) 免费下载 **`VisionFlow_v2.2.2.zip`**。
2. 解压至任意非系统盘目录（如 `D:\VisionFlow`），双击 **`启动工具.bat`** 启动。
   - *安全软件提示*：首次运行如遇 Windows SmartScreen 拦截，点击 **「更多信息 → 仍要运行」** 并加入白名单即可。
3. **3 分钟快速练手**：打开官方 [**在线互动练手测试页**](https://ai-game-world.com/demo/)（内置进度条、冷却按钮、闪烁图标与一键冻结框选模式），零门槛体验校准、写规则与 AI 录制复盘全流程！
4. 详细操作教程请阅读解压目录下的 **`VisionFlow使用说明.md`**。
5. 续费与正式授权开通请访问官网：**[https://ai-game-world.com](https://ai-game-world.com)**，或访问我们的爱发电官方创作者主页：**[https://afdian.com/a/VisionFlow](https://afdian.com/a/VisionFlow)**。

---

## License

This repository hosts official binary releases and documentation for **VisionFlow** (closed-source proprietary software). See [`LICENSE`](./LICENSE) for full terms.
