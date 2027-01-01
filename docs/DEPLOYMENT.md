# 两个站点的域名与部署方式

一句话版本：

- **国内站 `apps/isee-china`**：跑在公司自己的 Debian 服务器上，Docker 容器 + nginx 反代。对外是 **IP 入口**，不是域名：公网 `http://47.99.95.103:8080/`，内网 `http://192.168.229.50/`（nginx 的 80 端口）。
- **国际站 `apps/isee-international`**：跑在 **Cloudflare** 上，Workers 和 Pages 两条链路都能发。仓库里**没有写死域名**，Wrangler 只配了项目名 `isee-international`，所以默认落在 Cloudflare 给的 `*.workers.dev` 或 `*.pages.dev` 子域名上；正式域名要靠部署时的环境变量 `VITE_SITE_URL` 注入。

下面展开说。

---

## 一、域名：仓库里能确定什么、不能确定什么

| 站点 | 仓库里能看到的东西 | 能得出的结论 |
| --- | --- | --- |
| `apps/isee-china`（国内站） | `deploy-website.sh` 默认 `SERVER_HOST=192.168.229.50`，脚本结尾打印「内网入口 `http://$SERVER_HOST/`」「公网入口 `http://47.99.95.103:8080/`」；`deploy/nginx/isee-website.conf` 里 `server_name _;` | 就是 **IP + 端口**，nginx 不挑域名（`server_name _` 表示来者不拒，按端口接） |
| `apps/isee-international`（国际站） | `wrangler.toml` / `wrangler.workers.toml` 都只有 `name = "isee-international"`，**没有** `routes`、`custom_domain`、`zone` 这些配置；`src/meta.ts` 里 `VITE_SITE_URL` 没设时默认 `http://localhost:8082` | 目前是 **Cloudflare 默认子域名**。具体是 `isee-international.<账号的 workers.dev 子域名>` 还是 `isee-international.pages.dev`，仓库里查不到，要去 Cloudflare 后台看 |
| 旁证 1 | `apps/isee-china/src/data/legal/*.txt` 法务文本里写的官网地址是 `https://www.isee.ai/`，邮箱 `support@isee.ai` | 只是文案，**不是部署配置**。`www.isee.ai` 是不是国际站的正式域名，得找负责人确认 |
| 旁证 2 | 另一个仓库（主产品仓）的 `specs/prod-deploy-design.md`：`iseedev.com` 解析到 `47.99.95.103`，443 是主入口（Let's Encrypt 证书），443/8080 上根路径反代到官网 | `iseedev.com` 是公司的开发/联调域名，不是这两个站的「正式域名」；而且那份文档自己写着 443 那层 nginx 是「仓外，待核验」 |

**国际站正式域名怎么配**：部署时给构建环境设 `VITE_SITE_URL`（例如 `https://www.isee.ai`），它会被用到 canonical、`og:url`、`llms.txt` 和 sitemap 里；再设 `VITE_CANONICAL_HOST`（不带协议的主机名），`src/canonical-url.ts` 会在生产环境把非该主机或非 https 的请求 301 过去。这两个都是**构建期**的 `import.meta.env`，改完要重新构建部署。

---

## 二、国内站怎么部署（`apps/isee-china`）

技术栈是 Next.js 16 App Router，`next.config.mjs` 里开了 `output: "standalone"`，`outputFileTracingRoot` 指到 workspace 根（因为 pnpm 的 lockfile 和依赖在根上）。

### 一键脚本

在仓库根目录跑：

```bash
pnpm deploy:isee-china
# 等价于直接跑 apps/isee-china/deploy-website.sh
```

可选环境变量：`SERVER_HOST`（默认 `192.168.229.50`）、`SERVER_USER`（默认 `root`）、`HOST_PORT`（默认 `3001`）、`DOCKER_NETWORK`（默认 `isee_default`）。首次登录要密码时用 `ISEE_DEPLOY_PASS='...' ./apps/isee-china/deploy-website.sh`，或者交互输入。

### 脚本干了六件事

1. **SSH 免密**：先试密钥；不通就用密码装一把 `~/.ssh/id_ed25519` 公钥上去。
2. **同步源码**：`rsync -az --delete` 把整个 workspace 同步到服务器 `/data/isee-website/app`，排除 `.git`、`node_modules`、`.next`、`.env*`、`.scratch`、`apps/isee-china/deploy`、`apps/isee-china/docs` 等。
3. **服务器上构建镜像**：`docker build -f apps/isee-china/Dockerfile -t isee-china:latest .`，然后 `docker image prune -f` 清悬空镜像。Dockerfile 是三阶段：
   - `deps`：`node:24-alpine` + `pnpm@10.28.2`（npmmirror 源），只拷根 `package.json`、`pnpm-lock.yaml`、`pnpm-workspace.yaml` 和 `apps/isee-china/package.json`，`pnpm install --frozen-lockfile`。
   - `builder`：拷全量源码，`pnpm --filter isee-china build`。
   - `runner`：只拷 `.next/standalone`、`.next/static`、`public`，非 root 用户 `nextjs` 启动，`node apps/isee-china/server.js`，容器内 3000 端口。
4. **重建容器**：
   ```bash
   docker rm -f isee-website
   docker run -d --name isee-website --restart unless-stopped \
     --network isee_default -p 127.0.0.1:3001:3000 isee-china:latest
   ```
   注意 `-p 127.0.0.1:3001:3000`：宿主机 3001 只绑回环，给健康检查用，**不对外**；对外统一走 nginx。
5. **健康检查**：在服务器上 `curl http://127.0.0.1:3001/` 等 HTTP 200，最多轮询 30 次；容器 `exited` 就直接打日志报错。
6. **经 nginx 复验**：再 `curl http://127.0.0.1/`（走 nginx 的 80 端口）。失败就 `docker exec isee-nginx nginx -t && nginx -s reload` 再测一次。原因是 nginx 对 upstream 里的容器名只在加载配置时解析一次并缓存 IP，容器重建换了 IP 会 502，而直连 3001 还是 200——所以必须 reload 自愈。

### 线上链路

```
公网 47.99.95.103:8080 ─┐
                        ├─→ isee-nginx ──→ isee-website:3000（同 isee_default 网络，按容器名反代）
内网 192.168.229.50:80 ─┘
```

`isee-nginx` 的配置不在本仓库里（脚本注释说线上在 `/opt/isee/nginx/nginx.conf`，仓库里的 `apps/isee-china/deploy/nginx/isee-website.conf` 是一份简版副本，`listen 8080` + `proxy_pass http://127.0.0.1:3000`）。

### 老方案（别混用）

`apps/isee-china/docs/deploy/VPS.md` + `scripts/rsync-to-vps.sh` + `deploy/systemd/isee-website.service` + `deploy/nginx/isee-website.conf` 是一套更早的「VPS 上直接 `next start` + systemd」方案：主机 `47.88.52.10:2222`，目录 `/var/www/isee-website`，nginx 8080 → `127.0.0.1:3000`。现在已经由 Docker 脚本取代，那些文件留着是历史遗留，部署时以 `deploy-website.sh` 为准。

### 验证

```bash
pnpm build:isee-china
pnpm lint:isee-china
# 线上
curl -sI http://47.99.95.103:8080/
ssh root@192.168.229.50 'docker logs -f isee-website'
```

---

## 三、国际站怎么部署（`apps/isee-international`）

技术栈是 TanStack Start + React 19 + Vite 7 + `@cloudflare/vite-plugin`，SSR。**一份源码，两个 Cloudflare 目标**，各用一份 Wrangler 配置：

| 配置文件 | 作用 |
| --- | --- |
| `wrangler.workers.toml` | Workers 目标：`main = "./src/server-entry.ts"`，`name = "isee-international"`，开了 `[observability]` |
| `wrangler.toml` | Pages 目标：`pages_build_output_dir = "./dist/pages"`，`name = "isee-international"` |

为什么要拆两份：wrangler 只要看到 `pages_build_output_dir` 就会把项目当 Pages 项目，`wrangler deploy` 就不走 Workers 了。`vite.config.ts` 里 `cloudflare({ configPath: "wrangler.workers.toml" })` 指定 Vite 构建用哪份。两份里的 `compatibility_date`、`compatibility_flags` 必须一致，`src/wrangler-config.test.ts` 会守着。

### Workers 链路

```bash
# 在 apps/isee-international 下
pnpm preview     # vite preview 预览构建好的 Worker
pnpm deploy      # pnpm build && wrangler deploy
```

`pnpm build` 会写 `.wrangler/deploy/config.json` 指向 Worker 入口，`pnpm preview` 靠这个重定向；如果之前跑过 Pages 构建把它删了，就要重新 `pnpm build` 一次。

### Pages 链路

```bash
pnpm preview:pages   # build:pages 后 wrangler pages dev dist/pages（本地 http://localhost:8788）
pnpm deploy:pages    # build:pages 后 wrangler pages deploy dist/pages
```

`build:pages` = `vite build` + `node scripts/build-pages.mjs`，组装脚本做三件事：

- 把 `dist/client` 的内容放到 `dist/pages` 根目录，静态资源由 Pages 的资源层直出，不占 Functions 配额。
- 把 `dist/server` 拷成 `dist/pages/_worker.js/`（Pages 的高级模式 Function）。
- 按资源树生成 `dist/pages/_routes.json`：`include: ["/*"]`，`exclude` 是所有资源路径；规则数上限 100，超了直接报错退出。

另外它会删掉 `.wrangler/deploy/config.json`，因为 `wrangler pages dev/deploy` 也会跟随那个 Workers 重定向，导致运行时 `No such module "wrangler:modules-watch"` 启动失败。之后再跑 `pnpm build` 又会被写回来，所以切目标前要按顺序重新构建。

也可以走 Cloudflare Pages 的 Git 集成：构建命令 `pnpm build:pages`，输出目录 `apps/isee-international/dist/pages`。

### 缓存（可选）

Worker 会读一个可选的 `WEBSITE_CACHE` KV 命名空间来缓存 GitHub release 数据；没绑就每次渲染回源 GitHub，边缘缓存 60 秒。目前 `wrangler.toml` 里**还没有** KV 绑定，要加就加一个 `[[kv_namespaces]]` 块。

### 两个目标的已知差异

仓库自带 `scripts/route-matrix.mjs` 可以对着运行中的实例逐条打请求对比：

```bash
node scripts/route-matrix.mjs http://127.0.0.1:8788 > pages.txt
```

除以下两处外，状态码、Content-Type、Cache-Control、响应体都一致：

- `/assets/` 下不存在的文件，Pages 返回资源层 404，Workers 返回应用自己的 404 页。
- JS 资源的 MIME，Pages 是 `application/javascript`，Workers 是 `text/javascript`。

### 验证

```bash
pnpm typecheck:isee-international
pnpm test:isee-international
pnpm build:isee-international
pnpm build:pages:isee-international
```

---

## 四、对比表

| | 国内站 `apps/isee-china` | 国际站 `apps/isee-international` |
| --- | --- | --- |
| 框架 | Next.js 16（App Router，standalone） | TanStack Start + Vite 7（SSR） |
| 跑在哪 | 公司 Debian 服务器（`192.168.229.50`），Docker | Cloudflare（Workers 或 Pages，二选一） |
| 域名 | 无域名，IP 访问：公网 `47.99.95.103:8080`、内网 `:80` | Cloudflare 默认子域名；正式域名靠 `VITE_SITE_URL` 注入，仓库未配 |
| 入口 | `isee-nginx` 反代到容器 `isee-website:3000` | Cloudflare 边缘 |
| 发布命令 | `pnpm deploy:isee-china` | Workers：`pnpm --filter isee-international deploy`；Pages：`pnpm deploy:pages:isee-international` |
| 配置文件 | `apps/isee-china/Dockerfile`、`deploy-website.sh` | `wrangler.toml`、`wrangler.workers.toml`、`scripts/build-pages.mjs` |
| 健康检查/验证 | 脚本内 curl 3001 + 经 nginx curl 80 | `pnpm test`、`scripts/route-matrix.mjs` |

---

## 五、容易踩的坑

- **名字会骗人**：`apps/isee-china` 最新提交（9613e74）已经把站点内容切成英文了，标题是「iSee - AI Agent for Everyday Office Work」；`apps/isee-international` 反而是另一套基于 Paseo 的国际站（下载链接指向 `github.com/getpaseo/paseo`）。别按目录名猜哪个是哪个，以部署配置为准。
- **3001 别直接对外**：`deploy-website.sh` 里绑的是 `127.0.0.1:3001`，只给健康检查用。老容器是 `0.0.0.0:3001`，跑一次新脚本会收紧。
- **重建容器后 nginx 必须刷新**：脚本的 `verify_via_nginx` 已经兜底 reload，但如果是手动 `docker rm/run`，记得 `docker exec isee-nginx nginx -s reload`，否则 upstream 缓存旧 IP 会 502。
- **国际站两份 wrangler 配置要同步改**：`compatibility_date` 或 `flags` 不一致，测试直接挂。
- **Pages 和 Workers 的构建产物会互相踩**：`pnpm build` 会写 `.wrangler/deploy/config.json`，`build:pages` 会删它。切换目标前重跑对应的 build 命令。

---

## 六、仓库里确认不了、需要找人的

1. 国际站现在实际用的 Cloudflare 域名（`*.workers.dev` / `*.pages.dev` 的具体值，或有没有绑自定义域名）——仓库没有 `routes` / `zone` 配置，只能看 Cloudflare 后台。
2. `www.isee.ai` 是不是国际站的正式域名——只在法务文本里出现过。
3. `47.99.95.103` 的 443（`iseedev.com`）那层 nginx 归谁管——主产品仓的文档写的是「仓外，待核验」。
