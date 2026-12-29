---
sidebar_position: 1
---

# Buildroot 1.1

## v1.1.1 更新说明

发布日期：2026-12-29

对比 1.0，1.1 修复了若干问题，并提供了全新的内核分支 k3-br-v1.1.y，包含了每一笔修改。

### 主要更新
- kernel 基线升级到 6.18.58，opensbi基线升级到 v1.9
- 支持 perf 的 SpacemiT K3 / K3 A100 事件与 raw 事件 CPU 类型标签
- 修复 DP 显示异步电源管理导致的点亮异常
- 修复 QSPI 引脚上下拉与 BROM 一致性问题
- 修复第二启动介质为USB时，板子插入USB设备烧录速度异常问题
- 修复opesnbi debian 安装脚本未上报固件写入失败的问题
