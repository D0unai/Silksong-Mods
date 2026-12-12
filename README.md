# 丝之歌 Mod 工坊

适用于 Windows x64 的《空洞骑士：丝之歌》非官方模组管理器。面向 Steam 版，两个首发模组基于 Build 27278562 和 BepInEx 5.4.23.6 构建。

## 下载

[下载管理器 2.0.0](https://github.com/D0unai/Silksong-Mods/releases/download/SilkManager-2.0.0/SilkManager-2.0.0.zip) · [所有发布记录](https://github.com/D0unai/Silksong-Mods/releases)

退出游戏，将压缩包完整解压至独立的可写目录，打开 **SilkManager.exe**。管理器已内置以下两个模组，不必重复下载。已通过原安装器安装的版本会自动识别。无需登录 GitHub。

| 单独下载 | 版本 | 玩法 |
|---|---|---|
| [猎手环取辅助](https://github.com/D0unai/Silksong-Mods/releases/download/RingAssist-6.3.0/RingAssist-6.3.0.zip) | 6.3.0 候选版 | 手动跳斩、空战衔接和拼刀，已释放 F7 / F8 |
| [丝之乱舞与居合](https://github.com/D0unai/Silksong-Mods/releases/download/SilkArts-0.1.0/SilkArts-0.1.0.zip) | 0.1.0 实验版 | F7 启动猎手乱舞，闪避取消。F8 按住纳刀、松开反击 |

**进入有效居合架势后，失手将清空当前丝线。** 首次尝试建议只留少量丝。联装时请先升级或停用 6.3.0 以前的环取，避免背键冲突。

## 使用

- 游戏目录未被识别时，在工坊设置中选择 Hollow Knight Silksong.exe。
- 模组可以分别安装、停用、调校和卸载。通过管理器升级后，可在详情页切换回上一版。保留配置及共享加载器。
- 更新中心按各模组的渠道检查新版本。离线时可导入仓库的签名清单和对应 ZIP。配置方案保存两款工坊模组的参数和启用状态。
- 第三方导入支持单个 BepInEx 5 插件 DLL 或只附文字说明的单 DLL ZIP。仅启用已确认来源的插件。
- 独立安装模组时选择对应 Release 的 ZIP 附件，完整解压，打开 Setup.exe。不要选择 GitHub 自动生成的仓库快照。

## 验证范围

已验证隔离目录中的安装、回退、配置切换、更新校验和管理器进程替换。两个模组的实战表现仍需在具体游戏环境中验证。管理器签名清单用于校验下载，Windows 可执行文件没有发行商代码签名。第三方运行库许可及相应源码见各模组包内的 Notices 目录。
