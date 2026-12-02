# 安装到 fnOS「Harness」里的 DSH（0.2.2-rc.5）

这个包是给 **/vol1/@appdata/Harness/server/0.2.2-rc.5** 那套 DSH 用的：
- `lib/` 已预编，NAS 上不需要 tsc/npm
- 内核已按 **x86-64 基线（SSE2）** 编好，放在 `kernel/prebuilt/linux-x64/`
- 嵌入端点已预置为 `http://127.0.0.1:3000`（new-api）+ 模型 `bge-m3` + 1024 维

## 0. 前置

- DSH 必须是 **0.2.2-rc.5**（Harness 应用里选的就是这个版本）
- new-api 容器在跑，`SiliconFlow-Embedding` 通道里 `bge-m3` 可用
- 需要一枚 new-api 令牌（`sk-` 开头）用于嵌入鉴权

## 1. 解包

```bash
cd /vol2/1000/deepseek
curl -L -o dsh-memo-river-nas-linux-x64.tar.gz <Release 资产地址>
sha256sum -c dsh-memo-river-nas-linux-x64.tar.gz.sha256
tar -xzf dsh-memo-river-nas-linux-x64.tar.gz
chmod -R a+rX /vol2/1000/deepseek/dsh-memo-river
```

## 2. 校验内核（在 NAS 上真装载一次）

```bash
export PATH=/vol1/@appcenter/nodejs_v24/bin:$PATH
cd /vol2/1000/deepseek/dsh-memo-river
node scripts/setup.mjs --kernel-only
```

期望输出 `kernel: prebuilt` 并且 `exports=...` 里有 `VexusIndex`。
**这一步是 AVX 的最终判定**：在 J3160 上能装载，才说明指令集没问题；SIGILL 就直接停，别装。

## 3. 装进 DSH

在 DSH 会话里（或图形界面的「插件 → 添加插件」）：

```
plugin_manager action=install_bundle target=/vol2/1000/deepseek/dsh-memo-river
```

它会：`link:` 进 profile 的 node_modules、把 `@dsh-external/dsh-memo-river` 写进
`dsh.profile.bundles`、挂上 `preset-memo-river`。**不要**用 SSH 手改
`/vol1/@appshare/Harness/.dsh/profiles/web/`。

## 4. 填嵌入令牌

编辑 `bundle/cordis.patch.yml` 里这一行（或设置同名环境变量）：

```yaml
apiKey: !!js "process.env.MEMO_EMBED_API_KEY || ''"
```

把 `''` 换成 `'sk-你的令牌'`，然后**重新执行一次第 3 步**（bundle 配置随包走）。
也可以保持文件不动，改用 `MEMO_EMBED_API_KEY` 环境变量注入。

## 5. 重启 + 新会话

Harness 应用页里 dsh **停止 → 启动**；然后在 DSH 里**新开**一个会话，预设选
「**记忆河流（Memo River）**」。旧会话保持原预设是设计行为。

## 6. 验收

1. 问一个你写过日记的话题 → 消息尾部出现 `⟨memo-river·被动召回⟩`
2. 让 agent 调 `memo_write` 写一条 → 返回成功
3. 再问同一话题 → 召回里能看到刚写那条
4. `memo_stats` → 看桶里篇数与注入台账

日志在 `/vol1/@appshare/Harness/.dsh/memo-river/<cwd 哈希>/`（`memo-river.log`、`health.log`）。

## 7. 卸载 / 升级

```
plugin_manager action=remove_bundle target=@dsh-external/dsh-memo-river
```

DSH 版本升级（Harness 里换到 0.2.3 之类）后要重新出包：bundle 里的 `standard`
预设部分必须跟着新版对齐，否则挂载期报错。

## 排障

| 现象 | 处理 |
| --- | --- |
| 装完预设不出现 | 重启 dsh；查 `profiles/web/package.json` 里有没有 `@dsh-external/dsh-memo-river` |
| 注入一直跳过 | 查桶日志 `inject-skip reason=embed-*`，多半是 apiKey 没填或 401 |
| 写入被拒 `embed-not-configured` | 同上，apiKey 为空 |
| 知识库打不开 | 检查 `lib/index.js` 与 `kernel/prebuilt` 是否完整，或重跑第 2 步 |
