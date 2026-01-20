# 前端设计系统架构与起步指南（类 Material 3）

## 1. 设计系统的分层架构

> 核心原则：**设计语言 → 设计令牌（Tokens）→ 组件库 → 交互/模式 → 文档与治理**。

### 1.1 设计语言（Foundations）
- **品牌与视觉原则**：色彩、动效、形状、排版、密度、可达性标准。
- **布局与栅格**：间距体系、断点、容器宽度。
- **动效与反馈**：时长、缓动、状态变化规则。

### 1.2 设计令牌（Design Tokens）
- 将基础设计语言抽象成可复用变量（如 `color.primary`, `radius.md`, `motion.fast`）。
- 建议按层级组织：
  - **基础令牌**：原子值（#RRGGBB、px、ms）。
  - **语义令牌**：用途与场景（primary/surface/error）。
  - **组件别名**：组件级 alias（button.bg, card.elevation）。

### 1.3 组件库（Components）
- 按“**基础 → 组合 → 复杂**”递进：
  - **基础组件**：按钮、输入框、卡片、进度条。
  - **组合组件**：表单、导航、列表。
  - **复杂组件**：数据表、流程编辑、富交互页面容器。
- 每个组件都包含：
  - 视觉规范（尺寸、状态、变体）
  - 行为规范（键盘交互、可达性）
  - API 设计（Props/Slots）

### 1.4 交互与模式（Patterns）
- 通用交互模式：
  - 反馈（toast/snackbar）
  - 操作确认（dialog/bottom sheet）
  - 加载与占位（skeleton/progress）
- 明确场景范式（如“长任务+可取消” → 进度条+中断交互）。

### 1.5 文档与治理（Documentation & Governance）
- 统一规范：
  - 设计规范文档（设计师）
  - 组件 API 文档（开发者）
  - 交互行为规范（产品/体验）
- 制度化流程：
  - 设计审查、组件准入、变更记录（changelog）

---

## 2. 推荐的工程化结构

建议采用多包/单包形式（根据团队规模调整）：

```
/packages
  /tokens       # 设计令牌（可输出为 css/json/ts）
  /styles       # 全局样式（基础排版、重置、主题）
  /components   # UI 组件库
  /patterns     # 高层交互与模式
  /docs         # 设计/开发文档站点
```

### 技术选型建议
- **Tokens**：Style Dictionary / Token Studio
- **组件库**：React/Vue + Storybook
- **文档站点**：Storybook Docs / Docusaurus / Next.js
- **自动化**：CI/CD + 视觉回归测试（Chromatic/Playwright）

---

## 3. 组件与交互设计的关键要点

### 3.1 组件一致性
- 组件所有状态必须明确：default / hover / active / focus / disabled / loading。
- 使用 tokens 驱动尺寸和颜色，避免硬编码。
- 组件 API 要尽量“组合优先”（slots/children）而非写死。

### 3.2 交互一致性
- 交互应该可预测：同类操作保持一致的反馈与动效。
- 键盘与屏幕阅读器支持是“默认要求”。

### 3.3 设计—开发闭环
- Storybook 或 Docs 作为“设计与开发共用标准”。
- 把设计稿中的规则转化成 token 和代码约束。

---

## 4. 起步步骤（最小可行路径）

1. **定义核心 Foundations**
   - 颜色、排版、间距、圆角、阴影、动效。
2. **建立 Design Tokens**
   - 先覆盖核心颜色、排版、间距、圆角。
3. **搭建组件库框架**
   - 挑 5 个高频组件：按钮、输入框、卡片、进度条、对话框。
4. **建立文档与示例**
   - Storybook/Docs 展示组件与交互规范。
5. **逐步扩展与治理**
   - 每次新增组件，都补充文档、测试与设计规范。

---

## 5. 建议的下一步输出清单

- ✅ 设计令牌清单（JSON/Tokens Studio）
- ✅ 组件库 MVP（5~8 个核心组件）
- ✅ Storybook / Docs
- ✅ 交互模式说明（进度条/弹窗/反馈）
- ✅ 初步治理规则（组件准入、版本管理）

---

如需进一步细化（如 Progress 组件的状态/动效规范），可以继续拆解成“组件规范文档”与“交互行为规范”。
