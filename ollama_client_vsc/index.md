[TOC]

---

# Ollama + Cline + VisualStudioCode

---

## Ollama
[Ollama](https://ollama.com/)
[Download Ollama](https://ollama.com/download)

---

## 模块选择

[CanIRun.ai](https://canirun.ai/)
尽管此网站给出了一些推荐，但是在本地部署的时候，还是存在各种硬件不满足的情况。

---

## Cline

[Cline](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev)

---

## 使用内存替换现存
个人电脑的现存可能很小，可以使用内存代替现存来实现。
当然，此种方案只是用于体验，实际运行可能肯卡。

# Ollama 使用内存代替磁盘 配置说明

> 
> 前提：Ollama 没有 “完全禁用磁盘” 的单一开关。推理时模型权重本身就加载到内存 / 显存运行；磁盘主要存放模型文件、KV 缓存、临时文件。“内存代替磁盘” 常见三种需求：模型常驻内存、KV 缓存不落盘、模型文件放在内存盘（ramdisk）。

## 一、模型常驻内存（不自动卸载）

环境变量 `OLLAMA_KEEP_ALIVE`

- `-1`：永久驻留内存，空闲不释放
- `30m`：空闲 30 分钟后卸载（示例）
- 单次 API 请求也可以传 `keep_alive` 覆盖全局配置

```
export OLLAMA_KEEP_ALIVE=-1
ollama serve
```

> 
> systemd 部署：需要写进 service 环境，只在 shell export 不生效。

## 二、关闭 KV 缓存落盘

新版 Ollama 相关环境变量：

- `OLLAMA_KV_CACHE_DISK_SIZE=0`：关闭 KV 缓存写入磁盘
- `OLLAMA_KV_CACHE_DIR`：指定 KV 缓存目录（可指向内存盘）
- `OLLAMA_KV_CACHE_POLICY`：缓存策略，可选 `balanced` / `lean` / `warm`

```
export OLLAMA_KV_CACHE_DISK_SIZE=0
```

## 三、模型存储放到内存盘（ramdisk）

通过 `OLLAMA_MODELS` 修改模型根目录，指向内存盘挂载点。

### Linux tmpfs 示例

```
# 创建挂载目录
sudo mkdir -p /mnt/ollama-ram
# 创建 16G 内存盘，按需调整大小，重启数据丢失
sudo mount -t tmpfs -o size=16G tmpfs /mnt/ollama-ram

# 指定 ollama 模型目录
export OLLAMA_MODELS=/mnt/ollama-ram
ollama serve
```

> 
> 注意：服务运行账号需要读写权限；重启模型会消失，内存容量必须大于模型体积。

### Windows

1. 使用 RAM Disk 工具（ImDisk、SoftPerfect RAM Disk 等）创建内存盘，如 `R:`
2. 设置系统环境变量 `OLLAMA_MODELS=R:\ollama-models`
3. 重启 Ollama 服务；服务进程优先读取**机器级环境变量**，用户变量可能不生效

## 四、临时目录放到内存盘（可选）

```
export OLLAMA_TMPDIR=/mnt/ollama-ram/tmp
```

## 五、区分：Swap 交换分区

Swap 是**磁盘充当内存**，和 ramdisk（内存充当磁盘）是相反方案，不要混淆。

## 配置汇总表

表格

| 目标 | 配置项 |
| --- | --- |
| 模型加载后常驻内存 | `OLLAMA_KEEP_ALIVE=-1` |
| KV 缓存不写入磁盘 | `OLLAMA_KV_CACHE_DISK_SIZE=0` |
| 模型文件存放在内存盘 | `OLLAMA_MODELS=<ramdisk path>` |
| 临时文件放在内存盘 | `OLLAMA_TMPDIR=<ramdisk path>` |
| KV 缓存内存策略 | `OLLAMA_KV_CACHE_POLICY` |

## 重要限制

1. ramdisk 中存放模型，拉取模型时会占用对应大小内存；断电 / 重启全部丢失；
2. Ollama 仍会输出日志、少量状态文件，无法做到完全不访问磁盘；
3. 预估总占用：模型大小 + KV 缓存 + 系统预留内存，防止 OOM。