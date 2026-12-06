# 鹈鹕骑车 · Pelican on a Bike

单文件 HTML5 Canvas 横版跑酷小游戏，无任何外部依赖（图形用 Canvas 绘制，音效用 Web Audio API 生成）。

## 运行

- 直接双击打开 `pelican-bike-game/index.html`，或
- 本地预览：`cd pelican-bike-game && python -m http.server 8000`，然后访问 http://localhost:8000

## 操作

| 操作 | 键盘 | 鼠标 / 触屏 |
| --- | --- | --- |
| 跳跃 | 空格 / ↑ / W | 点击 / 轻触 |
| 滑翔（下落时） | 按住跳跃键 | 按住 |
| 暂停 | P / Esc | — |
| 静音 | M | — |
| 重新开始 | R（结束界面也可按空格） | “再来一次”按钮 |

## 玩法

- 鹈鹕自动向右骑行，躲开石头、木箱（后期会叠两层）、路障和水坑。
- 吃小鱼每条 +10 分；总分 = 距离分（每 20px 1 分）+ 吃鱼分。
- 滑翔能量有限，落地后自动恢复。
- 速度随时间逐渐加快，障碍物出现得更频繁。
- 最高分保存在 `localStorage`。
