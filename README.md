# 坦克大战 🎮 Tank Battle

经典 **Battle City** 风格的坦克对战游戏，使用 HTML5 Canvas 和原生 JavaScript 构建。

![游戏截图](screenshot.png)

## 玩法说明

| 操作 | 按键 |
|------|------|
| 移动坦克 | ↑ ↓ ← → |
| 射击 | Space（空格） |
| 开始/重新开始 | Enter |

### 目标

- 消灭所有敌军坦克，保护基地（老鹰）不被摧毁
- 每关结束后自动进入下一关，难度递增
- 共有 3 条命，全部消耗则游戏结束

## 游戏特性

- **敌军 AI** — 敌人会主动追踪并攻击玩家
- **可破坏地形** — 砖墙可被子弹摧毁，钢墙免疫伤害
- **水域** — 子弹可飞越水域，坦克不可通过
- **程序化生成关卡** — 每局地图随机生成，随关卡数增加难度
- **爆炸特效** — 击中坦克和墙壁均有视觉反馈
- **无敌帧** — 坦克出生时短暂无敌

## 本地运行

直接用浏览器打开 `index.html` 即可游玩，无需任何依赖或服务器。

```bash
git clone https://github.com/zhengbaofang/tank-battle.git
cd tank-battle
open index.html
```

## 技术栈

- HTML5 Canvas
- CSS3
- Vanilla JavaScript（零依赖）

## 许可

MIT License
