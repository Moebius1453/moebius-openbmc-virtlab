# moebius-openbmc-virtlab

用于在 QEMU Romulus 虚拟环境上开发和测试自定义 OpenBMC D-Bus 服务与监控组件的 Yocto 实验层。

## 目录结构

```text
meta-moebius/
  conf/layer.conf                             Yocto 层配置（moebius-layer，兼容 wrynose / whinlatter）
  recipes-phosphor/images/
    obmc-phosphor-image.bbappend              默认向镜像追加 meminfo、memwatcher
  recipes-moebius/
    meminfo/                                  内存信息 D-Bus 服务
    memwatcher/                               内存波动监听服务
    meminfoweb/                               内存信息扩展服务
    memalarmer/                               内存告警服务
    storageinfo/                              存储容量信息服务
    storagewatcher/                           存储空间监听服务与单元测试
    healthreporter/                           健康状态上报服务
scripts/                                      预留辅助脚本目录
docs/                                         学习记录与开发日志
```

## 接入构建

在 OpenBMC 构建目录的 `conf/bblayers.conf` 中将本仓库的 `meta-moebius` 加入 `BBLAYERS`，即可通过 `bitbake` 单独构建配方或编入 `obmc-phosphor-image`：

```bash
bitbake meminfo
bitbake obmc-phosphor-image
```

如需将其他配方一并打入镜像，可在 `meta-moebius/recipes-phosphor/images/obmc-phosphor-image.bbappend` 的 `IMAGE_INSTALL:append` 中补充对应包名。

## 许可

仓库内自定义层与代码许可证见 [LICENSE](LICENSE) 与 [meta-moebius/COPYING.MIT](meta-moebius/COPYING.MIT)。
