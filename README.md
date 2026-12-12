# 😈 別相信地板 (Don't Trust The Floor) — 惡魔改造版

本專案為 **115-1 AI 創意實作（作業 05｜開源遊戲改造 — 玩法 B）** 之改造作品，基於原作者 **chmy1985012** 開源之 HTML5 Canvas 整人平台遊戲 [Don't Trust The Floor](https://github.com/chmy1985012/dont-trust-the-floor) 進行擴充與玩法改造。維持純原生 HTML5 Canvas + Web Audio API 零外部依賴架構（無須任何框架或建置流程）。

## 🎮 線上遊玩與專案連結
- **GitHub Pages 線上遊玩網址：** https://kuo8342-lab.github.io/dont-trust-the-floor/
- **本改造專案 GitHub 儲存庫：** https://github.com/kuo8342-lab/dont-trust-the-floor
- **原始開源專案來源：** https://github.com/chmy1985012/dont-trust-the-floor （原作者：`chmy1985012`）

---

## ✨ 本次新增與改造內容（共 6 大項）

1. **全繁體中文介面與毒舌旁白系統**
   - 將遊戲標題、7 大關卡提示、死亡嘲諷語錄、控制按鈕與通關訊息全面中文化，並新增即時通關計時器（`⏱️`）與快速選關列（方便直接挑戰任一關卡）。
2. **空中飛行旋轉圓鋸（Flying Spinning Buzzsaws）**
   - 以 Canvas 幾何繪製高速旋轉的十齒金屬圓鋸與巡邏軌跡，支援水平與斜向巡邏飛行，碰到即觸發切片粒子特效死亡。
3. **紫色「左右相反結界」（Control Swap Zones）**
   - 新增可視化的紫色虛線 `⇄` 結界，踏入瞬間會動態反轉玩家的「左移」與「右移」按鍵（再次穿過可解除），並在角色頭頂顯示 `⇄相反` 狀態提示。
4. **「二段跳假道具」整人機制（Fake Double-Jump Orbs）**
   - 新增兩種偽裝成發光增益球的整人道具：一種吃下後會變成「千斤頂鉛塊」讓你瞬間垂直重摔入深淵；另一種在第 7 關雖能幫你二段跳飛越大深淵，卻會同時偷偷把你的左右方向鍵對調！
5. **全新第 6 關與第 7 關 ＋「反重力顛倒陷阱」（Gravity Flip）**
   - **第 6 關【反重力迴廊】**：新增藍色 `▲ 反重力` 與橘色 `▼ 正重力` 陷阱墊，踩上後地心引力直接上下顛倒，角色會飛上天花板倒立行走（眼睛也會跟著顛倒），必須倒著跳躍閃避天花板飛鋸並穿越左右相反結界。
   - **第 7 關【終極魔王關】**：結合超大深淵、副作用二段跳道具、紫色左右反轉結界、雙重空中旋轉飛鋸與鉛塊假道具的綜合考驗。
6. **普通／惡魔難度即時切換（Difficulty Modes）**
   - 右上角可隨時一鍵切換「🙂 普通難度」與「🔥 惡魔難度 (1.45x)」：惡魔難度下空中飛鋸、下壓天花板與鬆動地板掉落速度全面提升 `1.45` 倍，且跳躍土狼時間（Coyote Time）容錯減半！

---

## 🕹️ 操作方式
- **移動：** 鍵盤 `←` `→` 或 `A` `D`（亦支援畫面下方觸控／滑鼠按鈕）
- **跳躍：** 鍵盤 `↑`、`W` 或 `空白鍵 Space`（反重力狀態下按跳躍會朝下方跳起）
- **重新開始當前關卡：** `R` 鍵或點擊 `↻ 重來`
- **切換難度：** 點擊右上角 `🙂 普通難度 / 🔥 惡魔難度` 按鈕（或按 `M` 鍵）
- **快速跳關：** 點擊畫面下方的 `第 1 關` ～ `第 7 關` 按鈕

---

## 📜 開源授權與致謝（ Credits & License ）

- **原始專案名稱：** Don't Trust The Floor — Cheeky HTML5 Canvas Troll Platformer
- **原作者（Original Author）：** [chmy1985012](https://github.com/chmy1985012)
- **原始專案網址：** https://github.com/chmy1985012/dont-trust-the-floor
- **開源授權條款：** MIT License（以下完整保留原始專案之 MIT 授權聲明）

```text
MIT License

Copyright (c) chmy1985012 (Original Project: Don't Trust The Floor)
Modified work Copyright (c) 2026 kuo8342-lab

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
