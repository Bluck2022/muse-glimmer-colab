# Muse-Glimmer-1.5-30B-Unlock — Google Colab 一键部署

使用 **Colab Secrets（零弹窗）+ GitHub Release 预编译 `llama-server` + HuggingFace `hf_transfer` + Cloudflare Named Tunnel + 空闲自动关机** 在 Google Colab（推荐 L4 GPU）上一键启动 `isichan-ai/Muse-Glimmer-1.5-30B-Unlock-GGUF`（64K 上下文，`-np 1`，`q8_0` KV 缓存）。

## 特点
- **零弹窗启动**：无需挂载 Google Drive，所有密钥通过 Colab 左侧钥匙图标 **Secrets** 读取。
- **极速冷启动**：预编译好的 CUDA `sm_89`（L4）`llama-server` 二进制托管在 [Releases](https://github.com/Bluck2022/muse-glimmer-colab/releases) 中，其他 GPU 架构自动回退现场编译。
- **固定域名与鉴权**：支持绑定自定义 Cloudflare Tunnel 子域名与 `--api-key` 鉴权。
- **空闲自动关机**：后台守护线程每 60 秒检测 `/metrics` token 计数与 `/slots` 处理状态（忽略 `/health` 探针），连续无推理请求达设定分钟数（默认 `45`）自动释放 Colab GPU 运行时。

## Colab Secrets 配置
在 Colab 左侧 **🔑 密钥（Secrets）** 中添加并开启当前笔记本访问权限：
- `CF_TUNNEL_TOKEN`：Cloudflare Named Tunnel Token（可选；未设置时自动回退临时 `trycloudflare.com` 链接）
- `MUSE_API_KEY`：OpenAI 兼容接口鉴权密钥（可选）

## 说明
本仓库不包含任何模型权重或私密密钥，模型权重启动时直接从 HuggingFace `isichan-ai/Muse-Glimmer-1.5-30B-Unlock-GGUF` 拉取。
