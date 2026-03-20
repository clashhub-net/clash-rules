# Clash 规则集

<p align="center">
  <img src="https://img.shields.io/github/stars/clashhub-net/clash-rules?style=social" alt="stars">
  <img src="https://img.shields.io/github/forks/clashhub-net/clash-rules?style=social" alt="forks">
  <img src="https://img.shields.io/github/last-commit/clashhub-net/clash-rules" alt="last commit">
  <img src="https://img.shields.io/github/license/clashhub-net/clash-rules" alt="license">
</p>

> 🛡️ 开箱即用的 Clash 规则集 - 广告拦截 + 流媒体解锁 + 国内直连

简体中文 | [English](README_EN.md)

---

## ✨ 功能特点

| 功能 | 说明 |
|------|------|
| 🚫 广告拦截 | 屏蔽常见广告域名 |
| 🎬 流媒体解锁 | Netflix/YouTube/TikTok/Spotify/Disney+ 等流媒体分流 |
| 🇨🇳 国内直连 | 国内网站直连，节省流量 |
| 🔄 自动更新 | 支持定时自动更新规则 |
| ⚡ 多客户端兼容 | CFW / Clash Verge / ClashX 等主流客户端 |

---

## 📦 规则列表

| 规则文件 | 说明 | 使用场景 |
|----------|------|----------|
| eject.txt | 广告拦截 | 去广告 |
| proxy.txt | 代理域名 | 需要代理的网站 |
| direct.txt | 直连域名 | 国内网站 |
| cncidr.txt | 中国 IP 段 | 国内 IP 直连 |

---

## 🚀 使用方法

### Clash for Windows

1. 打开配置文件
2. 添加 ule-providers 配置
3. 在 ules 中引用

### 📝 配置示例

`yaml
rule-providers:
  reject:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/clashhub-net/clash-rules@main/reject.txt"
    path: ./ruleset/reject.yaml
    interval: 86400

  direct:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/clashhub-net/clash-rules@main/direct.txt"
    path: ./ruleset/direct.yaml
    interval: 86400

  cncidr:
    type: http
    behavior: ipcidr
    url: "https://cdn.jsdelivr.net/gh/clashhub-net/clash-rules@main/cncidr.txt"
    path: ./ruleset/cncidr.yaml
    interval: 86400

rules:
  - RULE-SET,reject,REJECT
  - RULE-SET,direct,DIRECT
  - RULE-SET,cncidr,DIRECT
  - MATCH,Proxy
`

### 📱 其他客户端

| 客户端 | 配置方式 |
|--------|----------|
| Clash Verge Rev | 同 CFW |
| ClashX / ClashX Pro | 同 CFW |
| Clash for Android | 导入配置文件 |
| OpenClash | 在「覆写设置」中添加 |

---

## 📖 规则说明

| 规则策略 | 说明 |
|----------|------|
| REJECT | 拒绝连接（广告拦截） |
| PROXY | 走代理 |
| DIRECT | 直连 |
| GEOIP,CN | 中国 IP 直连 |

---

## 🔗 相关链接

| 资源 | 链接 |
|------|------|
| ClashHub 论坛 | [bbs.clashhub.net](https://bbs.clashhub.net) |
| ClashVIP 导航 | [nav.clashvip.net](https://nav.clashvip.net) |
| Clash 下载 | [clash-for-windows.net](https://clash-for-windows.net) |
| ClashHub 主站 | [clashhub.net](https://clashhub.net) |

---

## 🔄 更新日志

查看 [Releases](https://github.com/clashhub-net/clash-rules/releases) 获取最新更新。

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

- 🐛 发现问题？[提交 Issue](https://github.com/clashhub-net/clash-rules/issues)
- 💡 有建议？[参与讨论](https://github.com/clashhub-net/clash-rules/discussions)
- ⭐ 觉得有用？点个 Star 支持一下！

---

## 📄 License

MIT License

---

<p align="center">Made with ❤️ by <a href="https://github.com/clashhub-net">ClashHub</a></p>