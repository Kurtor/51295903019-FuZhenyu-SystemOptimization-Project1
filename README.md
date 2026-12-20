# Docker 运行说明

在支持 `linux/arm64` 的 Docker 环境中，[下载镜像](https://github.com/Kurtor/51295903019-FuZhenyu-SystemOptimization-Project1/releases/download/docker-arm64/bolt-adrp-arm64.tar.gz) 并进入文件所在目录。首次运行前导入镜像。

```bash
docker load -i bolt-adrp-arm64.tar.gz
```

导入后，任选一种方式运行。

## 仅做功能检查

```bash
docker run --rm --network=none --read-only \
  --tmpfs /tmp:exec,size=384m bolt-adrp:arm64
```

看到 `All checks passed.` 表示 21 组功能检查全部通过。

## 运行功能检查和性能测试

```bash
docker run --rm --network=none --read-only \
  --tmpfs /tmp:exec,size=384m bolt-adrp:arm64 --pairs 60
```

功能检查通过后，脚本会对 13 种负载各做 60 次配对测量，比较关闭和开启优化时的 CPU 用时与实际经过时间。
