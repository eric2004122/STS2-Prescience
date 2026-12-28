<p align="center"><img src="images/cover.png" width="256" alt="天機 (Prescience)"></p>

# 天機 (Prescience)

《殺戮尖塔 2》模組：預知接下來的隨機結果。大多數預測用滑鼠指著才顯示，盡量用卡圖、遺物圖和圖示呈現。
不會改變遊戲規則或亂數，只是把結果先算出來給你看。

**[下載最新版](https://github.com/eric2004122/STS2-Prescience/releases/latest)** ・ [Steam 工作坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3851143161) ・ [更新記錄](CHANGELOG.md) ・ [English](#english)

## 安裝

需要《殺戮尖塔 2》v0.115.0 以上，以及前置模組 **BaseLib** 3.4.5 以上（步驟 4 會裝）。

1. **下載天機**：到[下載頁](https://github.com/eric2004122/STS2-Prescience/releases/latest)下載 `Prescience-v版本號.zip`。不要下載「Source code」，那裡面沒有模組。
2. **打開遊戲資料夾**：在 Steam 收藏庫對《殺戮尖塔 2》按右鍵 →「管理」→「瀏覽本機檔案」。裡面沒有 `mods` 資料夾的話，自己新增一個。
3. **放進天機**：把壓縮檔裡的 `SpireOracle` 資料夾放進 `mods`。
4. **安裝 BaseLib**，選一種就好：
   - 在 [Steam 工作坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3737335127)訂閱，Steam 會自動裝好（最簡單）。
   - 從[它的 GitHub](https://github.com/Alchyr/BaseLib-StS2/releases/latest) 下載 `BaseLib.dll`、`BaseLib.json`、`BaseLib.pck`，在 `mods` 裡新增一個 `BaseLib` 資料夾，把三個檔案放進去。
5. **開遊戲**。第一次使用模組時，遊戲會問要不要載入模組；同意後遊戲會自己關掉，再開一次就好。主選單出現「天機設定」按鈕，就是裝好了。

裝好後的資料夾長這樣（BaseLib 用工作坊訂閱的話，不會有下面的 `BaseLib` 資料夾）：

```
Slay the Spire 2\
└─ mods\
   ├─ SpireOracle\
   │  ├─ SpireOracle.dll
   │  ├─ SpireOracle.json
   │  └─ SpireOracle.pdb
   └─ BaseLib\
      ├─ BaseLib.dll
      ├─ BaseLib.json
      └─ BaseLib.pck
```

- **更新**：先關掉遊戲，刪掉舊的 `SpireOracle` 資料夾，再放新的進去。
- **移除**：刪掉 `mods` 裡的 `SpireOracle` 資料夾。

### 已經在 Steam 工作坊訂閱了？

不用取消訂閱。兩份都有時，遊戲會用版本比較新的那一份；版本一樣時用 `mods` 資料夾裡的。
工作坊版會自動更新，但新版要等 Steam 審核，有時會比這裡晚。

## 會預測什麼

- **地圖上的房間**：「?」會變成什麼、會遇到哪個事件和它有哪些選項、戰鬥獎勵、寶箱遺物、商店商品
- **事件**與遠古之民的選項結果
- **手牌**：隨機產生的牌、隨機目標、隨機選牌、會抽到哪幾張（含洗牌後）
- **藥水**的隨機效果
- **敵人頭上**直接顯示充能球回合結束的傷害、下一次中毒傷害與會不會被毒死；指著上毒的牌時在血條預覽毒傷害；激發閃電球、黑暗球、玻璃球會打誰
- **角色頭上**直接顯示這回合會被打多少、扣完格擋剩多少血（含灼傷等回合結束傷害、寵物替你擋的傷害、孤注一擲）
- 回合結束時「奔踏」會自動打出哪些牌、打誰；竊盜蚱蜢會偷走哪張牌
- **抽牌堆**依實際抽牌順序編號，並預覽洗牌後的順序
- 卡牌獎勵的重骰／犧牲、送貨員補貨、休息處挖掘、下一幕的頭目、遠古之民和會給的選項
- **遺物**的隨機效果：多份卡牌獎勵、轉經輪等多給的獎勵、釣竿和戰鎚會升級哪張牌、木乃伊之手會讓哪張牌免費
- **多人**：隊友的手牌、隊友這回合會被打多少、藥水丟給隊友的結果、隊友奧斯提的血條

## 設定

- 每項功能都能在模組設定中個別開關。
- 介面跟著遊戲語言：繁中、英文、簡中、日文、韓文（其他語言顯示英文）。
- 快速 SL（F9）與回溯：回到目前房間的開頭，或從上方資訊列的時鐘按鈕回到這一局之前的任何一個房間。多人時由房主發起，所有人同意後一起回去，每個隊友都要裝**同版本**的天機。
- 公平模式：只顯示靠存檔讀檔也能得知的結果，隱藏抽牌順序等讀檔也看不到的資訊。

---

## English

Prescience is a Slay the Spire 2 mod that shows what the RNG will do next. Most predictions appear only on hover, using card, relic and orb images where possible.
It does not change game rules or RNG; it only calculates the outcomes ahead of time.

**[Download the latest version](https://github.com/eric2004122/STS2-Prescience/releases/latest)** ・ [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3851143161) ・ [Changelog (Chinese)](CHANGELOG.md)

### Install

Requires Slay the Spire 2 v0.115.0 or newer and the mod **BaseLib** 3.4.5 or newer (installed in step 4).

1. **Download Prescience**: get `Prescience-vX.Y.Z.zip` from the [download page](https://github.com/eric2004122/STS2-Prescience/releases/latest). Do not pick "Source code": it does not contain the mod.
2. **Open the game folder**: in your Steam library, right-click Slay the Spire 2 → Manage → Browse local files. If there is no `mods` folder there, create one.
3. **Add Prescience**: copy the `SpireOracle` folder from the zip into `mods`, so that you have `Slay the Spire 2\mods\SpireOracle\SpireOracle.dll`.
4. **Install BaseLib**, one of these two ways:
   - Subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3737335127); Steam installs it for you (easiest).
   - Download `BaseLib.dll`, `BaseLib.json` and `BaseLib.pck` from [its GitHub page](https://github.com/Alchyr/BaseLib-StS2/releases/latest) and put all three in a new folder `mods\BaseLib`.
5. **Start the game**. The first time you use mods, it asks whether to load them. After you agree, the game closes by itself; just start it again. When the main menu shows a "Prescience Settings" button, the mod is installed.

- **Update**: close the game, delete the old `SpireOracle` folder, then copy in the new one.
- **Remove**: delete the `SpireOracle` folder from `mods`.

**Already subscribed on the Workshop?** You can stay subscribed. If both copies are present, the game loads the newer version, or the one in `mods` if they are the same. The Workshop copy updates by itself, but new versions wait for Steam's review and can arrive later than here.

### What it predicts

- Rooms on the map: what "?" turns into, which event you will meet and what its options do, combat rewards, treasure and shop contents
- Random results of event and Ancient options, and of card rewards
- Random card generation, random targets, draws (including after a shuffle), potion effects
- Orb damage, next Poison tick and Poison lethality shown on enemies, with a Poison preview on HP bars for poison cards; incoming damage and HP after block shown above your character (including The Gambit)
- Which cards Stampede will auto-play at end of turn and whom they hit, and which card a Thieving Hopper will steal
- Relic effects: multiple card rewards, extra rewards from Prayer Wheel and others, which cards Fishing Rod and War Hammer will upgrade, which card Mummified Hand makes free
- Draw pile numbered in real draw order, with a shuffle preview
- Multiplayer: teammates' hands, their incoming damage, potion results on teammates, and their Osty HP bars

### Settings

- Every feature can be toggled in the mod settings.
- The UI follows the game language: English, Traditional Chinese, Simplified Chinese, Japanese and Korean (other languages use English).
- Quick Reload (F9) and Rewind: restart the current room, or use the clock button on the top bar to go back to any earlier room in this run. In multiplayer the host starts it and everyone goes back together once all players agree; every teammate needs the **same version** of Prescience.
- Fair Mode hides information you could not learn by save-scumming.
