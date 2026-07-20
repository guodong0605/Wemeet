# 见字如面网站 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个只服务于两位固定用户的双人书信网站，支持双账号登录、共同记忆管理、书信往来、本地保存和桌面到手机的响应式体验。

**Architecture:** 采用纯前端静态站点方案，使用 `HTML + CSS + Vanilla JavaScript ES Modules` 组织页面、组件和状态逻辑。数据保存在浏览器 `localStorage` 中，逻辑层拆成默认数据、存储层、会话层、渲染层和交互层，确保页面样式与业务状态解耦。

**Tech Stack:** HTML5、CSS3、Vanilla JavaScript、Node.js 内置 `node:test`

---

## File Structure

- `package.json`：测试脚本与项目元信息
- `index.html`：应用挂载点、弹窗容器、基础结构
- `assets/css/tokens.css`：颜色、字体、间距与阴影 token
- `assets/css/base.css`：重置样式、排版、通用布局
- `assets/css/components.css`：导航、信封、记忆条目、按钮、弹窗
- `assets/css/responsive.css`：平板与手机断点
- `assets/js/data/default-data.js`：两位用户、初始记忆、初始书信
- `assets/js/lib/storage.js`：本地存储读写与首次初始化
- `assets/js/lib/session.js`：登录、退出、当前用户会话
- `assets/js/lib/renderers.js`：登录页、首页、全部记忆、书信页、弹窗 HTML 片段
- `assets/js/lib/actions.js`：事件绑定、表单提交、已读状态、弹窗开关
- `assets/js/app.js`：应用启动与路由切换
- `tests/storage.test.js`：存储层测试
- `tests/session.test.js`：会话层测试
- `tests/renderers.test.js`：关键视图渲染测试

### Task 1: Bootstrap Project And Storage Layer

**Files:**
- Create: `package.json`
- Create: `assets/js/data/default-data.js`
- Create: `assets/js/lib/storage.js`
- Test: `tests/storage.test.js`

- [ ] **Step 1: Write the failing test**

```js
// tests/storage.test.js
import test from 'node:test';
import assert from 'node:assert/strict';
import { createMemoryStorage } from '../assets/js/lib/storage.js';

test('storage bootstraps default users, memories and letters once', () => {
  const mockStorage = new Map();
  const localStorage = {
    getItem(key) {
      return mockStorage.has(key) ? mockStorage.get(key) : null;
    },
    setItem(key, value) {
      mockStorage.set(key, value);
    }
  };

  const storage = createMemoryStorage(localStorage);
  const firstState = storage.read();
  const secondState = storage.read();

  assert.equal(firstState.users.length, 2);
  assert.ok(firstState.memories.length >= 2);
  assert.ok(firstState.letters.length >= 2);
  assert.deepEqual(firstState, secondState);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test tests/storage.test.js`
Expected: FAIL with `Cannot find module '../assets/js/lib/storage.js'`

- [ ] **Step 3: Write minimal implementation**

```json
// package.json
{
  "name": "jian-zi-ru-mian",
  "private": true,
  "type": "module",
  "scripts": {
    "test": "node --test"
  }
}
```

```js
// assets/js/data/default-data.js
export const defaultState = {
  users: [
    { id: 'lin-cheng', name: '林澄', pin: '1024', accent: '#4F6345' },
    { id: 'zhou-yu', name: '周屿', pin: '2048', accent: '#965944' }
  ],
  memories: [
    {
      id: 'memory-1',
      type: 'photo',
      title: '下雨天的晚饭',
      content: '雨下得很慢，我们把热气腾腾的一碗面也记了下来。',
      date: '2026-07-01',
      place: '杭州',
      authorId: 'lin-cheng',
      mediaUrl: 'https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1200&q=80'
    },
    {
      id: 'memory-2',
      type: 'text',
      title: '今天的风',
      content: '今天的风很像去年夏天在江边散步的时候，轻轻地吹。',
      date: '2026-07-03',
      place: '上海',
      authorId: 'zhou-yu',
      mediaUrl: ''
    }
  ],
  letters: [
    {
      id: 'letter-1',
      fromId: 'zhou-yu',
      toId: 'lin-cheng',
      subject: '给你的一个晚上',
      content: '想把这个晚上写给你，因为有些话适合慢一点抵达。',
      date: '2026-07-05',
      readBy: []
    },
    {
      id: 'letter-2',
      fromId: 'lin-cheng',
      toId: 'zhou-yu',
      subject: '收好今天',
      content: '如果某一天忘了今天的光，就回来看看这封信。',
      date: '2026-07-08',
      readBy: ['zhou-yu']
    }
  ]
};
```

```js
// assets/js/lib/storage.js
import { defaultState } from '../data/default-data.js';

const STORAGE_KEY = 'jian-zi-ru-mian-state';

export function createMemoryStorage(localStorage) {
  return {
    read() {
      const existing = localStorage.getItem(STORAGE_KEY);
      if (existing) {
        return JSON.parse(existing);
      }

      localStorage.setItem(STORAGE_KEY, JSON.stringify(defaultState));
      return structuredClone(defaultState);
    },
    write(nextState) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(nextState));
      return nextState;
    }
  };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- --test tests/storage.test.js`
Expected: PASS with `ok 1 - storage bootstraps default users, memories and letters once`

- [ ] **Step 5: Commit**

```bash
git init
git add package.json assets/js/data/default-data.js assets/js/lib/storage.js tests/storage.test.js
git commit -m "feat: bootstrap project storage layer"
```

### Task 2: Add Session And Identity Logic

**Files:**
- Create: `assets/js/lib/session.js`
- Test: `tests/session.test.js`

- [ ] **Step 1: Write the failing test**

```js
// tests/session.test.js
import test from 'node:test';
import assert from 'node:assert/strict';
import { createSessionStore } from '../assets/js/lib/session.js';

test('session accepts valid pin and rejects invalid pin', () => {
  const users = [
    { id: 'lin-cheng', pin: '1024' },
    { id: 'zhou-yu', pin: '2048' }
  ];

  const session = createSessionStore();

  assert.equal(session.login(users, 'lin-cheng', '9999').ok, false);
  assert.equal(session.login(users, 'lin-cheng', '1024').ok, true);
  assert.equal(session.currentUserId(), 'lin-cheng');
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test tests/session.test.js`
Expected: FAIL with `Cannot find module '../assets/js/lib/session.js'`

- [ ] **Step 3: Write minimal implementation**

```js
// assets/js/lib/session.js
const SESSION_KEY = 'jian-zi-ru-mian-session';

export function createSessionStore(storage = globalThis.sessionStorage) {
  return {
    login(users, userId, pin) {
      const user = users.find((item) => item.id === userId);
      if (!user || user.pin !== pin) {
        return { ok: false, message: '四位密码不正确，请再试一次。' };
      }

      storage?.setItem?.(SESSION_KEY, userId);
      return { ok: true, userId };
    },
    logout() {
      storage?.removeItem?.(SESSION_KEY);
    },
    currentUserId() {
      return storage?.getItem?.(SESSION_KEY) ?? null;
    }
  };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- --test tests/session.test.js`
Expected: PASS with `ok 1 - session accepts valid pin and rejects invalid pin`

- [ ] **Step 5: Commit**

```bash
git add assets/js/lib/session.js tests/session.test.js
git commit -m "feat: add dual-account session logic"
```

### Task 3: Build App Shell, Tokens And Base Layout

**Files:**
- Create: `index.html`
- Create: `assets/css/tokens.css`
- Create: `assets/css/base.css`
- Create: `assets/css/components.css`
- Create: `assets/css/responsive.css`
- Create: `assets/js/app.js`

- [ ] **Step 1: Write the failing smoke test**

```js
// tests/renderers.test.js
import test from 'node:test';
import assert from 'node:assert/strict';
import { renderLoginView } from '../assets/js/lib/renderers.js';

test('login view contains heading and account options', () => {
  const html = renderLoginView([
    { id: 'lin-cheng', name: '林澄' },
    { id: 'zhou-yu', name: '周屿' }
  ]);

  assert.match(html, /有些话，适合慢一点抵达/);
  assert.match(html, /林澄/);
  assert.match(html, /周屿/);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test tests/renderers.test.js`
Expected: FAIL with `Cannot find module '../assets/js/lib/renderers.js'`

- [ ] **Step 3: Write minimal implementation and shell**

```html
<!-- index.html -->
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>见字如面</title>
    <link rel="stylesheet" href="./assets/css/tokens.css" />
    <link rel="stylesheet" href="./assets/css/base.css" />
    <link rel="stylesheet" href="./assets/css/components.css" />
    <link rel="stylesheet" href="./assets/css/responsive.css" />
  </head>
  <body>
    <div id="app"></div>
    <div id="modal-root"></div>
    <script type="module" src="./assets/js/app.js"></script>
  </body>
</html>
```

```css
/* assets/css/tokens.css */
:root {
  --paper: #f8f7f2;
  --paper-deep: #f0eee6;
  --ink: #1f211d;
  --muted: #686b62;
  --moss: #4f6345;
  --moss-deep: #394a34;
  --seal: #965944;
  --line: #d8d5ca;
  --serif: "Songti SC", STSong, SimSun, serif;
  --sans: "Microsoft YaHei", "PingFang SC", system-ui, sans-serif;
  --max-width: 1400px;
}
```

```css
/* assets/css/base.css */
* { box-sizing: border-box; }
html, body { margin: 0; background: var(--paper); color: var(--ink); }
body { font-family: var(--sans); }
h1, h2, h3 { font-family: var(--serif); font-weight: 500; }
.page-shell { width: min(var(--max-width), 90vw); margin: 0 auto; }
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
}
```

```css
/* assets/css/components.css */
.hero-login { min-height: 100vh; display: grid; grid-template-columns: 1.1fr 0.9fr; }
.brand-pane { background: var(--moss-deep); color: #fff; padding: 72px; display: grid; align-content: center; }
.login-pane { background: var(--paper); padding: 72px; display: grid; align-content: center; }
.account-option { border: 1px solid var(--line); padding: 16px; background: transparent; cursor: pointer; }
.primary-button { background: var(--moss); color: #fff; border: 0; padding: 14px 22px; }
```

```css
/* assets/css/responsive.css */
@media (max-width: 1024px) {
  .hero-login { grid-template-columns: 1fr; }
}

@media (max-width: 768px) {
  .brand-pane, .login-pane { padding: 28px 20px; }
}
```

```js
// assets/js/app.js
import { createMemoryStorage } from './lib/storage.js';
import { createSessionStore } from './lib/session.js';
import { renderLoginView } from './lib/renderers.js';

const storage = createMemoryStorage(window.localStorage);
const session = createSessionStore(window.sessionStorage);
const state = storage.read();

document.querySelector('#app').innerHTML = renderLoginView(
  state.users,
  session.currentUserId()
);
```

- [ ] **Step 4: Run test to verify it still fails only for missing renderer**

Run: `npm test -- --test tests/renderers.test.js`
Expected: FAIL with `Cannot find module '../assets/js/lib/renderers.js'`

- [ ] **Step 5: Commit**

```bash
git add index.html assets/css/tokens.css assets/css/base.css assets/css/components.css assets/css/responsive.css assets/js/app.js
git commit -m "feat: add app shell and visual tokens"
```

### Task 4: Render Login And Dashboard Views

**Files:**
- Create: `assets/js/lib/renderers.js`
- Modify: `assets/js/app.js`
- Test: `tests/renderers.test.js`

- [ ] **Step 1: Extend failing test for dashboard greeting**

```js
// tests/renderers.test.js
import test from 'node:test';
import assert from 'node:assert/strict';
import { renderLoginView, renderDashboardView } from '../assets/js/lib/renderers.js';

test('login view contains heading and account options', () => {
  const html = renderLoginView([
    { id: 'lin-cheng', name: '林澄' },
    { id: 'zhou-yu', name: '周屿' }
  ]);

  assert.match(html, /有些话，适合慢一点抵达/);
  assert.match(html, /林澄/);
  assert.match(html, /周屿/);
});

test('dashboard view shows title and unread envelope region', () => {
  const html = renderDashboardView({
    currentUser: { id: 'lin-cheng', name: '林澄' },
    unreadLetter: { subject: '给你的一个晚上', fromName: '周屿', date: '2026-07-05' },
    latestMemories: []
  });

  assert.match(html, /我们把日子，慢慢写成一本书/);
  assert.match(html, /拆开读信/);
  assert.match(html, /给你的一个晚上/);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test tests/renderers.test.js`
Expected: FAIL with `renderLoginView is not defined`

- [ ] **Step 3: Write minimal renderer implementation**

```js
// assets/js/lib/renderers.js
export function renderLoginView(users) {
  return `
    <main class="hero-login">
      <section class="brand-pane">
        <p>见字如面</p>
        <h1>有些话，适合慢一点抵达。</h1>
        <p>一个只属于两个人的共同记忆与书信空间。</p>
      </section>
      <section class="login-pane">
        <h2>选择身份</h2>
        <div class="account-grid">
          ${users.map((user) => `<button class="account-option" data-user-id="${user.id}">${user.name}</button>`).join('')}
        </div>
        <label for="pin-input">四位密码</label>
        <input id="pin-input" maxlength="4" inputmode="numeric" />
        <button class="primary-button" data-action="login">进入见字如面</button>
      </section>
    </main>
  `;
}

export function renderDashboardView({ currentUser, unreadLetter, latestMemories }) {
  return `
    <main class="page-shell">
      <section class="dashboard-hero">
        <div>
          <p>晚上好，${currentUser.name}</p>
          <h1>我们把日子，慢慢写成一本书。</h1>
          <button class="primary-button" data-action="open-memory-modal">记录此刻</button>
        </div>
        <div class="envelope-card">
          ${unreadLetter ? `
            <p>${unreadLetter.fromName} 写来一封信</p>
            <h2>${unreadLetter.subject}</h2>
            <p>${unreadLetter.date}</p>
            <button class="primary-button" data-action="open-letter">拆开读信</button>
          ` : '<p>今天没有未读书信，安静地收好这一页吧。</p>'}
        </div>
      </section>
      <section class="memory-list">
        ${latestMemories.map((memory) => `<article class="memory-row"><h3>${memory.title}</h3><p>${memory.content}</p></article>`).join('')}
      </section>
    </main>
  `;
}
```

```js
// assets/js/app.js
import { createMemoryStorage } from './lib/storage.js';
import { createSessionStore } from './lib/session.js';
import { renderLoginView, renderDashboardView } from './lib/renderers.js';

const storage = createMemoryStorage(window.localStorage);
const session = createSessionStore(window.sessionStorage);
const state = storage.read();
const currentUserId = session.currentUserId();
const currentUser = state.users.find((user) => user.id === currentUserId) ?? null;

function buildDashboardPayload() {
  const unreadLetter = state.letters.find((letter) => letter.toId === currentUser.id && !letter.readBy.includes(currentUser.id));
  return {
    currentUser,
    unreadLetter: unreadLetter ? {
      subject: unreadLetter.subject,
      fromName: state.users.find((user) => user.id === unreadLetter.fromId).name,
      date: unreadLetter.date
    } : null,
    latestMemories: state.memories.slice(0, 3)
  };
}

document.querySelector('#app').innerHTML = currentUser
  ? renderDashboardView(buildDashboardPayload())
  : renderLoginView(state.users);
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- --test tests/renderers.test.js`
Expected: PASS with `ok 1 - login view contains heading and account options` and `ok 2 - dashboard view shows title and unread envelope region`

- [ ] **Step 5: Commit**

```bash
git add assets/js/lib/renderers.js assets/js/app.js tests/renderers.test.js
git commit -m "feat: render login and dashboard views"
```

### Task 5: Implement Login Actions, Memory CRUD And Modal Flow

**Files:**
- Create: `assets/js/lib/actions.js`
- Modify: `assets/js/lib/renderers.js`
- Modify: `assets/js/app.js`
- Modify: `assets/js/lib/storage.js`

- [ ] **Step 1: Write the failing test for adding a memory**

```js
// tests/storage.test.js
test('storage appends new memory items to the top of the archive', () => {
  const mockStorage = new Map();
  const localStorage = {
    getItem(key) {
      return mockStorage.has(key) ? mockStorage.get(key) : null;
    },
    setItem(key, value) {
      mockStorage.set(key, value);
    }
  };

  const storage = createMemoryStorage(localStorage);
  const state = storage.read();

  const next = storage.addMemory({
    type: 'text',
    title: '新的标题',
    content: '新的内容',
    date: '2026-07-16',
    place: '苏州',
    authorId: 'lin-cheng',
    mediaUrl: ''
  });

  assert.equal(next.memories[0].title, '新的标题');
  assert.equal(next.memories.length, state.memories.length + 1);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test tests/storage.test.js`
Expected: FAIL with `storage.addMemory is not a function`

- [ ] **Step 3: Write minimal implementation**

```js
// assets/js/lib/storage.js
import { defaultState } from '../data/default-data.js';

const STORAGE_KEY = 'jian-zi-ru-mian-state';

export function createMemoryStorage(localStorage) {
  function read() {
    const existing = localStorage.getItem(STORAGE_KEY);
    if (existing) {
      return JSON.parse(existing);
    }
    localStorage.setItem(STORAGE_KEY, JSON.stringify(defaultState));
    return structuredClone(defaultState);
  }

  function write(nextState) {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(nextState));
    return nextState;
  }

  return {
    read,
    write,
    addMemory(memory) {
      const current = read();
      const nextState = {
        ...current,
        memories: [{ id: `memory-${Date.now()}`, ...memory }, ...current.memories]
      };
      return write(nextState);
    },
    addLetter(letter) {
      const current = read();
      const nextState = {
        ...current,
        letters: [{ id: `letter-${Date.now()}`, readBy: [], ...letter }, ...current.letters]
      };
      return write(nextState);
    },
    markLetterRead(letterId, userId) {
      const current = read();
      const nextState = {
        ...current,
        letters: current.letters.map((letter) =>
          letter.id === letterId && !letter.readBy.includes(userId)
            ? { ...letter, readBy: [...letter.readBy, userId] }
            : letter
        )
      };
      return write(nextState);
    }
  };
}
```

```js
// assets/js/lib/actions.js
export function wireAppActions({ root, state, storage, session, rerender }) {
  let selectedUserId = null;

  root.addEventListener('click', (event) => {
    const button = event.target.closest('[data-user-id], [data-action]');
    if (!button) return;

    if (button.dataset.userId) {
      selectedUserId = button.dataset.userId;
      button.classList.add('is-selected');
      return;
    }

    if (button.dataset.action === 'login') {
      const pin = root.querySelector('#pin-input')?.value ?? '';
      const result = session.login(state.users, selectedUserId, pin);
      if (result.ok) rerender();
    }
  });
}
```

```js
// assets/js/lib/renderers.js
export function renderMemoryModal() {
  return `
    <div class="modal-sheet">
      <h2>记录此刻</h2>
      <input name="title" placeholder="标题" />
      <textarea name="content" placeholder="写下这一刻"></textarea>
      <input name="date" type="date" />
      <input name="place" placeholder="地点" />
      <button class="primary-button" data-action="save-memory">保存记忆</button>
    </div>
  `;
}
```

```js
// assets/js/app.js
import { createMemoryStorage } from './lib/storage.js';
import { createSessionStore } from './lib/session.js';
import { renderLoginView, renderDashboardView, renderMemoryModal } from './lib/renderers.js';
import { wireAppActions } from './lib/actions.js';

const root = document.querySelector('#app');
const modalRoot = document.querySelector('#modal-root');
const storage = createMemoryStorage(window.localStorage);
const session = createSessionStore(window.sessionStorage);

function rerender() {
  const state = storage.read();
  const currentUser = state.users.find((user) => user.id === session.currentUserId()) ?? null;
  root.innerHTML = currentUser ? renderDashboardView({
    currentUser,
    unreadLetter: null,
    latestMemories: state.memories.slice(0, 3)
  }) : renderLoginView(state.users);

  modalRoot.innerHTML = '';
  wireAppActions({ root, state, storage, session, rerender });
}

rerender();
```

- [ ] **Step 4: Run tests to verify storage logic passes**

Run: `npm test -- --test tests/storage.test.js tests/renderers.test.js tests/session.test.js`
Expected: PASS for all existing tests

- [ ] **Step 5: Commit**

```bash
git add assets/js/lib/storage.js assets/js/lib/actions.js assets/js/lib/renderers.js assets/js/app.js tests/storage.test.js
git commit -m "feat: add login actions and memory creation flow"
```

### Task 6: Add Letters Workspace, Read State And Full Responsive Navigation

**Files:**
- Modify: `assets/js/lib/renderers.js`
- Modify: `assets/js/lib/actions.js`
- Modify: `assets/css/components.css`
- Modify: `assets/css/responsive.css`
- Test: `tests/renderers.test.js`

- [ ] **Step 1: Extend failing test for letters list**

```js
// tests/renderers.test.js
test('letters view separates inbox and outbox with unread markers', () => {
  const html = renderLettersView({
    currentUser: { id: 'lin-cheng', name: '林澄' },
    inbox: [{ id: 'letter-1', subject: '给你的一个晚上', unread: true, fromName: '周屿', date: '2026-07-05' }],
    outbox: [{ id: 'letter-2', subject: '收好今天', toName: '周屿', date: '2026-07-08' }]
  });

  assert.match(html, /收到的信/);
  assert.match(html, /寄出的信/);
  assert.match(html, /未读/);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test tests/renderers.test.js`
Expected: FAIL with `renderLettersView is not defined`

- [ ] **Step 3: Implement letters view and responsive navigation**

```js
// assets/js/lib/renderers.js
export function renderLettersView({ inbox, outbox }) {
  return `
    <main class="page-shell letters-page">
      <header class="subpage-header">
        <h1>往来书信</h1>
        <button class="primary-button" data-action="open-letter-modal">写一封信</button>
      </header>
      <section class="letters-grid">
        <div>
          <h2>收到的信</h2>
          ${inbox.map((letter) => `
            <article class="letter-row" data-letter-id="${letter.id}">
              <span class="letter-status">${letter.unread ? '未读' : '已读'}</span>
              <h3>${letter.subject}</h3>
              <p>${letter.fromName} · ${letter.date}</p>
            </article>
          `).join('')}
        </div>
        <div>
          <h2>寄出的信</h2>
          ${outbox.map((letter) => `
            <article class="letter-row">
              <h3>${letter.subject}</h3>
              <p>写给 ${letter.toName} · ${letter.date}</p>
            </article>
          `).join('')}
        </div>
      </section>
      <nav class="mobile-tabbar" aria-label="底部导航">
        <button data-view="dashboard">共同记忆</button>
        <button data-action="open-memory-modal">新增</button>
        <button data-view="letters">往来书信</button>
      </nav>
    </main>
  `;
}
```

```css
/* assets/css/components.css */
.letters-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 32px; }
.letter-row { border-top: 1px solid var(--line); padding: 18px 0; cursor: pointer; }
.letter-status { color: var(--seal); font-size: 12px; }
.mobile-tabbar {
  position: fixed;
  left: 20px;
  right: 20px;
  bottom: 16px;
  display: none;
  justify-content: space-between;
  border: 1px solid var(--line);
  background: rgba(248, 247, 242, 0.95);
  padding: 12px 16px;
}
```

```css
/* assets/css/responsive.css */
@media (max-width: 900px) {
  .letters-grid { grid-template-columns: 1fr; }
}

@media (max-width: 768px) {
  .mobile-tabbar { display: flex; }
  .page-shell { width: min(100%, calc(100vw - 40px)); }
}
```

```js
// assets/js/lib/actions.js
if (button.dataset.letterId) {
  storage.markLetterRead(button.dataset.letterId, session.currentUserId());
  rerender('letters');
}
```

- [ ] **Step 4: Run tests to verify it passes**

Run: `npm test -- --test tests/renderers.test.js`
Expected: PASS with the added letters view case

- [ ] **Step 5: Commit**

```bash
git add assets/js/lib/renderers.js assets/js/lib/actions.js assets/css/components.css assets/css/responsive.css tests/renderers.test.js
git commit -m "feat: add letter workspace and mobile navigation"
```

### Task 7: Finish Visual Polish, Accessibility And Manual QA

**Files:**
- Modify: `assets/css/components.css`
- Modify: `assets/css/responsive.css`
- Modify: `assets/js/lib/renderers.js`
- Modify: `assets/js/lib/actions.js`

- [ ] **Step 1: Add reduced-motion and accessibility assertions**

```js
// tests/renderers.test.js
test('login and letters views include accessible labels', () => {
  const loginHtml = renderLoginView([
    { id: 'lin-cheng', name: '林澄' },
    { id: 'zhou-yu', name: '周屿' }
  ]);

  const lettersHtml = renderLettersView({
    inbox: [],
    outbox: []
  });

  assert.match(loginHtml, /label for="pin-input"/);
  assert.match(lettersHtml, /aria-label="底部导航"/);
});
```

- [ ] **Step 2: Run test to verify it fails if labels are missing**

Run: `node --test tests/renderers.test.js`
Expected: FAIL only if the markup does not yet include these labels

- [ ] **Step 3: Add final polish**

```css
/* assets/css/components.css */
.primary-button,
.account-option,
.letter-row {
  transition: transform 160ms ease, background-color 160ms ease;
}

.primary-button:hover { transform: translateY(-2px); }
.memory-row:hover img { transform: scale(1.02); }
.seal-button:hover { transform: rotate(-4deg) scale(1.04); }

@media (prefers-reduced-motion: reduce) {
  .primary-button,
  .account-option,
  .letter-row {
    transition: none;
  }
}
```

```js
// assets/js/lib/actions.js
root.addEventListener('keydown', (event) => {
  if (event.key === 'Escape') {
    document.querySelector('#modal-root').innerHTML = '';
  }
});
```

- [ ] **Step 4: Run full verification**

Run: `npm test`
Expected: PASS for all `storage`, `session`, and `renderers` tests

Manual QA:
- Open `index.html` at `1440 × 1000` and verify login,首页、全部记忆、书信页层级清晰
- Open mobile viewport `390 × 844` and verify no horizontal scroll
- Verify unread letter becomes read after opening
- Verify text, image, video memory forms save and refresh immediately
- Verify keyboard can focus login, nav, modal buttons

- [ ] **Step 5: Commit**

```bash
git add assets/css/components.css assets/css/responsive.css assets/js/lib/renderers.js assets/js/lib/actions.js tests/renderers.test.js
git commit -m "feat: polish accessibility and responsive experience"
```

## Self-Review

### Spec coverage

- 双账号登录：Task 2、Task 4、Task 5
- 共同记忆浏览与新增：Task 1、Task 4、Task 5
- 往来书信、已读未读、拆信：Task 1、Task 6、Task 7
- 温暖纸张视觉系统：Task 3、Task 7
- 桌面/平板/手机响应式：Task 3、Task 6、Task 7
- 本地内容保存：Task 1、Task 5、Task 6

### Placeholder scan

- 已移除 `TBD`、`TODO`、笼统“后续处理”等占位表述
- 每个任务都给出了文件路径、测试、命令和最小实现代码

### Type consistency

- 存储层统一使用 `createMemoryStorage`
- 会话层统一使用 `createSessionStore`
- 渲染入口统一使用 `renderLoginView`、`renderDashboardView`、`renderLettersView`
- 事件层统一通过 `wireAppActions` 与 `rerender()` 串联
