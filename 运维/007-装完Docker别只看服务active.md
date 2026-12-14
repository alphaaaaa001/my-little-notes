# 装完 Docker 别只看服务 active

## 症状

Debian 上装 Docker，为了避开一堆没用的依赖，用了 `--no-install-recommends`。

装完 `systemctl is-active docker` 显示 `active`，但敲 `docker` 直接 `command not found`。

## 为什么

Debian 把 Docker 拆成了两个包：

- `docker.io` —— 只有 daemon
- `docker-cli` —— 命令行客户端，**被放在 Recommends 里**

`--no-install-recommends` 正好把它一起挡在外面了。

所以服务在跑，客户端不在。

## 解法

```bash
# 先确认缺的是什么
dpkg -L docker.io | head

# 补上客户端
apt install docker-cli
```

## 记住

> **那个参数不是免费的：它能帮你省掉一堆垃圾依赖，也可能顺手把"看起来只是推荐、其实必需"的东西挡掉。装完得验一遍命令本身能不能跑，不能只看服务是不是 active。**

---

## 我自己的说法（讲给人听用）

在阿里的 Debian 装 Docker 的时候，为了避开一堆没用的依赖，我用了 `--no-install-recommends`。装完 `systemctl is-active docker` 显示 active，但敲 `docker` 直接 command not found。查 `dpkg -L docker.io` 才发现，Debian 把 Docker 拆成了两个包：`docker.io` 只有 daemon，命令行客户端单独叫 `docker-cli`，被放在 Recommends 里——`--no-install-recommends` 正好把它一起挡在外面了。所以那个参数不是免费的：它能帮你省掉一堆垃圾依赖，也可能顺手把"看起来只是推荐、其实必需"的东西挡掉，装完得验一遍命令本身能不能跑，不能只看服务是不是 active。
