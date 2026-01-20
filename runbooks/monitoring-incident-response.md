- Prometheus 告警: `NodeExporterPortDown` firing
- 现象: Grafana 对应节点数据中断 (No Data)

### 排查步骤
1. **确认状态**: 
   登录 Prometheus UI (http://192.168.56.12:9090/targets)，确认 Target 状态为 DOWN。
   
2. **检查服务 (Layer 7)**:
   SSH 到目标节点 (app/bastion)，执行:
   `systemctl status prometheus-node-exporter`
   
3. **检查防火墙 (Layer 4)**:
   如果服务是 Active 的，检查防火墙日志:
   `sudo ufw status verbose` (应允许 9100)
   `sudo journalctl -k | grep UFW` (查看是否有 Block 记录)

4. **查看服务日志**:
   `sudo journalctl -u prometheus-node-exporter -n 50`

### 恢复操作
- 重启服务: `sudo systemctl restart prometheus-node-exporter`
- 验证: 观察 Prometheus Target 变绿，Grafana 曲线恢复。

---

## 场景 2: DiskUsageHighRoot (磁盘满了)

### 触发条件
- Prometheus 告警: `DiskUsageHighRoot` firing (>85%)

### 排查步骤
1. **定位大文件**:
   SSH 到目标节点，执行:
   `du -ahx / | sort -rh | head -20`
   (找出占用最大的前 20 个文件/目录)

2. **清理策略**:
   - 如果是 `/tmp` 临时文件: 确认无用后删除。
   - 如果是 `/var/log` 日志: 检查 `logrotate` 配置，或清空旧日志 (`> /var/log/syslog`)。

### 恢复操作
- 删除文件后，运行 `df -h /` 确认使用率下降。
- 告警通常会在 1-2 分钟内自动解除 (Resolved)。
