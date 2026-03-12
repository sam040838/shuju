# 抖音达人数据查询系统 v1.0

## 系统简介

抖音达人数据查询系统，用于查询和分析抖音达人视频数据。

## 功能特性

### 筛选查询
- **达人昵称** - 模糊匹配查询
- **达人抖音号** - 模糊匹配查询
- **TOP看后搜词** - 模糊匹配查询
- 至少填写一个筛选条件
- 最多返回2000条数据

### 数据展示
- 19个数据字段展示
- 评分/曝光力/种草力等数值保留两位小数
- 看后搜索率以百分比显示
- 支持视频链接跳转

### 性能优化
- 游标分页（Cursor-based Pagination）
- COUNT结果缓存（10分钟）
- 查询结果缓存（5分钟）
- 数据库连接池优化

## 技术栈

- **前端**: Next.js 16 + React 19 + TypeScript + Tailwind CSS
- **UI组件**: shadcn/ui
- **数据库**: MySQL 8.0
- **数据库连接**: mysql2

## 部署说明

### 环境要求
- Node.js 18+
- MySQL 8.0+

### 数据库配置
数据库连接信息已硬编码在 `src/lib/db.ts` 中：
- Host: 14.103.101.21
- Port: 3306
- Database: yuxuanxingtu
- Table: 总表new_删除短直

### 性能优化建议
执行以下SQL创建索引可显著提升查询速度：

```sql
CREATE INDEX idx_视频发布时间 ON `总表new_删除短直`(视频发布时间 DESC);
CREATE INDEX idx_组件类型 ON `总表new_删除短直`(组件类型);
CREATE INDEX idx_达人抖音号 ON `总表new_删除短直`(达人抖音号);
CREATE INDEX idx_达人昵称 ON `总表new_删除短直`(达人昵称);
```

## API 接口

### GET /api/query

**参数：**
| 参数 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| 达人昵称 | string | 否* | 达人昵称，模糊匹配 |
| 达人抖音号 | string | 否* | 达人抖音号，模糊匹配 |
| top看后搜词 | string | 否* | TOP看后搜词，模糊匹配 |
| cursor | string | 否 | 分页游标（视频发布时间） |
| pageSize | number | 否 | 每页条数，默认20，最大100 |

*至少填写一个筛选条件

**响应：**
```json
{
  "success": true,
  "data": [...],
  "pagination": {
    "total": 398,
    "pageSize": 20,
    "hasMore": true,
    "nextCursor": "2026-01-02"
  }
}
```

## 版本历史

### v1.0 (2026-03-12)
- 初始版本发布
- 支持多条件筛选查询
- 实现游标分页
- 添加缓存优化
- 限制最多返回2000条数据
- 数值格式化显示优化

## 许可证

MIT License
