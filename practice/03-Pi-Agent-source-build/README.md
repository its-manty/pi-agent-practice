# 实践课3：Pi Agent源码安装与编译

- 姓名：李艺淼
- 学号：202430224081
- 小组：Team-Kawhi

## 一、检查开发工具（S1）

Node.js：v24.14.0；npm：11.9.0；Git：2.55.0.windows.2。

![S1 开发工具版本](images/S1-开发工具版本.png)

## 二、确认源码来源和版本（S2）

沿用第二次实践课下载的小组仓库，无需重新 Clone。

- 本地目录：`D:\05_projects\OpenSource\pi-hunnu-2026`
- 仓库：https://github.com/Team-Kawhi/pi-hunnu-2026
- 分支：`main`
- Commit：`c3cc91632d0a1950fb122605b190233f2aa0006e`

![S2 源码来源与版本](images/S2-源码来源与版本.png)

## 三、阅读项目配置（S3）

Node.js 版本要求由根目录 `package.json` 的 `engines.node` 指定，为 `>=22.19.0`，本机版本满足要求。

![S3 Node.js 版本要求](images/S3-Node版本要求.png)

`npm run build` 从根目录 `package.json` 的 `scripts.build` 读取命令，依次执行各子包的构建脚本。项目使用 npm workspaces 管理多个子包，因此在根目录安装依赖和构建。

![S3 构建脚本](images/S3-构建脚本.png)

## 四、安装依赖（S4）

```powershell
npm install --ignore-scripts
echo $LASTEXITCODE
```

根据 `package.json` 和 `package-lock.json` 安装项目依赖，在本地 `node_modules` 中建立依赖并关联工作区子包。`--ignore-scripts` 跳过安装阶段自动执行的脚本。

新增 335 个软件包，退出码为 `0`，安装成功。

![S4 依赖安装结果](images/S4-依赖安装结果.png)

## 五、本地编译与验证（S5）

```powershell
npm run build
echo $LASTEXITCODE
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

构建退出码为 `0`，入口文件检查结果为 `True`，版本为 `1.5.2`，说明构建成功且产物可以运行。

![S5 编译与产物验证](images/S5-编译与产物验证.png)

## 六、启动本地源码并完成会话（S6）

```powershell
.\pi-test.bat --version
.\pi-test.bat
```

版本为 `1.5.2`，使用 `deepseek-v4-pro` 模型完成中文问答。

![S6 本地源码启动](images/S6-本地源码启动.png)

![S6 模型会话](images/S6-模型会话.png)

通过仓库内的 `pi-test.bat` 启动源码入口 `packages/coding-agent/src/cli.ts`，而不是全局 `pi` 命令，确保运行的是本地源码版本。源码入口适合开发调试，`dist/bundle/cli.js` 适合运行和验证编译产物。

## 七、遇到的困难及处理过程

安装依赖时出现以下问题：

- `Unknown project config`：npm 不识别部分项目配置项，但未阻止安装。
- 安全审计报告 6 个漏洞（5 个高危、1 个严重）。为避免改变项目依赖版本，没有执行 `npm audit fix --force`，漏洞尚未修复。
- 安装后 `git status --short` 显示 `M package-lock.json`，锁文件可能因依赖安装发生变化。

通过检查安装退出码 `0`，确认上述警告未导致安装失败；随后继续构建，构建退出码同样为 `0`，本地 Pi 启动及模型会话均成功。未遇到阻断构建的错误，无需额外修复。

相关截图见 S2、S4、S5 和 S6。
