# 设计文档

## 概述

本设计文档描述了如何优化魔域BOSS刷新提示工具的卡片显示和倒计时格式。主要改进包括简化移动端卡片布局和将倒计时从纯秒数格式改为更直观的"分钟秒"格式。

## 架构

### 现有架构分析

当前系统使用以下组件：
- `TableRenderer` 对象：负责渲染表格和卡片视图
- CSS媒体查询：在移动端显示卡片，桌面端显示表格
- 实时更新机制：通过定时器更新倒计时显示

### 改进架构

保持现有架构不变，主要在以下方面进行优化：
1. 扩展 `TableRenderer` 对象，添加时间格式化功能
2. 简化卡片HTML结构和CSS样式
3. 统一表格和卡片的时间显示格式

## 组件和接口

### 1. 时间格式化组件

#### 新增方法：`formatRemainingTime(seconds)`

```javascript
// 在 TableRenderer 对象中添加
formatRemainingTime(seconds) {
    if (seconds <= 0) return '0秒';
    
    const minutes = Math.floor(seconds / 60);
    const remainingSeconds = seconds % 60;
    
    if (minutes > 0) {
        return `${minutes}分${remainingSeconds}秒`;
    } else {
        return `${remainingSeconds}秒`;
    }
}
```

### 2. 简化卡片组件

#### 当前卡片结构问题
- 显示过多详细信息（死亡时间、复活时间）
- 卡片高度过高，影响浏览效率
- 信息层级不够清晰

#### 优化后的卡片结构
```html
<div class="boss-card ${statusClass}" data-record-id="${record.id}" data-revive-time="${record.reviveTime}">
    <div class="card-header">
        <div class="card-title">${record.map} - ${record.level}级 - ${record.quality}</div>
        <div class="card-status ${statusClass}">${statusText}</div>
    </div>
    <div class="card-body">
        ${remainingTimeDisplay}
    </div>
    <div class="card-actions">
        ${actionButtons}
    </div>
</div>
```

### 3. 表格组件更新

#### 列标题更新
- 将"剩余秒数"列标题改为"剩余时间"
- 保持列的排序功能基于实际秒数

#### 显示格式统一
- 表格和卡片都使用相同的时间格式化函数

## 数据模型

### 时间数据处理

现有的时间计算逻辑保持不变：
- `calculateRemainingSeconds()` 方法继续返回秒数
- 新的 `formatRemainingTime()` 方法负责格式化显示

### 数据流

```
原始时间数据 → calculateRemainingSeconds() → 秒数 → formatRemainingTime() → 显示格式
```

## 错误处理

### 时间格式化错误处理

```javascript
formatRemainingTime(seconds) {
    try {
        if (typeof seconds !== 'number' || isNaN(seconds)) {
            return '0秒';
        }
        
        if (seconds <= 0) return '0秒';
        
        const minutes = Math.floor(seconds / 60);
        const remainingSeconds = seconds % 60;
        
        if (minutes > 0) {
            return `${minutes}分${remainingSeconds}秒`;
        } else {
            return `${remainingSeconds}秒`;
        }
    } catch (error) {
        console.error('时间格式化错误:', error);
        return '0秒';
    }
}
```

### 卡片渲染错误处理

- 如果必要数据缺失，显示默认值
- 确保卡片结构完整性，避免布局破坏

## 测试策略

### 单元测试

1. **时间格式化测试**
   - 测试各种秒数输入（0, 30, 60, 90, 3600等）
   - 测试边界条件和异常输入
   - 验证输出格式正确性

2. **卡片渲染测试**
   - 测试简化后的卡片HTML结构
   - 验证不同状态下的卡片显示
   - 测试响应式布局

### 集成测试

1. **实时更新测试**
   - 验证倒计时实时更新功能
   - 测试格式化时间的动态变化
   - 确保高亮效果正常工作

2. **跨设备测试**
   - 测试移动端卡片显示
   - 测试桌面端表格显示
   - 验证响应式切换

### 用户体验测试

1. **可读性测试**
   - 验证新时间格式的可读性
   - 测试简化卡片的信息获取效率

2. **性能测试**
   - 确保格式化函数不影响性能
   - 测试大量数据下的渲染速度

## 实现注意事项

### CSS样式调整

1. **卡片高度优化**
   - 减少内边距和外边距
   - 移除不必要的信息行

2. **时间显示样式**
   - 保持现有的高亮和闪烁效果
   - 确保新格式在各种状态下都清晰可见

### JavaScript更新

1. **向后兼容性**
   - 保持现有API不变
   - 新功能作为扩展添加

2. **性能优化**
   - 避免重复计算
   - 缓存格式化结果（如果需要）

### 渐进式改进

1. **阶段性实施**
   - 先实现时间格式化功能
   - 再优化卡片布局
   - 最后进行样式微调

2. **回滚计划**
   - 保留原有代码作为备份
   - 提供配置选项切换新旧格式（如果需要）