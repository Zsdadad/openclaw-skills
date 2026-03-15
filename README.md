# OpenClaw Skills Collection

OpenClaw 技能集合，包含实用的 AI Agent 技能。

## Skills

### 📝 official-writing
**公文写作技能**

中国党政机关公文格式国家标准 (GB/T 9704-2012) 全面指南。

**功能**：
- 页面设置（页边距、行距）
- 字体字号规范
- 标题层级格式
- 各类公文模板（通知、报告、讲话稿等）

**适用场景**：
- 党政公文撰写
- 新闻稿写作
- 工作汇报材料
- 领导讲话稿

**安装**：
```bash
npx clawhub install official-writing
```

[查看详情](./official-writing/SKILL.md)

---

### 📊 diagram-tools
**图表工具技能**

强大的图表生成工具集，支持多种图表格式。

**功能**：
- Mermaid 图表（流程图、思维导图、时序图等）
- Graphviz 图表
- 数据可视化

**支持的图表类型**：
- Flowchart 流程图
- Mindmap 思维导图
- Sequence 时序图
- Class 类图
- State 状态图
- ER 图
- Gantt 甘特图
- Pie 饼图

**安装**：
```bash
npx clawhub install diagram-tools
```

[查看详情](./diagram-tools/SKILL.md)

---

## 安装使用

### 安装技能
```bash
# 从 ClawHub 安装
npx clawhub install official-writing
npx clawhub install diagram-tools

# 或从本地安装
npx clawhub install ./official-writing
npx clawhub install ./diagram-tools
```

### 使用方法

1. **公文写作**：参考 `official-writing/SKILL.md` 中的格式规范
2. **图表生成**：使用 Mermaid 语法或 Graphviz

## 文件说明

| 文件 | 说明 |
|------|------|
| `*.skill` | 技能安装包，可直接分发 |
| `SKILL.md` | 技能说明文档 |
| `README.md` | 集合说明 |

## 更多技能

更多技能请访问：https://clawhub.io

---

## License

MIT
