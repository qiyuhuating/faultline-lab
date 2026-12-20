# Faultline

可注入进程故障的本机任务执行实验室。任务存入 SQLite，独立 Worker 领取与续租；控制台展示重试、租约接管和旧 token 提交被拒绝的过程。

**[故障轨迹回放 →](https://qiyuhuating.github.io/faultline-lab/)** · [架构](docs/DESIGN.md) · [验证记录](docs/VERIFICATION.md) · [更新记录](docs/CHANGELOG.md)

TypeScript · Node.js 24 · SQLite WAL · 独立进程 · SSE

![Faultline 控制台](docs/media/cover.png)

## 启动

需要 **Node.js 24.15+（24.x）**，无需安装运行依赖。

```sh
git clone https://github.com/qiyuhuating/faultline-lab.git
cd faultline-lab
npm start
```

打开 http://127.0.0.1:8787 ，点击实验卡片创建任务。Windows 也可双击 `start.cmd`。

```sh
node src/server.mjs --port=8788 --workers=4 --db=data/my-lab.sqlite
```

Ctrl+C 停止；再次启动保留任务、幂等记录和暂停状态。默认数据库位于 `data/`。

## 故障实验

| 实验 | 观察什么 |
| --- | --- |
| Crash | Worker 被 SIGKILL 后租约过期，新 Worker 接管并提交 |
| Zombie worker | 停止续租的旧 Worker 苏醒，其旧 token 被拒绝 |
| Retry | 前两次失败，按指数退避重试后成功 |
| Dedupe | 相同意图重复提交，只创建一个任务 |
| Dead letter | 重试预算耗尽；显式重放进入新 generation |
| Lost response | 写入落盘后响应连接断开，通过持久化请求键查询原结果 |

每次实验可查看 attempt、owner、token、revision、generation，并下载报告。

公开页面回放 2026-09-30 录制的实验轨迹；浏览器校验事件链后播放。制造新故障需运行本地实验台。

## 任务执行

- `BEGIN IMMEDIATE` 串行化领取事务，多进程竞争同一个 SQLite 队列。
- 租约与单调递增的 fencing token 限制提交资格。
- 请求键和内容指纹持久化；同键不同内容返回 409。
- 内置结果收据与成功状态在同一事务提交。
- 读事务提供一致快照，SSE 支持游标续读。

## 检查与测试

检查已有数据库：

```sh
npm run doctor -- data/faultline.sqlite --json
```

Doctor 只读，不创建数据库或恢复租约；FAIL 返回退出码 1。

开发检查与故障验收：

```sh
npm ci --ignore-scripts
npm run check
npm run test:types
npm run format:check
npm test
npm run test:model -- --seed=1001 --seeds=128 --steps=256
npm run verify:lab
node tools/benchmark.mjs --jobs=500
```

浏览器测试：

```sh
npm ci --prefix tests --ignore-scripts
cd tests
npx playwright install chromium
cd ..
node tests/browser.mjs
node tests/browser-network.mjs
node tests/showcase.mjs
```

`FAULTLINE_BROWSER=firefox` 或 `webkit` 可切换引擎，需先安装对应浏览器。测试结果和场景说明见 [VERIFICATION.md](docs/VERIFICATION.md)。

## 实现范围

单机、至少一次执行。内置处理器的结果可原子落盘；短信、付款和第三方 API 等外部副作用需要独立幂等协议。

服务绑定 `127.0.0.1`，Host / Origin / control-token 是本机防护，不是用户身份认证。默认保留 30 天历史，活跃任务不被清理；任务上限 10,000。

物理磁盘故障、完整文件系统耗尽、大幅时钟跳变和持续磁盘阻塞仍需目标环境验收。事件链用于一致性检查，不提供第三方真实性证明。

[设计取舍](docs/DESIGN.md) · [诊断策略](docs/adr/006-executable-reliability-and-diagnostics.md) · [MITNC-1.0](LICENSE)
