# MacBook F5 听写键改造：映射为 fn+a

## 目标

MacBook 内置键盘的 F5 麦克风键默认触发 Apple 听写，现改为发送 `fn+a`，用于启动微信输入法的 AI 录音笔。

## 调研

### 系统层限制

F5 麦克风键在硬件层发出 Apple 私有 HID 用法，macOS 将其映射为 Consumer 的 `voice_command`（听写）。系统设置中：

- 「键盘 > 键盘快捷键 > 听写」只能改听写快捷键（按两下 Fn / Control 等）或关闭听写，不能把 F5 映射成其他功能。
- 「将 F1、F2 等键用作标准功能键」可让 F5 变回普通 F5，但会同时改变整排功能键的行为。

因此需要第三方工具在 HID 驱动层拦截 F5。

### 候选方案对比

| 方案 | 原理 | 常驻内存 | 空闲 CPU | 捕获 F5 | 发送 fn+a | 结论 |
| --- | --- | --- | --- | --- | --- | --- |
| Karabiner-Elements | DriverKit 虚拟 HID 设备 | 约 40–80 MB | 接近 0% | 支持 | 支持 | 选用 |
| Hammerspoon | CGEventTap + Lua | 约 80–150 MB | 约 0.1% | 对 Apple 私有键不稳定 | 支持 | 备选 |
| hidutil | 系统自带 HID 映射 | 0 | 0 | 部分支持 | 不支持组合键 | 不满足 |
| 自写 IOKit 程序 | IOHIDManager + CGEvent | 约 5–10 MB | 接近 0% | 支持 | 支持 | 开发维护成本高 |

Karabiner-Elements 是唯一同时满足「稳定捕获 F5」「发送组合键」「开源且持续维护」的方案，资源占用在可接受范围内。

### 版本与兼容性

- Karabiner-Elements 17.0.0
- 支持 macOS 13 Ventura 至 macOS 27，Intel 与 Apple Silicon 均支持
- 当前系统：macOS 15.8.1 (24H32)

## 安装

```bash
brew install --cask karabiner-elements
```

安装后完成以下授权：

1. 「系统设置 > 隐私与安全性 > 输入监控」：勾选 `karabiner_grabber`、`karabiner_observer`。
2. 「系统设置 > 通用 > 登录项与扩展 > 扩展」：启用 `org.pqrs.Karabiner-DriverKit-VirtualHIDDevice`。
3. 重启 Karabiner-Elements，确认菜单栏图标正常。

## 配置

### 原理

F5 在事件层有两种表示：物理按键的 `key_code: f5` 和系统听写事件 `consumer_key_code: dictation`。规则同时匹配两者，统一改写为 `fn + a`，避免依赖 Karabiner 内部 fn_function_keys 的处理顺序。

### 配置文件

`f5-to-fn-a.json`：

```json
{
  "title": "F5 Dictation to fn+a",
  "rules": [
    {
      "description": "F5 dictation key -> fn+a (WeType AI recorder)",
      "manipulators": [
        {
          "type": "basic",
          "from": {
            "key_code": "f5",
            "modifiers": { "optional": ["any"] }
          },
          "to": [
            { "key_code": "a", "modifiers": ["fn"] }
          ]
        },
        {
          "type": "basic",
          "from": {
            "consumer_key_code": "dictation",
            "modifiers": { "optional": ["any"] }
          },
          "to": [
            { "key_code": "a", "modifiers": ["fn"] }
          ]
        }
      ]
    }
  ]
}
```

### 生效方式

1. 将 `f5-to-fn-a.json` 复制到 `~/.config/karabiner/assets/complex_modifications/`。
2. 打开 Karabiner-Elements > Complex Modifications > Add rule，启用「F5 dictation key -> fn+a (WeType AI recorder)」。
3. 用 Karabiner-EventViewer 确认按 F5 时输出为 `fn + a`。

## 验证

已完成实测：按 F5 可唤起微信输入法 AI 录音笔，系统听写不再触发。用 Karabiner-EventViewer 可确认输入事件被改写为 `fn + a`。

## 资源占用

实测（macOS 15.8.1，Karabiner 17.0.0，设置窗口打开时）：

| 进程 | RSS |
| --- | --- |
| Karabiner-Core-Service ×2 | 约 21 MB |
| Karabiner-Console-User-Server | 约 14 MB |
| Karabiner-VirtualHIDDevice-Daemon | 约 3 MB |
| DriverKit 扩展 | 约 1 MB |
| 合计（设置窗口关闭） | 约 38 MB |

打开 Karabiner 设置窗口时 GUI 进程额外占用约 50 MB，关闭后释放。空闲 CPU 接近 0%。

## 回滚

1. Karabiner-Elements > Complex Modifications，停用对应规则。
2. 或退出 Karabiner-Elements，F5 恢复系统听写行为。
3. 完全卸载：`brew uninstall --cask karabiner-elements`，并在系统设置中移除输入监控授权。

## 备注

- 微信输入法 3.0.3 的语音 PTT 默认绑定长按 fn；AI 录音笔实测由 `fn+a` 唤起。
- 若需要「按住 F5 说话、松开结束」，把 `to` 改为 `to_if_held_down` + `to_after_key_up` 的按住映射，而不是单次按键。
