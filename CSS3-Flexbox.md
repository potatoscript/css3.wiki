## **What is Flexbox?** 🤔

**Flexbox** (Flexible Box Layout) is a CSS layout model that makes it easier to design flexible and responsive layouts. It works by distributing space within a container, even when the size of items is unknown or dynamic.

With Flexbox, you no longer need to use complicated float or positioning techniques. It provides an efficient way to align and distribute items within a container, both horizontally and vertically.

---

### **1. The Flexbox Container** 🧰

To start using Flexbox, you need a **flex container**. The container is created by setting the **`display`** property of an element to **`flex`** or **`inline-flex`**.

#### **Example: Creating a Flex Container** 📦

```css
.container {
    display: flex;
}
```

### **Explanation**:
- **`display: flex`**: This turns the `.container` element into a flex container, enabling Flexbox layout for its children (items inside the container).

---

### **2. Flex Direction** ➡️⬇️

The **`flex-direction`** property defines the direction in which the flex items are placed within the flex container. By default, items are arranged horizontally (row), but you can change that with different values.

#### **Values of `flex-direction`:**
- **`row`** (default): Items are placed horizontally (left to right).
- **`row-reverse`**: Items are placed horizontally in reverse order (right to left).
- **`column`**: Items are placed vertically (top to bottom).
- **`column-reverse`**: Items are placed vertically in reverse order (bottom to top).

#### **Example: Using `flex-direction`** 📐

```css
.container {
    display: flex;
    flex-direction: column;
}
```

### **Explanation**:
- **`flex-direction: column`**: This arranges the items vertically (top to bottom) inside the container.

---

### **3. Justify Content** 🎯

The **`justify-content`** property defines how the flex items are aligned along the main axis (horizontally, by default). It allows you to distribute the space between the items within the container.

#### **Values of `justify-content`:**
- **`flex-start`** (default): Items are aligned to the start of the container (left side).
- **`flex-end`**: Items are aligned to the end of the container (right side).
- **`center`**: Items are centered within the container.
- **`space-between`**: Items are evenly spaced with the first item at the start and the last item at the end.
- **`space-around`**: Items are evenly spaced with equal space around them.
- **`space-evenly`**: Items are evenly spaced with equal space between and around them.

#### **Example: Using `justify-content`** 🧭

```css
.container {
    display: flex;
    justify-content: space-between;
}
```

### **Explanation**:
- **`justify-content: space-between`**: This ensures that the flex items are spaced out evenly, with the first item at the start and the last item at the end.

---

### **4. Align Items** 🎯

The **`align-items`** property controls the alignment of the flex items along the **cross axis** (vertical axis by default). It’s useful for positioning items within a flex container.

#### **Values of `align-items`:**
- **`stretch`** (default): Items stretch to fill the container.
- **`flex-start`**: Items are aligned at the start of the container (top).
- **`flex-end`**: Items are aligned at the end of the container (bottom).
- **`center`**: Items are centered vertically within the container.
- **`baseline`**: Items are aligned to their baseline (text line).

#### **Example: Using `align-items`** 🎯

```css
.container {
    display: flex;
    align-items: center;
}
```

### **Explanation**:
- **`align-items: center`**: This centers the items vertically within the container.

---

### **5. Align Self** ✨

The **`align-self`** property allows you to override the `align-items` value for individual flex items. It controls the alignment of a single item along the cross axis.

#### **Values of `align-self`**:
- **`auto`** (default): Inherits the value from `align-items`.
- **`flex-start`**: Aligns the item to the start (top).
- **`flex-end`**: Aligns the item to the end (bottom).
- **`center`**: Centers the item vertically.
- **`baseline`**: Aligns the item to its baseline.
- **`stretch`**: Stretches the item to fill the container.

#### **Example: Using `align-self`** 👤

```css
.item {
    align-self: flex-end;
}
```

### **Explanation**:
- **`align-self: flex-end`**: This overrides the `align-items` setting for this specific item and aligns it to the bottom of the container.

---

### **6. Flex Wrap** 🔄

By default, flex items will stay on one line, even if they overflow the container. The **`flex-wrap`** property allows items to wrap onto new lines if needed.

#### **Values of `flex-wrap`:**
- **`nowrap`** (default): Flex items do not wrap; they stay in a single line.
- **`wrap`**: Flex items wrap onto new lines when necessary.
- **`wrap-reverse`**: Flex items wrap in the reverse direction.

#### **Example: Using `flex-wrap`** 🔁

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

### **Explanation**:
- **`flex-wrap: wrap`**: This allows the items to wrap onto new lines if they don't fit in a single row.

---

### **7. Flex Grow, Flex Shrink, and Flex Basis** ➕➖📏

These properties control the flexibility of individual flex items. Together, they define how items should grow, shrink, or take up space in the container.

- **`flex-grow`**: Defines how much an item should grow relative to other items.
- **`flex-shrink`**: Defines how much an item should shrink relative to other items when the container is too small.
- **`flex-basis`**: Defines the initial size of an item before any remaining space is distributed.

#### **Example: Using `flex-grow`, `flex-shrink`, and `flex-basis`** 📦

```css
.item {
    flex-grow: 1;
    flex-shrink: 1;
    flex-basis: 100px;
}
```

### **Explanation**:
- **`flex-grow: 1`**: This means the item can grow to take up any available space.
- **`flex-shrink: 1`**: This means the item can shrink when the container is too small.
- **`flex-basis: 100px`**: This sets the item’s initial size to **100px** before distributing any remaining space.

---

### **8. The `flex` Shorthand Property** 📏

Instead of writing separate properties for **`flex-grow`**, **`flex-shrink`**, and **`flex-basis`**, you can use the **`flex`** shorthand property.

#### **Example: Using the `flex` Shorthand** ⚡

```css
.item {
    flex: 1 1 100px;
}
```

### **Explanation**:
- **`flex: 1 1 100px`** is equivalent to **`flex-grow: 1`**, **`flex-shrink: 1`**, and **`flex-basis: 100px`**.
- The first value is **`flex-grow`**, the second is **`flex-shrink`**, and the third is **`flex-basis`**.

---

### **9. Flexbox Summary** 📝

You’ve made it through the basics of **CSS3 Flexbox**! Here’s a quick summary of what you’ve learned:

1. **Flexbox Container**: Start with `display: flex` to create a flex container.
2. **Flex Direction**: Control whether items are arranged in rows or columns.
3. **Justify Content**: Distribute space between items along the main axis.
4. **Align Items**: Align items vertically along the cross axis.
5. **Align Self**: Override `align-items` for individual items.
6. **Flex Wrap**: Allow items to wrap onto new lines.
7. **Flex Grow, Shrink, and Basis**: Control how items grow, shrink, and take up space.
8. **Flex Shorthand**: Use the `flex` shorthand to combine properties.

