# 日记模板参考

## 日记路径规则
```
基础功能/日记/{year}/{MM}/{yyyy-MM-dd}.md
```
示例: `基础功能/日记/2026/03/2026-03-30.md`

## 日记模板结构
```markdown
---
tags: #日记
创建日期：HH:MM
[[基础功能/月记/{year}/{yyyy}_MM]]
---

# 每日任务
- [ ] 任务项

<!-- easy-tracker-memory:habits:start -->
- [ ] 习惯项（起始日期）
<!-- easy-tracker-memory:habits:end -->

```easy-tracker-memory-today-overview
```
```easy-tracker-memory-year-calendar-heatmap
```
```easy-tracker-memory-buttons
  稍微做了一点 | 1
  顺利完成 | 2
  额外完成 | 3
```
```

## 模板区域说明

| 区域 | 标识 | 说明 |
|------|------|------|
| frontmatter | `---` 之间 | 标签和元数据 |
| 月记链接 | `[[基础功能/月记/...]]` | 固定模板内容，总结时排除 |
| 任务区 | `# 每日任务` 下方 | `- [ ]` / `- [x]` 格式的任务列表 |
| 习惯追踪 | `<!-- easy-tracker-memory:habits:start/end -->` 之间 | 习惯打卡数据 |
| 自由文本 | 任务区之外的非模板内容 | 想法、笔记、感想等 |
