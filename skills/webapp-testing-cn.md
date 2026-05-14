---
name: webapp-testing-cn
description: 当你需要用 Playwright 对 Web 应用进行自动化测试时使用。适用场景：功能测试、回归测试、截图对比、表单验证、登录流程测试。触发词：测试、playwright、自动化测试、e2e、端到端测试、浏览器测试。
---

# Web 应用自动化测试

## 定位

写测试不是为了覆盖率数字，是让你改完代码敢直接上线。**用 Playwright 模拟真实用户操作，不是模拟理想路径。**

## 测试策略

按照风险分层，不是所有测试平等：

| 级别 | 测试类型 | 占比建议 |
|------|---------|---------|
| P0 | 核心流程（登录/支付/提交） | 必须覆盖 |
| P1 | 主要功能页面 | 每个页面至少 1 条 |
| P2 | 边界条件、错误处理 | 关键表单要有 |
| P3 | 样式/布局回归 | 核心页面截图对比 |

## Playwright 快速模板

```javascript
const { test, expect } = require('@playwright/test');

test.describe('登录流程', () => {
  test('正常登录', async ({ page }) => {
    await page.goto('/login');
    await page.fill('[data-testid="phone"]', '13800138000');
    await page.fill('[data-testid="code"]', '123456');
    await page.click('[data-testid="submit"]');
    await expect(page).toHaveURL('/dashboard');
  });

  test('错误手机号', async ({ page }) => {
    await page.goto('/login');
    await page.fill('[data-testid="phone"]', '123');
    await page.click('[data-testid="submit"]');
    await expect(page.locator('.error-msg')).toBeVisible();
  });
});
```

## 中国化注意

- **微信登录流程**：无法自动化（需要扫码），用 mock 替代
- **验证码**：测试环境关验证码或用固定验证码
- **小程序**：用微信开发者工具的自动化接口，不是 Playwright
- **移动端**：用 `page.setViewportSize({ width: 375, height: 812 })` 模拟 iPhone

## 铁律

- 用 `data-testid` 定位元素，不用 CSS class（class 会随样式重构变化）
- 每个 test 独立运行，不依赖前一个 test 的状态
- 网络请求用 `page.route()` mock 外部依赖
- 截图对比做视觉回归前，先确保测试在 CI 里有相同的字体环境
