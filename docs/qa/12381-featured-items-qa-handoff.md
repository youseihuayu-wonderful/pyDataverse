# QA Handoff: PR #12381 — Featured Items Image for Creator

> 给另一台电脑用的完整任务说明。  
> 目标：按 Philip 的要求完成 **本地 Docker + API QA**，最后在 GitHub PR 上留言结论。  
> **不要 merge。不要在 Harvard 正式环境测试。**

---

## 1. 任务是什么

| 项 | 内容 |
|----|------|
| 角色 | QA tester（不是开发、不是 merge） |
| PR | https://github.com/IQSS/dataverse/pull/12381 |
| Issue | https://github.com/IQSS/dataverse/issues/11537 |
| 分支 | `11537-featured-items-retrieve-image-bug` |
| Base | `develop` |
| 作者 | stevenwinship |
| 你的 GitHub | youseihuayu-wonderful（PR assignee） |

### Bug 在修什么

未发布（unpublished）的 Dataverse collection 的 **creator**，创建了带图片的 featured item 后，自己取不到 / 看不到图片。

原因（简述）：`GetDataverseFeaturedItemCommand` 对未发布 collection 一律要求 `ViewUnpublishedDataverse`，没有给 **dataverse creator** 例外。

### 修复后预期

- 未发布 + **creator** → 能获取 featured item 图片（HTTP **200**）
- 未发布 + **无关用户** → 不能获取（该 endpoint 常见 **204**，不一定是 401/403）
- 已发布 → 行为仍正常

---

## 2. Philip 已确认的范围（重要）

Philip 已明确：

1. **没有**自动部署的远程 QA URL  
2. 在本地用 Docker 跑 PR 分支  
3. **先测 API，先不用管 SPA/前端**  
4. 使用 Dev Quickstart：  
   https://guides.dataverse.org/en/6.11/developers/dev-environment.html#quickstart  
5. 关键命令：

```bash
mvn -Pct clean package docker:run
```

因此：之前准备的「完整 SPA end-to-end + Network 截图」**先不做**。  
本次交付以 **本地 API 验证 + GitHub QA 评论** 为准。

---

## 3. 别人已经做过什么（你不要重复写成长篇 code review）

| 已完成 | 谁 |
|--------|-----|
| 代码修复 + IT（`DataversesIT#testListFeaturedItems`，用 `?key=`） | stevenwinship |
| Code review（权限 / equals / 测试分支） | rtreacy（含 Claude 分析） |
| CI 绿 | GitHub Actions |

你要补的是：**在本地真实跑起来的环境里，按 issue 场景用 API 验收**，并给出是否 ready to merge 的结论。

---

## 4. 另一台电脑：环境要求

### 必备软件

- **Java 21**（推荐 Temurin / SDKMAN：`sdk install java 21` 选 `-tem`）
- **Maven**（`sdk install maven` 或官网安装）
- **Docker Desktop**（必须已启动）
- **Git**
- **gh**（可选，方便看 PR）
- 磁盘建议至少空闲 **15–20 GB**（首次构建很吃空间）

### 默认登录（quickstart 起来后）

- URL：通常是 `http://localhost:8080`
- 用户名：`dataverseAdmin`
- 密码：`admin1`

---

## 5. 搭建本地环境（按 Philip / Quickstart）

### 5.1 Clone 并切换到 PR 分支

```bash
# 建议 fork 后再 clone；也可直接 clone IQSS/dataverse 再 fetch PR 分支
git clone git@github.com:IQSS/dataverse.git
cd dataverse

git fetch origin 11537-featured-items-retrieve-image-bug
git checkout 11537-featured-items-retrieve-image-bug

# 记录 commit（写进最终 QA 评论）
git rev-parse --short HEAD
git rev-parse HEAD
```

或用 GitHub CLI：

```bash
gh repo clone IQSS/dataverse
cd dataverse
gh pr checkout 12381
git rev-parse HEAD
```

### 5.2 构建并启动

```bash
# Docker Desktop 必须已开
mvn -Pct clean package docker:run
```

第一次会较久。成功标志：能打开本地 Dataverse，并用 `dataverseAdmin` / `admin1` 登录。

更多容器用法见：  
https://guides.dataverse.org/en/latest/container/dev-usage.html

### 5.3 若启动失败，先检查

- Docker 是否在跑：`docker info`
- 磁盘是否够
- Java 是否 21：`java -version`
- Maven：`mvn -version`

---

## 6. API 测试步骤（本次 QA 核心）

假设 API base：`http://localhost:8080`

> 具体 API 路径以该版本 OpenAPI / 现有 IT 为准。  
> PR 作者建议对照：`DataversesIT#testListFeaturedItems`。

### 6.1 准备两个用户与 API token

需要：

| 账号 | 用途 |
|------|------|
| User A | 创建 unpublished collection 的 creator |
| User B | 与该 collection 无关的登录用户 |

可用 builtin 用户 API 或 Admin 创建用户，并拿到各自的 API token（`X-Dataverse-key` 或 `?key=`）。

记录：

- User A token
- User B token
- 测试日期、浏览器/工具（curl / httpie）、commit SHA

### 6.2 User A：创建未发布 Collection

创建随机 / 测试用 dataverse（**不要 publish**）。

记下：`alias` 或 id。

### 6.3 User A：添加带图片的 featured item

上传一张容易辨认的图（例如 `qa-12381-test.png`），创建/更新 featured items。

### 6.4 User A：列出 featured items，拿到图片 URL

调用 list featured items API，确认响应里有：

- `imageFileName`
- `imageFileUrl`（形如 `/api/access/dataverseFeaturedItemImage/{id}`）

### 6.5 关键验证：下载图片

**Creator（User A）——期望成功：**

```bash
# 将 IMAGE_URL 换成 list 返回的完整或相对 URL
# 将 USER_A_TOKEN 换成 A 的 token
curl -i "${IMAGE_URL}?key=${USER_A_TOKEN}"
```

期望：

- HTTP **200**
- `Content-Type` 为 `image/...`
- body 为图片数据

**无关用户（User B）——期望失败：**

```bash
curl -i "${IMAGE_URL}?key=${USER_B_TOKEN}"
```

期望：

- **不能**拿到图片
- 该 Access endpoint 常见 **204**（空内容）；以你实际看到的 status 为准并记录

### 6.6 推荐回归（有时间再做）

1. **发布后**：User A publish collection → 再取图，仍应正常  
2. **可选**：给非 creator 授予 `ViewUnpublishedDataverse`，确认其仍可取图（证明旧权限路径没坏）

---

## 7. 结果记录表（提交前填好）

```text
Environment: local Docker (mvn -Pct clean package docker:run)
Branch: 11537-featured-items-retrieve-image-bug
Commit: <full SHA>
Date: <YYYY-MM-DD>
Tool: curl / ...

| Test case                              | HTTP status | Result |
|----------------------------------------|-------------|--------|
| Creator downloads unpublished image    | 200         | Pass/Fail |
| Unrelated user downloads same image    | 204/other   | Pass/Fail |
| (Optional) After publish               | 200         | Pass/Fail |
```

只写实测，不写推测（不要写 “probably GuestUser” 这类分析，除非 Network/请求头有证据）。

---

## 8. 在 GitHub 提交 QA 评论（最终交付）

打开：https://github.com/IQSS/dataverse/pull/12381  
用 **Add your review** 或 Comment。

### 若 API 测试全部通过（示例）

```text
## QA — PR #12381

Environment: local Docker via `mvn -Pct clean package docker:run`
Branch: 11537-featured-items-retrieve-image-bug
Commit: <SHA>
Date: <date>

I followed Philip’s guidance and verified the API path for #11537 (SPA not in scope for this round).

### Results
- Created an unpublished dataverse as User A and added a featured item with an image.
- As the creator (User A), downloading the featured-item image returned HTTP 200.
- As an unrelated authenticated user (User B), downloading the same image returned HTTP <status>.

### Verdict
Ready to merge from an API QA perspective.
```

### 若 creator 仍失败

```text
## QA — PR #12381

Environment: local Docker via `mvn -Pct clean package docker:run`
Commit: <SHA>

I could still reproduce the issue on the API path:
- Unpublished dataverse creator could not retrieve the featured-item image.
- Status: <status>

I do not think #11537 is fully resolved yet.
```

### 权限说明

- 有 Approve 权限且全部通过 → 可选 **Approve**  
- 没有 Approve 权限 → **Comment** 写清 Ready to merge 即可  
- **不要**提交之前那份纯代码分析型长评论；以本次实测为准

---

## 9. 给 Philip 的沟通（可选）

环境还没起来时：

```text
Not yet — I’m setting up the local quickstart with Docker on another machine and will run the API tests once it’s up. I’ll update you with results.
```

Quickstart 成功后：

```text
Quickstart is working locally. I’m running the API checks for #12381 next and will post QA results on the PR.
```

---

## 10. 检查清单（做完打勾）

- [ ] Java 21 / Maven / Docker 就绪，磁盘充足  
- [ ] checkout `11537-featured-items-retrieve-image-bug`，记录 commit SHA  
- [ ] `mvn -Pct clean package docker:run` 成功，能登录 `dataverseAdmin` / `admin1`  
- [ ] User A 创建 **unpublished** collection + featured item 带图  
- [ ] User A 下载图片 → 200  
- [ ] User B 下载同一图片 → 不可访问（记录实际 status）  
- [ ] （可选）publish 后再测  
- [ ] 在 PR #12381 留言：环境 + commit + 结果 + verdict  
- [ ] 通知 Philip QA 已完成  

---

## 11. 关键链接

| 链接 | URL |
|------|-----|
| PR | https://github.com/IQSS/dataverse/pull/12381 |
| Issue | https://github.com/IQSS/dataverse/issues/11537 |
| Quickstart | https://guides.dataverse.org/en/6.11/developers/dev-environment.html#quickstart |
| Container dev usage | https://guides.dataverse.org/en/latest/container/dev-usage.html |
| PR 预览镜像（备选，非 Philip 主路径） | `ghcr.io/gdcc/dataverse:11537-featured-items-retrieve-image-bug` |

---

## 12. 历史备注（另一台电脑可忽略细节）

- 原计划做过 SPA 验证讨论；Philip 后来说先 API、本地 Docker。  
- 上一台电脑因磁盘几乎满（约 1GB 空闲）未能跑通环境。  
- 已有 code review 充分；你的价值是 **本地实测签字**，不是重复 correctness 长文。
