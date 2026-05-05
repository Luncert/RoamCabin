# 微信小程序开发规范与技巧

> 基于 SmallMarket 项目实践总结，适用于该仓库所有小程序开发工作。

---

## 目录结构约定

```
miniprogram/
├── app.ts                   # App 主体，全局状态（merchantId）
├── app.json                 # 应用配置、页面列表、tabBar
├── app.less                 # 全局 CSS 变量和主题色
├── pages/                   # 页面（每页 .ts + .json + .wxml + .less）
│   └── functions.ts         # 全局页面工具函数（如 tryToAuth）
├── components/              # 可复用组件
├── custom-tab-bar/          # 自定义底部标签栏
├── services/                # 业务逻辑层（API 调用封装）
│   ├── consts.ts            # 常量（BaseURL、StorageKeys 等）
│   ├── pageutil.ts          # 分页工具
│   └── types/               # TypeScript 接口定义（*.d.ts）
└── utils/                   # 通用工具函数
```

---

## 页面开发规范

### 使用 StandardPage 包装器

所有页面必须使用 `StandardPage()` 而非原生 `Page()`。它自动注入以下能力：

- `navbarHeight` / `contentHeight` —— 安全区域高度（适配刘海屏）
- `isLoading` —— 加载状态
- `modalMessage` / `disableModalCancel` —— 通用模态框
- 方法：`setLoading(bool)`、`showModal(msg, noCancel?)`、`hideModal()`

```typescript
import StandardPage from '../../utils/StandardPage';

StandardPage({
  data: {
    products: [] as ProductResponse[],
  },
  onShow() {
    this.loadProducts();  // 数据加载放在 onShow，保证每次显示都刷新
  },
  async loadProducts() {
    this.setLoading(true);
    try {
      const result = await getProducts(/* ... */);
      this.setData({ products: result.content });
    } catch (e) {
      this.showModal('加载失败，请重试');
    } finally {
      this.setLoading(false);
    }
  }
});
```

### 生命周期约定

| 生命周期 | 用途 |
|----------|------|
| `onLoad` | 读取页面参数（query），初始化本地变量 |
| `onShow` | **加载/刷新数据**（每次显示都执行） |
| `onReady` | 页面渲染完成后的 DOM 操作 |
| `onReachBottom` | 上拉加载更多（追加分页数据） |
| `onPullDownRefresh` | 下拉刷新（重置并重新加载） |

### 页面配置文件

每个页面的 `.json` 声明所需组件：

```json
{
  "usingComponents": {
    "navigation-bar": "/components/navigation-bar/navigation-bar",
    "modal": "/components/modal/modal",
    "loading": "/components/loading/loading"
  }
}
```

---

## TypeScript 规范

### 严格模式

`tsconfig.json` 启用了以下严格检查，不允许绕过：

- `strict` / `strictNullChecks` / `noImplicitAny`
- `noUnusedLocals` / `noUnusedParameters` / `noImplicitReturns`

### 类型定义位置

| 文件 | 内容 |
|------|------|
| `services/types/user.d.ts` | 用户、认证相关接口 |
| `services/types/product.d.ts` | 商品、分类、SKU 接口 |
| `services/types/order.d.ts` | 订单、购物车接口 |
| `services/types/groupbuy.d.ts` | 团购接口 |
| `services/types/resource.d.ts` | 文件资源接口 |

### 分页类型

```typescript
interface Page<T> {
  content: T[];
  totalElement: number;
  number: number;   // 当前页（从 0 开始）
  size: number;
  last: boolean;
  first: boolean;
}
```

---

## API 调用规范

### HTTP 请求封装

统一使用 `utils/request.ts` 中的 `request()` 函数：

```typescript
import request from '../../utils/request';

// 基本用法
const data = await request<ProductResponse>('GET', {
  url: `${BASE_URL}/products/${id}`,
});

// 跳过认证（登录/注册接口）
const token = await request<TokenResponse>('POST', {
  url: `${BASE_URL}/auth/login`,
  data: { code },
  skipAuth: true,
});

// 401 时自动跳转用户页
const orders = await request<Page<Order>>('GET', {
  url: `${BASE_URL}/orders`,
  jumpToUserPageIfUnAuth: true,
});
```

**自动 Token 刷新机制：**
1. 请求返回 401 → 尝试用 RefreshToken 换取新 AccessToken
2. 刷新成功 → 用新 Token 重试原请求
3. 刷新失败 → 清除所有认证信息，抛出 `UnauthorizedError`

### GraphQL 请求

```typescript
import { graphqlRequest } from '../../utils/request';

const result = await graphqlRequest<{ products: Page<ProductResponse> }>(
  `${BASE_URL}/graphql`,
  `query GetProducts($page: Int, $size: Int) {
    products(page: $page, size: $size) {
      content { id name price }
      totalElement last
    }
  }`,
  { page: 0, size: 20 }
);
return result.products;
```

### 错误处理

```typescript
import { ServiceError, UnauthorizedError } from '../../utils/errors';

try {
  await callApi();
} catch (e) {
  if (e instanceof UnauthorizedError) {
    // Token 失效，跳转登录
    wx.navigateTo({ url: '/pages/user/index' });
  } else if (e instanceof ServiceError) {
    this.showModal(e.message);
  } else {
    this.showModal('网络异常，请重试');
  }
}
```

---

## 状态管理

### 三层状态

| 层级 | 机制 | 用途 |
|------|------|------|
| 页面级 | `this.data` + `this.setData()` | 当前页面的 UI 状态 |
| 全局 | `getApp().globalData` | 跨页面共享（如 merchantId） |
| 持久化 | `wx.setStorageSync()` | 需要跨会话保留的数据 |

### Storage Key 规范

所有 Storage 键名统一定义在 `services/consts.ts` 的 `StorageKeys` 对象：

| Key | 内容 |
|-----|------|
| `AccessToken` | JWT Bearer Token |
| `RefreshToken` | 刷新令牌 |
| `UserInfo` | 用户 ID |
| `UserProfile` | `{ name, avatarUrl }` |
| `Cookies` | HTTP Cookie |
| `SearchHistory` | 搜索历史数组 |

### 全局状态访问

```typescript
// 写入（在 app.ts 的 onLaunch 中）
const app = getApp<IAppOption>();
app.globalData.merchantId = options.query?.merchantId ?? '';

// 读取（在任意页面）
const { merchantId } = getApp<IAppOption>().globalData;
```

---

## 路由导航

```typescript
// 普通跳转（可返回）
wx.navigateTo({ url: '/pages/product/details?id=123' });

// 切换 Tab（不可返回）
wx.switchTab({ url: '/pages/product/index' });

// 替换当前页（不可返回）
wx.redirectTo({ url: '/pages/entry/entry' });

// 返回上一页
wx.navigateBack({ delta: 1 });

// 参数传递与接收
wx.navigateTo({ url: `/pages/search/result?keyword=${encodeURIComponent(kw)}` });

onLoad(options: { keyword: string }) {
  const keyword = decodeURIComponent(options.keyword);
}
```

---

## 样式规范

### CSS 变量体系

所有样式变量定义在 `app.less`，全局可用：

```less
// 颜色
--primary: rgb(251, 182, 122);        // 主色（橙）
--primary-deep: rgb(255, 150, 58);    // 深主色
--success: rgb(93, 237, 93);
--red: rgb(233, 42, 42);
--secondary-text: rgb(182, 182, 182);

// 间距
--padding: 20rpx;
--padding-lg: 30rpx;

// 圆角
--border-radius: 20rpx;
--border-radius-small: 12rpx;

// 层级
--navigation-z-index: 7000;
--popup-z-index: 5000;

// 安全区域
--tabbar-height: 96rpx;
--padding-actionbar: calc(var(--tabbar-height) + env(safe-area-inset-bottom));
```

### 单位使用规则

| 单位 | 使用场景 |
|------|----------|
| `rpx` | 所有布局尺寸（750rpx = 100vw） |
| `px` | 固定物理像素（如 1px 分隔线） |
| `vw/vh` | 全屏容器尺寸 |
| `%` | 相对父容器 |

### LESS 嵌套规范

```less
.container {
  display: flex;
  flex-direction: column;
  height: 100vh;

  .header {
    padding: var(--padding);
    background: var(--primary);

    .title {
      font-size: 32rpx;
      font-weight: bold;
    }
  }

  .content {
    flex: 1;
    overflow-y: auto;
    padding: 0 var(--padding);
  }
}
```

### 导航栏适配

所有页面使用自定义导航栏（`navigationStyle: "custom"`），必须用 `navigation-bar` 组件：

```xml
<navigation-bar title="页面标题" />
<view style="padding-top: {{navbarHeight}}px;">
  <!-- 页面内容 -->
</view>
```

---

## 工具函数使用

### Check 容器（处理可空值）

```typescript
import { checkAuth } from '../../services/user-service';

// 获取值或 undefined
const user = checkAuth().getNullable();
if (!user) { /* 未登录 */ return; }

// 链式 map
const merchantId = checkAuth()
  .map(u => u.merchantId)
  .orElse('');

// 有值才执行
checkAuth().ifPresent(user => {
  console.log('已登录用户:', user.id);
});
```

### 分页工具

```typescript
import { emptyPage, nextPageOf } from '../../services/pageutil';

// 初始状态
data: { products: emptyPage<ProductResponse>() }

// 加载更多
async loadMore() {
  if (this.data.products.last) return;  // 已到最后一页
  const next = await getProducts(nextPageOf(this.data.products));
  this.setData({
    products: {
      ...next,
      content: [...this.data.products.content, ...next.content]  // 追加
    }
  });
}
```

### 文件上传（FormData）

```typescript
import FormData from '../../utils/FormData';

const formData = new FormData();
formData.append('name', productName);
formData.append('meta', JSON.stringify(metadata));
formData.appendFile('image', filePath, 'image.jpg');

const payload = formData.getData();
await request('POST', {
  url: `${BASE_URL}/upload`,
  header: { 'content-type': payload.contentType },
  data: payload.buffer,
});
```

### 时间格式化

```typescript
import { formatReadableDate } from '../../utils/time';

formatReadableDate(new Date(), { displayTime: true });
// => "今天 14:30" 或 "3月28日 14:30"（跨年时显示年份）
```

---

## 组件开发规范

### 组件属性和事件

```typescript
// component.ts
Component({
  properties: {
    product: { type: Object as any, value: null as ProductResponse | null },
    disabled: { type: Boolean, value: false },
  },
  methods: {
    onTap() {
      // 向父组件传递事件
      this.triggerEvent('select', { product: this.data.product });
    }
  }
});
```

```xml
<!-- 父页面使用 -->
<product-list-item
  product="{{item}}"
  disabled="{{isLoading}}"
  bind:select="onProductSelect"
/>
```

### 自定义导航栏适配

页面需要预留导航栏高度，通过 `StandardPage` 注入的 `navbarHeight` 实现：

```xml
<navigation-bar title="商品列表" />
<scroll-view
  scroll-y
  style="height: {{contentHeight}}px;"
>
  <!-- 滚动内容 -->
</scroll-view>
```

---

## 认证流程

### 微信登录

```typescript
// 1. 获取微信 code
wx.login({
  success: async ({ code }) => {
    // 2. 发送 code 到后端，换取 JWT
    const tokens = await signInWithCode(code);
    // 3. 存储 Token
    wx.setStorageSync(StorageKeys.AccessToken, tokens.accessToken);
    wx.setStorageSync(StorageKeys.RefreshToken, tokens.refreshToken);
  }
});
```

### Token 格式

后端返回的 Token 使用双层 Base64 编码：

```
Bearer Base64(JSON{ "id": "<userId>", "payload": "<jwtString>" })
```

请求时直接将完整字符串放入 `Authorization` 头，无需额外处理。

---

## 常见问题与技巧

### 安全区域适配

```typescript
// 获取导航栏和内容高度
import { getPagePadding } from '../../utils/util';
const [navbarHeight, contentHeight] = getPagePadding();
// StandardPage 会自动调用此函数并注入到 data 中
```

### tabBar 角标（购物车数量）

```typescript
// 在 custom-tab-bar 组件中更新
wx.setTabBarBadge({ index: 1, text: String(count) });
wx.removeTabBarBadge({ index: 1 });  // 清除角标
```

### 搜索防抖

```typescript
let searchTimer: ReturnType<typeof setTimeout>;

onSearchInput(e: { detail: { value: string } }) {
  clearTimeout(searchTimer);
  searchTimer = setTimeout(() => {
    this.doSearch(e.detail.value);
  }, 300);
}
```

### 页面参数编解码

URL 参数中的特殊字符必须编码，防止解析错误：

```typescript
// 传参时
wx.navigateTo({ url: `/pages/result?q=${encodeURIComponent(keyword)}` });

// 接收时
onLoad(options: any) {
  const keyword = decodeURIComponent(options.q ?? '');
}
```
