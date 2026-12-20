# 丝之歌 Mod 工坊

适用于 Windows x64 的《空洞骑士：丝之歌》非官方模组管理器，面向 Steam 版。在工坊内检查更新、调校环取和管理钟心试炼场。

## 下载

[下载管理器 2.4.1](https://github.com/D0unai/Silksong-Mods/releases/download/SilkManager-2.4.1/SilkManager-2.4.1.zip) · [所有发布记录](https://github.com/D0unai/Silksong-Mods/releases)

只更新环取时，先退出游戏，在工坊「我的模组」点「检查更新」，再点环取旁的「更新」。也可点「全部更新」升级已安装且有新版的模组。只更新环取可以沿用旧工坊。要显示「回斩后躲避」滑块，请在「更新中心」将工坊更新并重启到 2.4.1，同时将环取更新到 6.23.8 候选版。

首次使用请完整解压管理器 ZIP 到可写目录，打开 **SilkManager.exe**，检查更新后按需安装。无需登录 GitHub。训练场要求已有 BepInEx 5，环取和丝艺安装包中均有附带。

| 单独下载 | 版本 | 玩法 |
|---|---|---|
| [猎手环取辅助](https://github.com/D0unai/Silksong-Mods/releases/download/RingAssist-6.23.8/RingAssist-6.23.8.zip) | 6.23.8 候选版 | 猎手手动飞针后点 RT，穿到另一边且刀距安全才回斩。下劈可持续前推并按住 RT 或第二下 X。可选收刀后如何躲避。新操作优先，其他纹章不变，无额外免伤 |
| [丝艺兼容更新](https://github.com/D0unai/Silksong-Mods/releases/download/SilkArts-0.4.0/SilkArts-0.4.0.zip) | 0.4.0 | 旧版用户更新后释放 F7、F8 及自定义绑定。没装过丝艺无需安装 |
| [钟心试炼场](https://github.com/D0unai/Silksong-Mods/releases/download/BellheartLab-1.6.0/BellheartLab-1.6.0.zip) | 1.6.0 稳定版 | 44 张人物卡可选 54 场。LT / RT 切场次，LB / RB 翻页。双摇杆或 F11 进出，X 切固定针伤，Y 切玩家无限生命 |

**丝艺的乱舞和精防已移除。** 更新到兼容版后仅保留插件标识，也可以直接卸载。回退至旧丝艺时旧技能与键位恢复。

## 使用

- 游戏目录未被识别时，在工坊设置中选择 Hollow Knight Silksong.exe。
- 钟心试炼场 1.6.0 可在任意能正常休息的长椅旁或坐稳后按双摇杆或 F11 进入。无需先回钟心镇或交念珠，中止和结算会返回出发地点。键盘用 Q / E 切换同卡场次。保留旧版启停状态和配置，避免与原版 Bellheart Arena 重复安装。
- 在「参数与按键」的「常用」或「攻防」调整「回斩后躲避」，保存后重进游戏。**自己躲**保留过身回斩，收刀后由你接手。默认的**仅下劈**允许下劈回斩后在危险时小跳一次。**都帮躲**还允许飞针回斩后，在已松开摇杆和 RT、追兵接近且地面安全时，用掉一次可用的地面冲刺。按住 RT 不补冲。宽肩敌人突然加速时，本版在极端模拟里的接触次数高于 6.23.7，仍需留意走位。
- 环取调校根据已安装版本显示选项。工坊 2.4.1 内置环取 6.22.4 和丝艺兼容更新，检查更新后可升级环取。离线更新时先导入签名清单（工坊、环取和丝艺用 feed.json，训练场用 training.json），再拖入对应的 ZIP。
- 第三方导入支持单个 BepInEx 5 插件 DLL 或只附文字说明的单 DLL ZIP。仅启用已确认来源的插件。
- 独立安装环取或丝艺时选择对应 Release 的 ZIP 附件，完整解压，打开 Setup.exe。不要选择 GitHub 自动生成的仓库快照。

## 验证范围

已验证隔离目录中的安装、回退、配置切换和更新校验。工坊 2.0 至 2.4.0 均通过线上下载 2.4.1 与解包检查。各模组的实战表现仍需在具体游戏环境中验证。管理器签名清单用于校验下载，Windows 可执行文件没有发行商代码签名。第三方运行库许可及相应源码见环取和丝艺包内的 Notices 目录。训练场基于 [HsJohnY 的 Bellheart Arena](https://github.com/HsJohnY/BellheartArena) 制作，MIT 许可保留在训练场 ZIP 的 LICENSE 中。
