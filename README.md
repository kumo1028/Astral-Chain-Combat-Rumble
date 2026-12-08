# Astral Chain Combat Rumble

震动扩展模组，基于 [《异界锁链》PC 重编译项目](https://github.com/captainj-sparrow/astral-chain-pc-recomp)：为主角武器和雷基恩的攻击添加与出招节奏同步的手柄震动，同时保留游戏原有的震动。即使挥空也能感到挥击——震动跟着出招走，不代表命中或暴击。

> [!IMPORTANT]
> **ROMFS 模组，不是独立程序。** 需要[《异界锁链》PC 重编译版](https://github.com/captainj-sparrow/astral-chain-pc-recomp)，整个文件夹放进游戏的 `mods/` 目录即可。不改游戏本体文件——移出文件夹即彻底卸载。

## English

### What it does

This mod adds combat rumble to the Astral Chain PC recompilation while keeping the game's original rumble. Feedback follows weapon and Legion attacks, so you can feel a swing even when it misses — the pulse follows your moves, not hits or crits.

### Status

v0.2 — the first three hits of the baton's opening four-hit combo are retimed to their attack windows (about 0.17 / 0.17 / 0.27 s), so the pulse lands as the weapon actually swings through instead of at startup. Verified on Steam Deck; Windows untested.

### Verified on Steam Deck

- **Baton:** Each strike in the starting four-hit combo has its own pulse, all aligned to their attack windows. The last pulse lands as the baton thrusts forward.
- **Starting Blaster:** Each shot in the three-burst combo has a short pulse timed to the gunshot.
- **Sword Legion:** Its autonomous triple slash, rising slash and slam have rumble; the spinning slash has four pulses timed to the spin.

Tested with game version `1.0.1` and PC recompilation `1.19.3+fc285fc`, using the Steam Deck's built-in controls and external controllers (DS, DSE). Windows has not been tested.

### Installing

Grab the zip from [Releases](../../releases), then:

1. Quit the game and copy the folder from the zip (e.g. `CombatRumble-v0.2.0`, it can be renamed) into the game's `mods` directory — the path should be `mods/<folder>/romfs/`.
2. Disable any other mod that replaces `pl/pl.pkz` or `em/em.pkz`, then launch. If you feel no rumble, look for `on, romfs, ok` in the log and check that both archives loaded without being overridden.

**To uninstall:** quit the game, move the folder out of `mods`, and restart.

### Notes

- **Experimental coverage:** Later Baton and Blaster combos, Gladius attacks, and selected Axe, Arrow, Arm and Beast Legion moves are included but have not been verified move by move. Shared animations may also trigger rumble for enemies. The heaviest slams request 100% intensity; actual feel depends on your controller and the game's global rumble settings.
- License: MIT — see [LICENSE](LICENSE).

## 中文

### 功能

本模组为[《异界锁链》PC 重编译版](https://github.com/captainj-sparrow/astral-chain-pc-recomp)补充战斗震动，保留游戏原有的震动。反馈对齐武器和雷基恩的出招动作：即使挥空也能感到挥击——震动跟着出招走，不代表命中或暴击。

### 状态

v0.2——警棍开局四连击的前三段已重新对齐各自的攻击判定窗口（约 0.17 / 0.17 / 0.27 秒），震动落在武器真正挥到的那一刻，而不是起手就震。已在 Steam Deck 实测；Windows 尚未验证。

### 已在 Steam Deck 实测

- **警棍：** 开局四连击每段各震一下，均对齐攻击判定窗口，最后一拍落在向前突刺的瞬间。
- **初始手枪：** 连续三轮点射，每轮三发，每一发都有与枪声同步的短震。
- **剑型雷基恩：** 自主攻击时，普通三连、上挑和下砸都有反馈；回旋斩用四拍震动跟随旋转节奏。

测试环境：游戏 `1.0.1`，PC 重编译版 `1.19.3+fc285fc`。已在 Steam Deck 上使用内置及外接手柄（DS、DSE）测试；Windows 尚未验证。

### 安装与卸载

从 [Releases](../../releases) 下载 zip，然后：

1. 完全退出游戏，把 zip 里的文件夹（如 `CombatRumble-v0.2.0`，可重命名）放进游戏的 `mods` 目录，路径应为 `mods/<文件夹名>/romfs/`。
2. 停用其他替换 `pl/pl.pkz` 或 `em/em.pkz` 的模组，再启动游戏。若没有震动，可在日志中查找 `on, romfs, ok`，并确认两份资源均已加载且没有被覆盖。

**卸载：** 退出游戏，将该文件夹移出 `mods` 后重启即可。

### 说明

- **实验性内容：** 后期警棍与手枪连段、大剑，以及斧、弓、腕、兽型雷基恩的部分招式已加入，但尚未逐招实测。部分动作敌我共用，可能在敌方出招时触发震动。扩展招式按类型区分轻重，最重的砸地设为 100% 模组强度；实际手感取决于手柄和游戏的全局震动设置。
- 许可：MIT——见 [LICENSE](LICENSE)。