# ssquantdata 0.1.6 使用说明

[PyPI 0.1.6](https://pypi.org/project/ssquantdata/0.1.6/) 于 2026-12-09 发布，与 **SSQuant v0.4.7** 及已上线的 DataServer Route B R4 生产服务端配套。历史查询与策略接口保持向后兼容。

## 安装与升级

在运行 SSQuant 的同一个 Python 环境中执行：

```bash
python -m pip install --upgrade "ssquantdata[async,full]==0.1.6"
python -c "import ssquantdata; print(ssquantdata.__version__)"
```

- `async`：启用原生异步 WebSocket（`AsyncSSQuantDataClient`）
- `full`：启用 pandas / PyArrow DataFrame 与 Parquet 直接物化
- 仅使用同步 HTTP / WS 时可安装 `ssquantdata==0.1.6`

## 与 0.1.4 / 0.1.5 的区别

| 项目 | 0.1.4 / 0.1.5 | 0.1.6 |
| --- | --- | --- |
| WS 令牌到期处理 | 到期前断开重连，再走 `resume_kline_v1` 补发 | 服务端声明 `reauth_v1` 时**连接内主动续期、零断线**（含 5 秒宽限救援与内部控制帧过滤） |
| 遇旧版服务端降级 | 依赖 `resume_kline_v1` 或停止 | 服务端未声明 `reauth_v1` 时自动平滑降级，保持原有安全停流规则 |
| 短暂网络断线恢复 | 服务端支持 `resume_kline_v1` 时按序号核验补发 | 保持不变；无法证明连续性时仍严格停止 |
| 周期别名归一化 | `60M -> 1H`、`D -> 1D`、`W -> 1W` | 新增 `120M -> 2H`、`240M -> 4H` |
| 同步批量历史缓存 | 每次同步批量直接请求服务端 | `history_many(mode="sync")` 仅在区间严格闭合且全部数据源 `status == "ok"` 时启用本地缓存 |

## 生产服务端就绪状态

- 生产 DataServer（Route B R4）已上线支持 `reauth_v1` 连接内续期与 `resume_kline_v1` 断线按序号补发。
- SSQuant v0.4.7 同步升级依赖至 `ssquantdata>=0.1.6,<0.2`，并在 `ssquant/data/sdk_client.py` 中对历史批量缓存增加严格闭区间检查（`_is_strictly_closed_historical`），确保当日或未收线区间不会被误缓存。
- 若遇到超出服务端补发窗口、序号缺口、服务重启、队列溢出或明确鉴权/额度拒绝，实时流仍坚持 fail-closed 明确停止并上报原因，不静默跳过数据。

## 验证摘要

- 发行包已发布至 PyPI（wheel 与 sdist SHA-256 核验一致），在干净隔离环境从公网 PyPI 实测安装通过。
- 263 项 SDK 单元测试 + 32 项 SSQuant v0.4.7 集成测试针对公网 PyPI 安装的 `ssquantdata 0.1.6` 全部通过。
