# `.flex-center` 工具类使用文档

一个用一行类名就能实现**水平 + 垂直双向居中**的 CSS 工具类。

---

## 目录

1. [快速开始](#快速开始)
2. [实现原理](#实现原理)
3. [多子元素与换行规则](#多子元素与换行规则)
4. [修饰类 API](#修饰类-api)
5. [常见注意事项](#常见注意事项)
6. [浏览器兼容性](#浏览器兼容性)

---

## 快速开始

引入样式文件后，给任意容器加上 `.flex-center`，其**直接子元素**即在水平与垂直方向同时居中。

```html
<link rel="stylesheet" href="./flex-center.css" />

<div class="flex-center" style="height: 160px;">
  <div>我被水平且垂直居中了</div>
</div>
```

> 提示：垂直居中需要容器**拥有可分配的高度**。如果容器高度恰好等于内容高度，看不出垂直居中的差别。

核心样式只有三行：

```css
.flex-center {
  display: flex;
  justify-content: center; /* 主轴居中 */
  align-items: center;     /* 交叉轴居中 */
}
```

---

## 实现原理

`.flex-center` 基于 **Flexbox（弹性盒）** 的两条对齐属性协同工作。理解它的关键，是分清 Flexbox 的两条轴。

### 主轴与交叉轴

在**默认方向** `flex-direction: row` 下：

| 轴 | 方向 | 控制属性 | 取值 |
| --- | --- | --- | --- |
| 主轴 (main axis) | 水平 → | `justify-content` | `center` |
| 交叉轴 (cross axis) | 垂直 ↓ | `align-items` | `center` |

- **`display: flex`**：将容器变为弹性容器，其直接子元素自动成为 *flex item*，沿主轴排列。
- **`justify-content: center`**：控制 flex item 在**主轴（水平）**上的分布。设为 `center` 时，所有子元素作为一个整体在水平方向居中，左右剩余空间均分。
- **`align-items: center`**：控制 flex item 在**交叉轴（垂直）**上的对齐。设为 `center` 时，每个子元素在垂直方向居中。

两者结合，子元素就被推到了容器的正中心。

### 一张图理解

```
┌──────────── 容器 (display:flex) ────────────┐
│                                              │
│   justify-content: center →（水平居中）       │
│                  ┌────────┐                  │
│   align-items:   │  child │  ↑（垂直居中）    │
│   center         └────────┘                  │
│                                              │
└──────────────────────────────────────────────┘
```

### 为什么不用 `margin: auto` 或 `position: absolute`？

| 方案 | 痛点 |
| --- | --- |
| `margin: 0 auto` | 只能水平居中块级元素，**无法垂直居中** |
| `position: absolute` + `transform: translate(-50%, -50%)` | 需要脱离文档流、设置定位上下文，**多子元素时排版困难** |
| **flex 居中（本工具类）** | 一行类名搞定双向居中，天然支持多子元素与换行 |

---

## 多子元素与换行规则

当容器内有**多个子元素**时，行为取决于是否允许换行。

### 默认：不换行（`flex-wrap: nowrap`）

Flexbox 的默认值是 `flex-wrap: nowrap`。这意味着：

- 所有子元素**强行挤在一行**，沿主轴（水平）排列，整体居中。
- 当一行装不下时，子元素会**被压缩**（宽度收缩），而**不会换行**；若已无法再压缩，则可能溢出容器。

```html
<div class="flex-center flex-center--gap" style="height:160px;">
  <div>A</div><div>B</div><div>C</div>
</div>
```

### 允许换行：`.flex-center--wrap`

加上 `.flex-center--wrap` 修饰类后启用换行：

```css
.flex-center--wrap {
  flex-wrap: wrap;       /* 一行装不下就换到下一行 */
  align-content: center; /* 让“多行整体”在垂直方向居中 */
}
```

此时需要特别区分 **`align-items`** 与 **`align-content`** 两个属性：

| 属性 | 作用对象 | 通俗理解 |
| --- | --- | --- |
| `align-items` | **每一行内部**的子元素 | 让同一行里高矮不同的元素在该行内垂直对齐 |
| `align-content` | **多行作为整体** | 当出现多行时，让这些行组成的"整块"在交叉轴上居中 |

> ⚠️ 这是最容易踩坑的地方：只写 `align-items: center` 而发生换行时，多行会从容器顶部开始堆叠，整体**并不**垂直居中。必须同时设置 `align-content: center`，才能让所有行作为一个整体在垂直方向居中——这正是 `.flex-center--wrap` 已替你处理好的。

### 换行行为小结

| 配置 | 一行放不下时 | 垂直方向表现 |
| --- | --- | --- |
| 仅 `.flex-center` | 子元素被压缩，不换行 | 单行垂直居中 |
| `.flex-center` + `.flex-center--wrap` | 换到下一行 | 多行作为整体垂直居中 |

---

## 修饰类 API

所有修饰类均需与基类 `.flex-center` **组合使用**。

| 类名 | 作用 |
| --- | --- |
| `.flex-center` | 基类：水平 + 垂直双向居中 |
| `.flex-center--wrap` | 允许子元素换行，并让多行整体垂直居中 |
| `.flex-center--gap` | 子元素之间增加 `1rem` 间距（行、列均生效） |
| `.flex-center--column` | 改为纵向排列（居中效果保持不变） |

组合示例：

```html
<!-- 多个子元素：横向、有间距、可换行、整体居中 -->
<div class="flex-center flex-center--gap flex-center--wrap" style="height:220px;">
  <div>1</div><div>2</div><div>3</div><div>4</div>
</div>

<!-- 纵向排列且双向居中 -->
<div class="flex-center flex-center--column flex-center--gap" style="height:220px;">
  <div>上</div><div>中</div><div>下</div>
</div>
```

---

## 常见注意事项

1. **居中的是“直接子元素”**：`.flex-center` 只对它的直接子元素生效，孙子元素不受影响。
2. **垂直居中依赖容器高度**：容器需要有比内容更大的高度（显式 `height`、`min-height`，或由父级 flex/grid 拉伸得到）才能看出垂直居中。
3. **换行务必加 `--wrap`**：默认不换行，子元素只会被压缩。需要换行时必须显式使用 `.flex-center--wrap`。
4. **`gap` 与旧浏览器**：Flexbox 的 `gap` 在很旧的浏览器中可能不被支持，必要时可用子元素的 `margin` 兜底。

---

## 浏览器兼容性

- Flexbox 与 `justify-content` / `align-items` / `align-content`：现代浏览器（Chrome、Firefox、Safari、Edge）均已**完整支持**。
- Flex 容器的 `gap` 属性：Chrome 84+ / Firefox 63+ / Safari 14.1+ 支持。如需兼容更早版本，请改用子元素 `margin`。

---

## 文件清单

| 文件 | 说明 |
| --- | --- |
| `flex-center.css` | 工具类样式（基类 + 修饰类，含详细注释） |
| `index.html` | 可直接在浏览器打开的交互演示 |
| `README.md` | 本使用文档 |

> 运行方式：直接用浏览器打开 `index.html` 即可，无需任何构建步骤或依赖安装。
