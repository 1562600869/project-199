# .flex-center 工具类使用文档

## 概述

`.flex-center` 是一个基于 CSS Flexbox 的轻量级工具类，用于快速实现子元素的**水平 + 垂直居中**。

---

## 1. 实现原理

核心 CSS 定义仅三行：

```css
.flex-center {
  display: flex;
  align-items: center;      /* 交叉轴（垂直）居中 */
  justify-content: center;  /* 主轴（水平）居中   */
}
```

| 属性 | 作用 | 说明 |
|------|------|------|
| `display: flex` | 启用 Flex 布局 | 容器变为 Flex 容器，子元素成为 Flex 项目 |
| `justify-content: center` | 主轴居中 | 默认主轴为水平方向，子元素水平居中 |
| `align-items: center` | 交叉轴居中 | 默认交叉轴为垂直方向，子元素垂直居中 |

在默认 `flex-direction: row` 下，**主轴 = 水平、交叉轴 = 垂直**，两个方向同时 `center` 即实现双轴居中。

---

## 2. 基本用法

```html
<div class="flex-center" style="height: 200px;">
  <div>我居中了</div>
</div>
```

只需在父容器上添加 `.flex-center` 类，即可让其所有直接子元素水平且垂直居中。

---

## 3. 多个子元素的排列与换行

### 3.1 默认行为（不换行）

默认 `flex-wrap: nowrap`，所有子元素排在一行。若总宽度超出容器，子元素会**溢出**。

```html
<div class="flex-center" style="height: 200px;">
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>
```

### 3.2 启用换行

添加 `.flex-center--wrap` 后子元素自动折行，每行独立居中：

```html
<div class="flex-center flex-center--wrap" style="height: 300px; max-width: 320px;">
  <div>1</div><div>2</div><div>3</div>
  <div>4</div><div>5</div><div>6</div>
</div>
```

如需统一间距，使用 `.flex-center--wrap-gap`（内置 `gap: 16px`）。

### 3.3 换行规则总结

| 属性 | 默认值 | 换行后效果 |
|------|--------|-----------|
| `flex-wrap` | `nowrap` | 设为 `wrap` 后按序折行，每行独立居中 |
| `align-content` | `stretch` | 配合 `align-items: center`，多行整体垂直居中 |
| `gap` | `0` | 通过 `gap` 属性控制行列间距 |

---

## 4. 修饰符变体

| 类名 | 附加效果 | 适用场景 |
|------|---------|---------|
| `.flex-center--wrap` | `flex-wrap: wrap` | 子元素数量多、需自动折行 |
| `.flex-center--wrap-gap` | `flex-wrap: wrap` + `gap: 16px` | 折行且需统一间距 |
| `.flex-center--column` | `flex-direction: column` | 垂直排列、水平居中 |

---

## 5. 列方向居中

添加 `.flex-center--column` 后主轴变为垂直方向：

```html
<div class="flex-center flex-center--column" style="height: 300px;">
  <div>A</div>
  <div>B</div>
  <div>C</div>
</div>
```

此时 `justify-content: center` 控制垂直居中，`align-items: center` 控制水平居中。

---

## 6. 完整 CSS

```css
.flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

.flex-center--wrap {
  flex-wrap: wrap;
}

.flex-center--wrap-gap {
  flex-wrap: wrap;
  gap: 16px;
}

.flex-center--column {
  flex-direction: column;
}
```

---

## 7. 注意事项

- 容器需要**明确高度**（`height`、`min-height` 或 `100vh`），垂直居中才有参照。
- 默认不换行，多子元素可能溢出，按需添加 `--wrap` 修饰符。
- `gap` 属性需现代浏览器支持（Chrome 84+、Firefox 63+、Safari 14.1+）。
- 该工具类可与任何其他布局类组合使用，只需确保父元素未覆盖相关属性。
