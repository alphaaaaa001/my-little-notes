# 容器 OOM 有三种死法，报错各不一样

**症状**

想亲手造一次 OOM，翻了三次车。三次报错，指着三个不同的层。

## 一、拉不到镜像

```
ImagePullBackOff
... 403 Forbidden
```

**403 不是 404。** 403 是"不许你拿"（不在加速器白名单），404 才是"没有"。

## 二、容器根本没出生

```
RunContainerError
container init was OOM-killed (memory limit too low?)
```

**注意是 `init was OOM-killed`，不是 `OOMKilled`。**

原因：`limits.memory: 64Mi`，却挂了 `emptyDir: {medium: Memory}` 200Mi。
**tmpfs 吃的是同一个 cgroup 限额**——64Mi 的房子里造 200Mi 的仓库，init 阶段就塌。

## 三、终于 OOMKilled

```
Reason: OOMKilled
Exit Code: 137
```

**137 = 128 + 9 = SIGKILL。**

## 解法

- 拉不到：先看 403/404，换集群里已缓存的镜像
- init 就死：`limits.memory` **要大于所有 tmpfs 挂载之和**
- 要真 OOMKilled：去掉卷，纯软件撑内存，limit 压到比实际用量小

## 记住

> **先问一句：它死在哪一层？**
>
> 403 = 没让我进 ／ RunContainerError = 没出生 ／ OOMKilled + 137 = 出生后被杀

---

*2026-12-09 · 跟 sola 一起学 K8s*
