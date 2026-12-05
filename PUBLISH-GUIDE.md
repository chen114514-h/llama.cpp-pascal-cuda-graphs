# 发布到 GitHub 指南

本文档说明如何把 `cuda-graphs-pascal` 这套东西发布成 GitHub 仓库。提供两种方案，**新手直接看方案 A**。

---

## 先搞清楚：你手上有两样东西

| 内容 | 位置 | 大小 | 用途 |
|---|---|---|---|
| 文档包 | 当前文件夹（8 个文件） | 约 320 KB | 说明、补丁、清单、许可证 |
| 完整源码 | `E:\llama-cg` | 约 0.18 GB | 改好的 llama.cpp 全量代码，可编译 |

绝大多数人发开源补丁，**只需要方案 A**。方案 B 适合想让别人直接 clone 就编译的情况。

---

## 方案 A：发布"补丁 + 文档"包（推荐）

仓库里只有说明文档、补丁文件和一个被改动的源文件，几百 KB，几分钟传完。

### A-1 网页上传（最简单，推荐）

**第 1 步：新建仓库**

1. 打开 <https://github.com/new>
2. 填写：

| 字段 | 值 |
|---|---|
| Repository name | `llama.cpp-pascal-cuda-graphs` |
| Description | `Unlock CUDA Graphs on Pascal (GTX 1080/1070/1060, sm_61) for llama.cpp. One-line patch, +39.8% MoE decode.` |
| 可见性 | **Public** |
| Add a README file | **不要勾选** |
| Add .gitignore | **None** |
| Choose a license | **None**（我们已有 LICENSE 文件） |

3. 点 **Create repository**

**第 2 步：上传文件**

1. 在新仓库页面找到 **uploading an existing file** 链接并点击
2. 打开资源管理器，进入：
   `C:\Users\Administrator\Doubao\chats\2026-11-22\new-chat\cuda-graphs-pascal`
3. **全选 8 个文件**，直接拖进浏览器上传区
4. 下方 Commit changes 的说明填：`CUDA Graphs for Pascal (sm_61): one-line patch + docs`
5. 点 **Commit changes**

**第 3 步：打标签（让仓库更好被搜到）**

1. 进入仓库首页，右侧 **About** 旁边的齿轮图标
2. Description 里粘上面的描述
3. Topics 依次填入：
   ```
   llama-cpp  cuda-graphs  pascal  sm-61  gtx-1080  gtx-1070  local-llm  moe  quantization  windows  cuda  gguf
   ```

> 提示：`.gitignore` 是隐藏文件，资源管理器默认看不到。上传前先在「查看」里勾上「隐藏的项目」。

### A-2 命令行上传

```powershell
cd "C:\Users\Administrator\Doubao\chats\2026-11-22\new-chat\cuda-graphs-pascal"

git init
git add .
git commit -m "CUDA Graphs for Pascal (sm_61): one-line patch + docs"
git branch -M main
git remote add origin https://github.com/chen114514-h/llama.cpp-pascal-cuda-graphs.git
git push -u origin main
```

**首次 push 会要求登录，注意：GitHub 早已不支持账号密码，必须用 Token。**

生成 Token 的步骤：

1. GitHub 右上角头像 → **Settings**
2. 左侧拉到底 → **Developer settings**
3. **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**
4. Note 填 `push`，Expiration 选 30 days，勾选 **`repo`** 这一项
5. 点 **Generate token**，**复制那串 `ghp_` 开头的字符**（只显示一次，关掉就看不到了）
6. 回到命令行，Username 填 `chen114514-h`，Password 粘贴 Token

---

## 方案 B：发布完整 fork（能编译）

```powershell
cd E:\llama-cg

# 1. 先把原来的 upstream 改名，避免 push 到官方仓库
git remote rename origin upstream

# 2. 补全历史（当前是 shallow clone，只有 1 个 commit）
git fetch --unshallow upstream

# 3. 加上你自己的仓库地址
git remote add origin https://github.com/chen114514-h/你的仓库名.git

# 4. 推送当前分支
git push -u origin graphs-pascal
```

**为什么必须先 `--unshallow`**：现在的 `E:\llama-cg` 是浅克隆，只有 1 个提交记录。直接 push 上去，别人看到的历史就是"这一个提交凭空包含了整个 llama.cpp"，非常难看。补全历史后才是一条正常的从上游分叉出来的线。

**注意**：完整 fork 有 0.18 GB，第一次 push 会比较慢，属正常。

---

## 方案 C：传预编译二进制（可选，进阶）

编译好的 `llama-server.exe` 有几十 MB，**不能直接进仓库**，要走 Releases：

1. 仓库首页右侧 → **Releases** → **Draft a new release**
2. **Choose a tag** 输入 `v1.0.0` → 点 **Create new tag**
3. Release title 填 `v1.0.0 — Windows x64 + CUDA 12.6`
4. 把 `E:\llama-cg-bin` 打包成 zip（含 exe 与所有 dll），拖进附件框
5. 点 **Publish release**

---

## 别人怎么用你的补丁

```bash
# 方式一：直接打补丁（已有 llama.cpp 源码的人）
git apply cuda-graphs-pascal-sm61.patch

# 方式二：clone 你的完整 fork 自己编译
git clone https://github.com/chen114514-h/你的仓库名.git
cd 你的仓库名
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release
```

---

## 发布前检查清单

- [ ] 仓库是 Public
- [ ] 首页能正常显示 README（有标题、有代码块、表格没乱）
- [ ] `LICENSE` 文件存在，仓库首页右上角显示 "MIT license"
- [ ] About 里的 Description 已填
- [ ] Topics 已加（至少 5 个）
- [ ] 没有误传模型文件（`.gguf`）或编译产物（`.exe` / `.dll`）
- [ ] README 里的 `E:\...` 本地路径已清掉（别人看不到你的电脑结构）

---

## 几句实话

1. **别把 `E:\llama-cg-bin` 整个传上去**。里面有你的日志（`bench.log`、`srv-*.err.log`）、`models.ini`（含你本机路径）、`mcp.json`，这些属于本机配置，公开会暴露你的目录结构。
2. **仓库名里一定要有 `pascal` 或 `sm61`**。叫 `llama.cpp-cuda` 这种泛名，别人搜 GTX 1080 加速时根本找不到你。
3. **Description 里那句 `+39.8%` 是点击率的关键**，比写十行"enable CUDA graphs"管用。
