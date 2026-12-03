# 一加 6 常驻服务器省电模式

把设备当无头服务器用时，可以通过 `op6-power` 在「正常桌面」和「超级省电」之间切换。
本文记录设计、实测数据和已知坑。

> 目标场景：设备长期插电、只跑 SSH / Tailscale / 飞书机器人，屏幕基本不看。
> 如需图形界面，保持 `normal` 即可，不要进 eco。

## 1. 两个档位

| 模式 | 停掉的组件 | 桌面 | 屏幕 | 典型收益 |
|---|---|---|---|---|
| `normal` | 无 | 运行 | 正常 | 基准 |
| `eco` | Orbital、PipeWire/WirePlumber、RTKit、ModemManager、NFC | 停止 | 默认关闭，电源键可点亮状态页 | 息屏时约 **-62 mA** |
| `lite` | PipeWire/WirePlumber、RTKit、ModemManager、NFC | 保留 | 正常 | 约 -20~25 mA |

`eco` 是唯一能明显省电的档位；`lite` 适合「想省一点但还要用桌面」的场景。

## 2. 使用

```bash
sudo op6-power eco        # 进入超级省电
sudo op6-power lite       # 轻量省电（保留桌面）
sudo op6-power normal     # 恢复正常
sudo op6-power status     # 查看当前状态
```

开机默认是 `normal`。如需开机自动进 eco：

```bash
sudo op6-power eco --persist     # 写 /etc/op6-power-eco 标记
sudo op6-power normal --persist  # 取消
```

### eco 下的按键

| 操作 | 效果 |
|---|---|
| 短按电源键 | 开/关背光；点亮后 20 秒自动熄灭 |
| 长按音量下键 3 秒 | 退出 eco，恢复 Qt 桌面 |
| 其他 | SSH / 飞书远程操作 |

### 状态页

点亮后由 `op6-screen` 直接通过 DRM/KMS 绘图，每 5 秒刷新，显示：
时间、uptime、电量与电流、温度、WiFi SSID/信号、
`wlan0` / `usb0` / `tailscale0` 的 IPv4 地址、关键服务状态、最近日志。

### 切换过渡

`eco` / `normal` 切换时会先清屏，再由 `op6-splash` 画一帧过渡页：

- 进入 eco：`ONE PLUS 6` / `ECO MODE`
- 回到桌面：`ONE PLUS 6` / `RESTORING`

随后才熄屏或启动 Qt 桌面，避免闪出上一帧残留画面。

## 3. 组成

| 路径 | 作用 |
|---|---|
| `/usr/local/bin/op6-power` | 模式切换入口（eco/lite/normal/status/boot） |
| `/usr/local/bin/op6-screen` | 状态页渲染（DRM dumb buffer + PIL 字体） |
| `/usr/local/bin/op6-splash` | 模式切换过渡页 |
| `/usr/local/bin/op6-fbclear` | 切换前清空 `/dev/fb0`，避免旧画面闪现 |
| `/usr/local/bin/op6-power-resume` | eco 下的按键监听（电源键 / 音量键） |
| `/etc/systemd/system/op6-screen.service` | 状态页常驻服务 |
| `/etc/systemd/system/op6-power-resume.service` | 按键监听服务 |
| `/etc/systemd/system/op6-power-eco.service` | 开机按标记应用 eco |
| `/etc/NetworkManager/conf.d/default-wifi-powersave-on.conf` | `wifi.powersave = 3`（开启 WiFi 省电） |

依赖：`python3-pil`（渲染状态页用的字体位图）。

```bash
sudo apt-get install -y --no-install-recommends python3-pil
```

## 4. 实测数据

采样方式：读取 `bq27411` 的充电电流，各状态稳定后取中位数（120 秒以上）。
该电池计噪声约 ±60 mA，因此只有差值稳定的组才可信。

| 状态 | 电池电流（中位） | 上下文切换 |
|---|---|---|
| normal，桌面亮屏 | ~400~480 mA | 858/s |
| eco，息屏 | ~413~423 mA | **286/s** |
| eco，状态页亮屏 | ~386~408 mA | 382/s |

两次独立测量中，`eco` 息屏比 `normal` 低 **62~63 mA**，约合 2.4%/h。

其他已生效的优化：

- WiFi 省电开启：关闭时充电电流 386 mA，开启后 448 mA，差 **62 mA**
- 状态页 5 秒刷新 + 查询缓存：上下文切换从 860/s 降到 382/s
- 状态页进程平均占用约 0.4% CPU，多显示几行几乎没有额外开销
- eco 下背光亮度降到 180，退出时恢复原值
- 息屏是最大的单项收益（背光 + 显示管线）

> 注意：只要屏幕亮着，背光就是主要开销，eco 的 CPU 优势会被抵消。
> 日常省电的前提是「看完就熄屏」。

## 5. 实现要点与坑

### 5.1 从桌面里切换会杀掉自己

`orbital.service` 是 systemd 服务。如果在 Orbital 的终端里执行 `op6-power eco`，
脚本和 Orbital 处于同一 cgroup，停 Orbital 会连带杀死脚本，表现为「蓝屏卡住」。

解决：`eco`/`lite`/`normal` 通过 `systemd-run` 在独立临时单元里执行。

### 5.2 帧缓冲画不上去

`Orbital` 停止后 CRTC 关闭，直接写 `/dev/fb0` 或 `/dev/tty1` 都不会显示。
必须自行接管 DRM：

1. `DRM_IOCTL_SET_MASTER`
2. `GETRESOURCES` / `GETCONNECTOR` 取当前模式
3. `CREATE_DUMB` + `MAP_DUMB` + `ADDFB`
4. `SETCRTC` 绑定到 DSI 输出

命令号使用 `drm.h` 里的 `0xA0/0xA7/0xB2/0xB3/0xAE/0xA2`（不是 `0x40 + offset`）。

### 5.3 写进显存但屏幕不刷新

这块是命令模式 DSI 面板，写入 dumb buffer 不会自动上屏，每帧必须再发一次
`DRM_IOCTL_MODE_PAGE_FLIP`，否则画面停在第一次 `SETCRTC` 时的内容。

### 5.4 像素格式

必须写 `BGRA` 且 alpha = 255。用 `BGRX`（alpha=0）会导致整屏黑。

### 5.5 触摸失灵

eco 期间直接改 `bl_power` 关屏，可能让 rmi4 触摸控制器状态错乱，回桌面后触摸无效
（Qt 日志会刷 `pointId 0 is missing from current event`）。

解决：`op6-power normal` 在启动 Orbital 前重绑驱动：

```bash
echo 12-0020 > /sys/bus/i2c/drivers/rmi4_i2c/unbind
echo 12-0020 > /sys/bus/i2c/drivers/rmi4_i2c/bind
```

### 5.6 触摸唤醒不可用

Orbital 停止后触摸屏不再上报任何事件（已用原始 evdev 验证，与背光无关），
所以只能用电源键/音量键，不能做「点屏幕唤醒」。

### 5.7 Orbital 自身息屏

Orbital 约 10 秒无操作就 DPMS 息屏，该值写死在应用里，没有配置项。
eco 模式不受它影响，状态页固定 20 秒后自动关背光。

## 6. 与 WiFi 稳定性相关

关闭 WiFi 省电曾用于排查 WCN3990 固件崩溃，但 10 次崩溃全部由
`AP changed bandwidth in beacon` 触发，与省电无关。现在省电保持开启。
固件崩溃问题见 `docs/bugs/oneplus6-wcn3990-crashdump/root-cause.md`。

## 7. 供电建议

设备空闲电流约 300~400 mA，峰值更高。当前使用的充电器 `CURRENT_MAX = 500 mA`，
忙碌时会边充边掉电。建议换 5V/2A 以上的充电头，这比任何软件优化的收益都直接。
