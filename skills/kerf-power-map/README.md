<div align="center">
  <img src="docs/images/logo.svg" width="112" alt="Power Map" />
  <h1>Power Map</h1>
  <p><b>站在你這邊的職涯策略軍師：看懂誰拍板、這局該合作還是該硬，需要時畫出權力地圖。</b></p>
  <p>繁體中文 · <a href="README_EN.md">English</a></p>
  <a href="https://github.com/kerfnotes/skills/stargazers"><img src="https://img.shields.io/github/stars/kerfnotes/skills?style=flat-square" alt="Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/needs-no%20extra%20tools-555?style=flat-square" alt="No extra tools">
  <a href="https://www.youtube.com/@kerfnotes"><img src="https://img.shields.io/badge/YouTube-Kerf-red?style=flat-square&logo=youtube" alt="YouTube"></a>
</div>

## 這是什麼

Power Map 用《Power》《Getting to Yes》《獨裁者手冊》看職場裡誰能改變決定、他靠誰支持，以及答應你要付出什麼。讓你有籌碼的那件事，也可能正是讓你走不了的原因。

## 你會拿到什麼

想回信，就拿到能直接用的話，不替你答應沒選過的條件。想選一條路，就一起看理由、代價、退路，以及什麼新資訊會改變建議。你想看權力地圖，或畫出關係更清楚時，再附圖。下面的範例是不同情境下的做法。

## 怎麼問

直接描述你的局面就可以。想讓它一次看清楚，照這五項寫：

```text
- 我的角色與目標：
- 底線與不願採取的手段：
- 相關人物與彼此關係：
- 事件經過：
- 已嘗試過的做法：
```

最後寫你想問什麼；問題不只一個就編號。哪一項不確定可以留空，它會先問或先列出假設再答。

填好的例子（下方短範例的題目，照五項重排）：

```text
- 我的角色與目標：財務部，做了四年，每個月的月結報表都是我在跑，組裡只有我會。想轉到新產品組上個月開的財務分析職缺。
- 底線與不願採取的手段：暫時沒有。
- 相關人物與彼此關係：我的主管，內部轉調要他簽核。珮君，新產品組的主管。人資，負責轉調程序。
- 事件經過：人資說內部轉調要現任主管簽核，職缺月底就截止。
- 已嘗試過的做法：跟珮君聊過，她說：「我們很歡迎，你那邊放人就可以。」跟主管提了，他說：「你現在走，月結誰跑？等明年再說。」

我該怎麼讓主管放人？
```

## 範例

兩份完整回覆，各附一張地圖（HTML 檔，用瀏覽器開啟）：

- [主管不放人](references/examples/short-boss-wont-release.md)（[地圖](references/examples/short-boss-wont-release.html)）：只描述局面、問一句「怎麼讓他放人」。看三問怎麼推導出結論、為什麼先合作，以及最硬的一步怎麼留成第二步。
- [前主管要內部底稿](references/examples/long-rival-vp-wants-worksheets.md)（[地圖](references/examples/long-rival-vp-wants-worksheets.html)）：列了八個問題、附上自己的稿。看逐題答之前怎麼先給結論和看局、怎麼直接挑戰他的判斷、怎麼修改他的稿。

## 地圖長什麼樣

<div align="center">
  <img src="docs/images/overview.svg" width="800" alt="權力地圖示意：三圈同心圓，圓心是拍板者；藍色動線照先後標號，粗線是馬上做的那一步、細線是排在後面的；旁邊一張小表列拍板者說好、說不各付出什麼" />
</div>

形狀可以換，讀法不變。位置帶有資訊：越靠近圓心，對拍板越有份量。節點只放名稱，判斷寫在線上和旁邊。粗實線是誰離不開誰，細線是話怎麼傳；藍色動線是你要動的幾步，照先後標號、最多四步：馬上做的粗線實心號，排定在後面的細線空心號，只有條件發生才走的備案畫細虛線，每步的時間照回覆的字寫在圖旁清單；虛框、虛線是推測或還沒發生的。拍板者旁一張小表，列他眼中說好、說不各付出什麼，要改的往往是這張表。有對手的局畫同心圓，拍板者在圓心；接不接 offer 這類職涯決定，改畫你靠誰、誰靠你、退路有多真。地圖存成 HTML 檔，放在工作目錄的 `power-map/`。

## 三本書

| 書 | 作者 | 版本 | 看局時對應哪一問 |
| :--- | :--- | :--- | :--- |
| 《The Dictator's Handbook》（《獨裁者手冊》） | Bruce Bueno de Mesquita、Alastair Smith | 2011 | 誰拍板、他靠誰坐穩 |
| 《Power: Why Some People Have It and Others Don't》 | Jeffrey Pfeffer | 2010 | 他看到什麼、誰離不開誰 |
| 《Getting to Yes: Negotiating Agreement Without Giving In》 | Roger Fisher、William Ury、Bruce Patton | 第三版（2011） | 說好、說不各付出什麼，雙方的退路 |

skill 裡附了三本書的分析工具整理（[books.md](references/books.md)），以及 269 筆有完整情節的書中故事（[stories.md](references/stories.md)）。都是自行撰寫的摘要，不是原文，使用時不需要原書。書名和術語只在帶來你自己想不到的洞見時出現，不逐書摘要。

來源只有這三本書。若你點名別的書，例如《Managing with Power》，它會用一般知識回答，並註明這不在 skill 的來源內。

## 交給 agent 安裝

把這段交給 Codex 或 Claude Code：

```text
請把 https://github.com/kerfnotes/skills 裡的 Power Map（skills/kerf-power-map）安裝到目前專案。
先讀 skills/kerf-power-map/docs/install.md，依目前使用的 agent 選擇安裝路徑，
完成檢查後回報安裝路徑、來源 commit 及檢查結果。
```

Codex 的專案路徑是 `.agents/skills/kerf-power-map/`；Claude Code 是 `.claude/skills/kerf-power-map/`。整個 `skills/kerf-power-map/` 資料夾就是 skill，只有 Markdown 與 HTML 檔，不需要額外工具、模型或 API key。[agent 安裝指引](docs/install.md)說明下載、已裝過舊版時怎麼辦，以及完成檢查。

也可以用 [`skills`](https://www.npmjs.com/package/skills) CLI 從整個 repo 挑選：

```sh
npx skills add kerfnotes/skills --list
```

安裝後直接描述你的局面即可。Codex 也可明確使用 `$kerf-power-map`，Claude Code 可用 `/kerf-power-map`。

分析只根據你提供的資訊，看不到對方的想法與組織內情；這是策略思考的輔助，不是法律、人資或心理諮商意見。

授權：[MIT](LICENSE)。
