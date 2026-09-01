# Clash bundle generator

这个目录里的脚本会从你的 Clash 订阅链接下载原始配置，然后重组为一个顶层更精简的配置集，结构上接近你给的 `example.yaml`：顶层只保留基础设置、`proxy-providers`、`proxy-groups`、`rule-providers` 和少量规则，真正的节点和规则内容放进独立文件里。

## 输出文件

- `dist/managed.yaml`：最终给 Clash 订阅使用的顶层配置
- `dist/proxy-providers/my-subscription.yaml`：节点 provider 文件
- `dist/ruleset/source-direct.yaml`：原始配置里直连规则的规则集
- `dist/ruleset/source-proxy.yaml`：原始配置里代理规则的规则集
- `dist/ruleset/custom-direct.yaml`：你自定义的直连规则集
- `dist/ruleset/custom-proxy.yaml`：你自定义的代理规则集
- `dist/source-rules-direct.yaml`：从原始订阅拆出的直连规则明细
- `dist/source-rules-proxy.yaml`：从原始订阅拆出的代理规则明细
- `dist/custom-rules.txt`：你自己的自定义规则源文件
- `dist/base.yaml`：从原始订阅中保留下来的基础配置
- `dist/subscription-userinfo.txt`：从订阅响应头 `Subscription-Userinfo` 提取的流量/到期等信息（仅在服务端返回该头部时生成）
- `dist/subscription-userinfo.conf`：供 nginx 注入 `Subscription-Userinfo` 响应头的 include 片段（由 `execme.sh` 部署到 nginx 并重载）
- `dist/build-info.json`：本次生成的摘要信息

## 用法

先安装依赖：

```bash
/usr/bin/python -m pip install -r requirements.txt
```

然后复制 [.env.example](.env.example) 为 `.env`，按你的服务器地址修改其中的值。脚本默认会读取当前目录下的 `.env` 文件，所以平时直接运行即可：

```bash
/usr/bin/python clash_bundle.py
```

如果你想临时覆盖某个值，也可以继续传命令行参数，例如：

```bash
/usr/bin/python clash_bundle.py --public-base-url https://your-domain.example/clash
```

第一次运行时，如果 `custom-rules.txt` 不存在，脚本会自动创建一个模板。

## 一键生成并部署（execme.sh）

仓库提供了一个 `execme.sh.example` 一键脚本模板，把「加载 `.env` → 生成配置 → 发布到 Web 目录」串起来：

```bash
cp execme.sh.example execme.sh
chmod +x execme.sh
```

项目目录由脚本自动推断（脚本所在目录即项目根目录），**无需修改**；你只需要改脚本顶部的 `WEB_ROOT` 一个变量：

- `WEB_ROOT=/var/www/clash-config`：托管生成文件的 Web 根目录（对应 `.env` 里的 `PUBLIC_BASE_URL`）。建议让目录名和 URL 前缀一致（这里都是 `clash-config`）

执行：

```bash
./execme.sh
```

脚本会依次完成：读取 `.env` 导出环境变量 → 运行 `clash_bundle.py` → 把 `dist/` 的内容同步到 `$WEB_ROOT` 下（文件会直接落在 `/var/www/clash-config/managed.yaml` 这一层，**不会**多套一个 `dist/` 子目录）。

> 目录名和 URL 前缀一致时，nginx 不需要 `alias`，用 `root` 即可：
> ```nginx
> location /clash-config/ {
>     root /var/www;                       # 注意是 /var/www，不是 /var/www/clash-config
>     try_files $uri =404;
>     # Subscription-Userinfo 是动态值，由 execme.sh 生成的 include 片段注入（见下方说明）
>     include /etc/nginx/clash-subscription-userinfo.conf;
>     add_header Subscription-Userinfo $Subscription_Userinfo;
>     add_header Content-Type "application/yaml; charset=utf-8";
>     add_header Cache-Control "no-store, no-cache, must-revalidate";
> }
> ```
>
> `Subscription-Userinfo` 的值每次构建都会变化，无法写死在配置里，所以 `clash_bundle.py` 会额外生成 `dist/subscription-userinfo.conf`（内容形如 `set $subscription_userinfo "upload=...; download=...; ...";`），`execme.sh` 会把它复制到上面的 `include` 路径并执行 `nginx -s reload`。若手动部署，请保证该文件存在于 nginx 服务器上，或删除对应的 `include` 行。
>
> 注意：`Content-Type: application/yaml` 会作用于 `/clash-config/` 下所有文件（包括 `build-info.json` 等），如只需对订阅文件生效，可拆分更细的 `location`。

> 如果服务器上没有 `rsync`，把脚本里那行 `rsync -a --delete ...` 换成：
> ```bash
> rm -rf "$WEB_ROOT"/* && cp -r "$SCRIPT_DIR/dist/." "$WEB_ROOT/"
> ```

## 定时运行

可以让 `cron` 定时执行 `execme.sh`，例如每 6 小时执行一次：

```cron
0 */6 * * * <PROJECT_DIR>/execme.sh >> <PROJECT_DIR>/logs 2>&1
```

把 `<PROJECT_DIR>` 换成 `execme.sh` 实际所在的目录即可（脚本会自动推断项目根目录，所以 cron 里只要写对脚本本身的位置就行）。注意：`cron` 环境不会加载交互 shell 的 `PATH`，脚本内部已用绝对路径调用 `/usr/bin/python`，所以 cron 里 `execme.sh` 要写绝对路径；`execme.sh` 需要可执行权限（`chmod +x`）。如果只想重新生成、不部署到 Web 目录，也可以直接运行：

```bash
/usr/bin/python clash_bundle.py
```

## 规则方式

`custom-rules.txt` 里的规则建议写成标准 Clash 规则，并明确目标是 `DIRECT` 还是 `PROXY`。脚本会自动把它们分到对应的规则集文件里，再由顶层 `managed.yaml` 用 `RULE-SET` 引用。
