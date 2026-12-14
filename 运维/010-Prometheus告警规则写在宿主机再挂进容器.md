# Prometheus 告警规则写在宿主机，再挂进容器

## 症状

想给 Prometheus 加告警规则，但它是容器里的——进容器改文件，下次重建就没了。

## 为什么

容器是无状态的：**规则文件写在宿主机，整个目录挂进去**，容器重建也不丢；`prometheus.yml` 里的 `rule_files` 指向的是**容器内**的路径。

## 解法

```bash
# 宿主机上放规则
mkdir -p /opt/monitoring/prometheus/conf
cat > /opt/monitoring/prometheus/conf/alerts.yml <<'EOF'
groups:
  - name: basic
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.instance }} 挂了"
EOF
```

```yaml
# /opt/monitoring/prometheus/conf/prometheus.yml
rule_files:
  - /etc/prometheus/alerts.yml   # 容器内路径，不是宿主机路径
```

```bash
docker run -d --name prometheus \
  --web.enable-lifecycle \
  -v /opt/monitoring/prometheus/conf:/etc/prometheus \
  -v /opt/monitoring/prometheus/data:/prometheus \
  prom/prometheus
```

改完规则热加载：

```bash
curl -X POST http://127.0.0.1:9090/-/reload
```

（没有 `--web.enable-lifecycle` 时用 `docker kill -s HUP prometheus`。）

## 记住

> **规则文件写在宿主机、整个目录挂进容器、`rule_files` 指容器内路径；容器必须带 `--web.enable-lifecycle`，改完 `curl -X POST :9090/-/reload` 才生效——不带它，加规则就得重启容器。**

热加载是这条的关键：告警规则是**要反复调**的东西（阈值、for 时长、表达式），每次改完都重启容器，配置就没法好好调。

---

## 我自己的说法（讲给人听用）

普罗米修斯告警文件先写在宿主机的一个文件夹，然后把那个文件夹 `docker run -v` 挂载进容器里面：`-v /opt/monitoring/prometheus/conf:/etc/prometheus`，`prometheus.yml` 里面的 `rule_files` 指向挂载的那个文件夹。改完 reload 一下，规则就生效了。
