# 红果短剧去广告 · Shadowrocket

适用于 iPhone 上的 Shadowrocket（小火箭）。模块包含 21 条原始规则和 4 条插播补丁，共 25 条。只做域名拦截，无需安装证书或开启 HTTPS 解密。

## 模块直链

```text
https://raw.githubusercontent.com/dushitin/hongguo-shadowrocket/main/hg.module
```

## 安装

1. 复制上面的链接，在小火箭里打开「配置」→「模块」，点右上角的「＋」。
2. 粘贴链接，下载并启用「红果短剧去广告 · 含插播补丁」。已使用旧合并版或独立插播补丁时，停用旧模块，保留这一份即可。
3. 在首页把「全局路由」设为「配置」，断开并重新连接小火箭。
4. 从后台彻底退出红果短剧，再打开试播。

## 使用说明

- 模块按域名生效，其他应用访问同一域名时也会受到影响。若正片无法加载或其他应用出现异常，请停用模块并重连。
- 部分缓存广告、信息流广告和倒计时仍可能出现。实际效果取决于应用版本和广告投放方式。
- 上面的直链指向主分支。需要保留首版时可使用[固定版本直链](https://raw.githubusercontent.com/dushitin/hongguo-shadowrocket/e9fa7ece4acce647e39caf50c8101f620efa631d/hg.module)。

## 来源与许可

原始 21 条规则来自 [alanbulan/hongguo-shadowrocket](https://github.com/alanbulan/hongguo-shadowrocket/tree/a0e2811820e4e82c7a6379816a09ef339c1b0271)。本版参考 [shanyucode 的更新](https://github.com/shanyucode/shadowrocket-modules/commit/846cac3d9023c9f4467525215c63d1411b5f188d)，增加了 `ads3` 和 `ads5` 的 `hl`、`lq` 四条精确域名规则。

[模块源码](hg.module) · [GPL-3.0-only](LICENSE)
