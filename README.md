# 20396 X4 Pro Briefing Firmware (beta)

XTEINK X4 Pro 固件：中文界面 + 家庭简报模式。基于 ChinesePoint / CrossPoint 改。

## 功能
- 中文界面（459条全译，Settings→System→Language 选「中文」）
- 简报模式：SD卡放 `briefing_url.txt` 后，睡眠显示简报图，定时唤醒连Wi-Fi拉新图再睡
- 无配置文件时完全原版阅读器行为

## 刷机
1. `update.bin` 放 microSD 根目录
2. Settings 里 SD 固件更新，或关机插电按住 Power+左侧往上进卡刷
3. 刷前备份。beta版，自担风险

## 简报配置 briefing_url.txt
```
https://example.com/briefing.bmp
interval_minutes=60
wake_times=07:00,16:00
utc_offset_hours=+10
```
图片 480×800 BMP。

20396-EVERYDAY-FP-20261223-A7
