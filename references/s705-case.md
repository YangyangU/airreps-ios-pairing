# AB1571AM / S705 双耳升级实测

| 项目 | 实测 |
| --- | --- |
| 蓝牙显示名 | `cc ultimate` |
| FlyCC 显示 | `AB1571AM`，后缀 `SW` |
| 固件分支 | `S705`，由 FlyCC 下载目录确认 |
| 安卓工具 | FlyCC `2.0.35`，包名 `com.airoha.twshelper` |
| 主副耳原版本 | 均为 `V310.1.705.52` |
| 主副耳升级后回读 | 均为 `V310.1.705.59` |
| iPhone 复测 | 尚无实测结果 |

## FlyCC 操作记录

1. 安卓系统配对成功后，耳机曾主动断开。将双耳取出并重连后，FlyCC 才读取到芯片及 `SW` 后缀。
2. 在「帮助 → 产品固件升级 → 查询更新」读取主副耳的原版本和电量。FlyCC 自动下载了 `S705 / AB1571AM` 对应的 `.59` 包，更新说明包含「增加对新系统的适配」。需要核对候选版本时，可用 ADB 查看 FlyCC 在安卓共享存储下的 OTA 元数据。目录结构是本次实测观察，可能随 App 版本变化。

   ```sh
   adb shell 'find /sdcard/Android/data/com.airoha.twshelper/files/AB157xFota -name update_info -print'
   adb shell 'cat /sdcard/Android/data/com.airoha.twshelper/files/AB157xFota/S705/AB1571AM/update_info'
   ```

3. FlyCC 下载完成后通过「更新固件」执行 OTA。刷写进度结束后，界面在「重置设备中」停留了约两分钟，仍显示旧版本。安卓蓝牙已观察到耳机断开、重启后重新连入，随后重新打开 FlyCC 并查询，确认主副耳均为 `.59`，App 显示「当前已是最新固件」。
4. 上述结果仅覆盖这副 `S705 / AB1571AM / SW` 耳机的 OTA 和双耳回读。是否恢复 iPhone 配对需要在目标 iPhone 上实测。 [FlyCC 社区指南](https://airpodsreplicas.com/articles/flycc-app-guide)
