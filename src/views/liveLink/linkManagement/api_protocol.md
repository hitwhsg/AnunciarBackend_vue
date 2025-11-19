# 活链链接管理接口协议数据结构

## 1. 新增活链链接接口

### 接口地址
POST /api/liveLink/add

### 请求参数
```json
{
  "name": "string",                 // 链接名称
  "linkType": "string",             // 链接类型 (1: 活链, 2: 返回拦截, 3: 多开)
  "targetUrl": "string",            // 目标链接（返回拦截类型）
  "targetRemark": "string",         // 目标链接备注（返回拦截类型）
  "fallbackUrl": "string",          // 兜底链接
  "fallbackRemark": "string",       // 兜底链接备注
  "repeatJump": "string",           // 日重复跳转开关 (0: 关闭, 1: 开启)
  "defaultThreshold": "number",     // 默认阈值
  "resetType": "string",            // 重置类型 (0: 不重置, 1: 每天重置)
  "status": "string",               // 链接状态 (1: 上架, 0: 下架)
  "accessStrategy": "string",       // 子链接访问策略 (1: 按列表随机, 2: 按列表循环, 3: 按排序优先级顺序)
  "subLinks": [                     // 子链接配置数组
    {
      "sort": "number",             // 排序
      "url": "string",              // 子链接地址
      "threshold": "number",        // 访问阈值
      "remark": "string",           // 子链接备注
      "todayPv": "number",          // 当日访问pv
      "todayUv": "number",          // 当日访问uv
      "historyPv": "number"         // 历史访问pv
    }
  ]
}
```

### 响应参数
```json
{
  "success": "boolean",             // 是否成功
  "message": "string",              // 响应消息
  "data": "object"                  // 返回数据（可选）
}
```

## 2. 更新活链链接接口

### 接口地址
POST /api/liveLink/update

### 请求参数
```json
{
  "id": "number",                   // 链接ID（必须）
  "name": "string",                 // 链接名称
  "linkType": "string",             // 链接类型 (1: 活链, 2: 返回拦截, 3: 多开)
  "targetUrl": "string",            // 目标链接（返回拦截类型）
  "targetRemark": "string",         // 目标链接备注（返回拦截类型）
  "fallbackUrl": "string",          // 兜底链接
  "fallbackRemark": "string",       // 兜底链接备注
  "repeatJump": "string",           // 日重复跳转开关 (0: 关闭, 1: 开启)
  "defaultThreshold": "number",     // 默认阈值
  "resetType": "string",            // 重置类型 (0: 不重置, 1: 每天重置)
  "status": "string",               // 链接状态 (1: 上架, 0: 下架)
  "accessStrategy": "string",       // 子链接访问策略 (1: 按列表随机, 2: 按列表循环, 3: 按排序优先级顺序)
  "subLinks": [                     // 子链接配置数组
    {
      "sort": "number",             // 排序
      "url": "string",              // 子链接地址
      "threshold": "number",        // 访问阈值
      "remark": "string",           // 子链接备注
      "todayPv": "number",          // 当日访问pv
      "todayUv": "number",          // 当日访问uv
      "historyPv": "number"         // 历史访问pv
    }
  ]
}
```

### 响应参数
```json
{
  "success": "boolean",             // 是否成功
  "message": "string",              // 响应消息
  "data": "object"                  // 返回数据（可选）
}
```

## 3. 删除活链链接接口

### 接口地址
POST /api/liveLink/delete

### 请求参数
```json
{
  "id": "number"                    // 链接ID（必须）
}
```

### 响应参数
```json
{
  "success": "boolean",             // 是否成功
  "message": "string",              // 响应消息
  "data": "object"                  // 返回数据（可选）
}
```

## 4. 查询活链链接列表接口

### 接口地址
GET /api/liveLink/list

### 请求参数
```json
{
  "name": "string",                 // 链接名称（可选，用于搜索）
  "url": "string",                  // 链接地址（可选，用于搜索）
  "status": "string",               // 状态（可选，用于搜索）
  "page": "number",                 // 页码
  "size": "number"                  // 每页大小
}
```

### 响应参数
```json
{
  "success": "boolean",             // 是否成功
  "message": "string",              // 响应消息
  "data": {
    "total": "number",              // 总记录数
    "list": [                       // 数据列表
      {
        "id": "number",             // 链接ID
        "encryptId": "string",      // 加密ID
        "name": "string",           // 链接名称
        "linkType": "string",       // 链接类型 (1: 活链, 2: 返回拦截, 3: 多开)
        "fixedUrl": "string",       // 固定链接
        "taobaoUrl": "string",      // 淘宝链接
        "threshold": "number",      // 访问阈值
        "historyCount": "number",   // 历史访问次数
        "fallbackUrl": "string",    // 兜底链接
        "status": "string",         // 状态 (1: 启用, 0: 禁用)
        "remark": "string"          // 备注
      }
    ]
  }
}
```