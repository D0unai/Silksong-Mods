# 丝之歌 Mod 工坊

适用于 Windows x64 的《空洞骑士：丝之歌》非官方模组管理器，面向 Steam 版。可在工坊内检查和更新环取、丝艺、钟心试炼场。

## 下载

[下载管理器 2.3.0](https://github.com/D0unai/Silksong-Mods/releases/download/SilkManager-2.3.0/SilkManager-2.3.0.zip) · [所有发布记录](https://github.com/D0unai/Silksong-Mods/releases)

已装旧工坊时，退出游戏，打开「更新中心」，点击「检查更新」→「更新并重启」。重启后，在「我的模组」点「全部更新」，只会升级已安装的模组。

首次使用请完整解压管理器 ZIP 到可写目录，打开 **SilkManager.exe**，检查更新后按需安装。无需登录 GitHub。训练场要求已有 BepInEx 5，环取和丝艺安装包中均有附带。

| 单独下载 | 版本 | 玩法 |
|---|---|---|
| [猎手环取辅助](https://github.com/D0unai/Silksong-Mods/releases/download/RingAssist-6.22.4/RingAssist-6.22.4.zip) | 6.22.4 候选版 | 连续下劈果子保留原版输入。AXX 和 AX 冲会先检查落点，AX 冲可反推收势 |
| [丝之乱舞与十字绣精防](https://github.com/D0unai/Silksong-Mods/releases/download/SilkArts-0.3.0/SilkArts-0.3.0.zip) | 0.3.0 实验版 | F7 启动猎手乱舞，F8 按一次防一次 |
| [钟心试炼场](https://github.com/D0unai/Silksong-Mods/releases/download/BellheartLab-1.5.0/BellheartLab-1.5.0.zip) | 1.5.0 稳定版 | 44 张人物卡可选 54 场。LT / RT 切场次，LB / RB 翻页。双摇杆或 F11 进出，X 切固定针伤，Y 切玩家无限生命 |

**丝艺 0.3.0 的 F8 起防消耗 4 格丝，成功回满，失手清空并暂停攻击回丝 1.5 秒。** 联装时请先升级或停用 6.3.0 以前的环取，避免背键冲突。

## 使用

- 游戏目录未被识别时，在工坊设置中选择 Hollow Knight Silksong.exe。
- 钟心试炼场可以在首页直接安装或更新。离线时把 1.5.0 的 ZIP 原样拖入新版工坊即可。键盘用 Q / E 切换同卡场次。已安装适配版保留启停状态和配置，避免与原版 Bellheart Arena 重复安装。首次游戏内解锁会在愿望板确认消耗一枚念珠并保存进度。
- 环取和丝艺可以分别调校、切换方案，在工坊升级后可回退一版。工坊保留两款首发版作离线安装。离线更新时先导入签名清单（工坊、环取和丝艺用 feed.json，训练场用 training.json），再拖入对应的 ZIP。
- 第三方导入支持单个 BepInEx 5 插件 DLL 或只附文字说明的单 DLL ZIP。仅启用已确认来源的插件。
- 独立安装环取或丝艺时选择对应 Release 的 ZIP 附件，完整解压，打开 Setup.exe。不要选择 GitHub 自动生成的仓库快照。

## 验证范围

已验证隔离目录中的安装、回退、配置切换和更新校验。工坊 2.0 至 2.2 均通过线上下载 2.3.0 与解包检查。各模组的实战表现仍需在具体游戏环境中验证。管理器签名清单用于校验下载，Windows 可执行文件没有发行商代码签名。第三方运行库许可及相应源码见环取和丝艺包内的 Notices 目录。训练场基于 [HsJohnY 的 Bellheart Arena](https://github.com/HsJohnY/BellheartArena) 制作，MIT 许可保留在训练场 ZIP 的 LICENSE 中。
