# zylos-wechat

Zylos 的微信组件。本仓库是从 `@tencent-weixin/openclaw-weixin` 迁移到独立 Zylos 组件（集成 C4 comm-bridge）的脚手架。

## 当前状态

- ✅ 组件骨架
- ✅ 接口契约 v0.1（见 `docs/interface-contract-v0.1.md`）
- ✅ `scripts/send.js` CLI 入口，用于发送外发消息
- 🚧 微信 API 传输层实现中（轮询 / 登录 / 媒体）

## 范围（v0）

1. 长轮询接收（`getUpdates`）
2. 文本外发（`sendMessage`，带 `contextToken`）
3. 二维码登录流程
4. 多账号状态隔离
5. 输入状态指示（`sendtyping`）
6. 配置获取（`getconfig`）
7. 媒体上传（AES-128-ECB + CDN）

## 快速开始

```bash
cp .env.example .env
npm install
npm run start
```

## 从 CLI 发送消息

```bash
npm run send -- --to "<wechat_user_id>" --text "hello" --context-token "<token>"
```

## 文档

- 接口契约：`docs/interface-contract-v0.1.md`
