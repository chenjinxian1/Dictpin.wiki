**中文** | [[English|English-Home]]

# Dictpin Wiki

**Dictpin 是一个小巧的 Windows 桌面听写工具：说话、检查、复制或自动粘贴，然后继续手头的事。**

语音在本机用 SenseVoice 识别，个人词典在本机纠正专有名词，可选的文字整理通过你自己配置的模型服务完成。

![Dictpin 主界面（英文显示模式，演示数据）](https://raw.githubusercontent.com/chenjinxian1/Dictpin/main/docs/images/results.png)

> **当前状态：源码开发版（`0.2.2-dev.32`）。** 还没有经过验证的安装包，需要按 [[安装与构建]] 自行准备运行时和模型。本项目与 Typeless 无官方关联。

## 它能做什么

| 能力 | 说明 |
| --- | --- |
| 本机识别 | SenseVoice int8 + Silero VAD，CPU 运行，不会自动改用云端识别 |
| 个人词典 | 保存正确写法和常见错写，本机替换，可查看、可撤销 |
| 文字整理（可选） | **顺畅**：删口头禅和重复、改口只留最终说法、列举整理成列表；**轻整理**：只补标点和断句 |
| 长听写与追加 | 按停顿分段识别，单次最长 30 分钟；可以在上一稿后继续追加 |
| 恢复 | 取消后 30 秒、识别失败后 5 分钟内，可主动恢复未完成的片段 |
| 安全自动粘贴（可选） | 用快捷键听写结束后粘贴回原输入框；默认关闭，需要你明确开启 |
| 界面语言 | 跟随 Windows 显示语言（中文系统显示中文，其他显示英文），可在设置中更改 |

不在范围内：翻译、问答、扩写、大型历史记录面板。

## 从这里开始

- **第一次使用**：[[安装与构建]] → [[快速上手]]
- **想让文字更通顺**：[[模型服务配置]] → [[文字整理]]
- **想说完直接进输入框**：[[安全自动粘贴]]
- **遇到问题**：[[常见问题与排错]]
- **关心数据去向**：[[隐私与数据]]
- **想参与开发**：[[架构]] → [[开发与贡献]]

## 工作流程

```text
开始听写 → 选定的麦克风 → 本机分段识别
        → 个人词典纠正 → （可选）文字整理
        → 检查 / 编辑 → 复制，或安全自动粘贴
```

## 相关链接

- 源码：[chenjinxian1/Dictpin](https://github.com/chenjinxian1/Dictpin)
- 更新日志：[CHANGELOG.md](https://github.com/chenjinxian1/Dictpin/blob/main/CHANGELOG.md)
- 许可证：项目原创代码与素材采用 [MIT](https://github.com/chenjinxian1/Dictpin/blob/main/LICENSE)；第三方组件见 [THIRD_PARTY_NOTICES.md](https://github.com/chenjinxian1/Dictpin/blob/main/THIRD_PARTY_NOTICES.md)
