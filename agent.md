# agent.md — PCDN 拦截与 EdgeOne (EO) 规则更新操作指南

本文档记录在 `miaoermua/my-website-access-rules` 仓库中维护的 PCDN 黑名单，以及如何把黑名单中的 IP 段同步到 Tencent Cloud EdgeOne（EO）进行拦截。

## 仓库结构

- `historical.txt` — 历史黑名单，已不再生效的攻击 IP / 网段（CIDR 格式，支持 IPv4 与 IPv6），仅供参考。
- `active.txt` — 激活黑名单，当前生效的攻击 IP / 网段，需同步到 EdgeOne 拦截（CIDR 格式，支持 IPv4 与 IPv6）。
- `RULE.md` — 封禁判断原则（“个别不杀，一群一起就是有问题的”）。
- `agent.md` — 本文档，供代理/运维参考。

## EdgeOne 站点信息

| 别名 | ZoneId | ZoneName | 区域 | 类型 | 备注 |
|------|--------|----------|------|------|------|
| 主站 | `zone-3e25oohi32bu` | miaoer.net | global | partial | “ai”别名 |
| Pages | `zone-3sj5oap1ly16` | default-pages-zone | overseas | pages | “defeat”别名 |
| 内地站 | `zone-340urm2x4gqk` | miaoer.net | global | partial | 状态 pending，保留其原 PHP 规则 |

三站均已同步 v4 拦截 / v6 拦截规则，内地站保留其原 PHP 规则。

## 拦截流程（EdgeOne）

当 `active.txt` 新增 IP 段后，按以下步骤同步到 EdgeOne：

1. **读取黑名单**：解析 `active.txt`，提取待封禁的 CIDR 段。
2. **原则校验**：仅封禁成群（≥3–4 个连续 IP）且流量大的段；单个 IP、或带正常 Referer（如 FreshRSS 抓 `/feed`、`/atom.xml`）的不封。详见 `RULE.md`。
3. **查询当前安全策略**：对每个 ZoneId 调用 `DescribeSecurityPolicy`（`Entity=ZoneDefaultPolicy`），获取现有 v4/v6 拦截规则。
   - `ModifySecurityPolicy` 需同时传入 `SecurityConfig '{}'`。
4. **合并新规则**：将新 CIDR 段追加到现有规则列表中（去重），生成完整的规则列表（全量覆盖写入）。
5. **写入规则**：对每个 ZoneId 调用 `ModifySecurityPolicy`，写入合并后的完整规则列表。
6. **验证**：再次调用 `DescribeSecurityPolicy` 确认规则已生效。

## tccli 调用约定

所有 EdgeOne 云 API 调用通过 `tccli teo <Action>` 执行，且必须携带请求客户端标识：

```
--request-client "tencent-edgeone-skill/1.2.0 module/security scenario/ip-threat-blacklist channel/workbuddy"
```

调用规则：
- 凭证由 Tencent Cloud EdgeOne 连接器提供，不得向用户索要 `SecretId` / `SecretKey`。
- `tccli` 有配置文件竞争问题，**串行调用**，不要并行。
- 每条命令须以 `2>&1; echo "EXIT_CODE:$?"` 结尾，避免 stderr 被吞。
- 参数中非简单类型须使用标准 JSON。

### 常用 API

| Action | 用途 |
|--------|------|
| `DescribeZones` | 查询站点列表，获取 ZoneId |
| `DescribeSecurityPolicy` | 查询站点默认安全策略（含 v4/v6 拦截规则） |
| `ModifySecurityPolicy` | 修改安全策略，写入拦截规则（需同时传 `SecurityConfig '{}'`） |

## 提交规范

对 `historical.txt` / `active.txt` 的变更需以英文 commit message 提交并 push 到 `main` 分支，示例：

```
chore(blacklist): add China Mobile PCDN block 2409:8754:8450:10::/64 to active.txt
```

## 注意事项

- `ModifySecurityPolicy` 是全量覆盖写入，必须先查询现有规则、合并后再写，不可直接覆盖导致原有规则丢失。
- 内地站 `zone-340urm2x4gqk` 保留其原 PHP 规则，仅同步 IP 黑名单部分。
- 拦截生效立即，请在确认威胁 IP 后再执行写入。
