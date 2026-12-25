# Skill-Knowledge-Content 流程圖

依 [main 的 246c6ef0](https://github.com/SyuanTsai/Skill-Knowledge-Content/tree/246c6ef098976337909c8850edf7de4ee7880dc6) 靜態整理主要操作與分支，未實際執行外部操作。圖中省略部分例外處理，完整條件請見各節來源。

## 重構觀察

以教材識別碼連結盤點、擷取與涵蓋率檢查。新增教材格式時，可沿用清單及缺口報告，僅新增對應的證據擷取方式。

## capture-private-course-knowledge

[skills/capture-private-course-knowledge/SKILL.md](../skills/capture-private-course-knowledge/SKILL.md)

```mermaid
flowchart TD
  A["盤點課程與各教材識別碼"]
  B{"逐項確認存取權與取得方式"}
  X["記錄缺口與原因"]
  C["依影音或文件類型擷取證據"]
  D["整合證據並建立課程事件"]
  E{"對照原始清單檢查涵蓋率"}
  F["保存私人筆記與未涵蓋清單"]
  G["後續回答引用筆記與來源"]
  A --> B
  B -->|無權限| X
  B -->|可取得| C
  C --> D
  D --> E
  X --> E
  E -->|仍有可處理教材| B
  E -->|完成| F
  F --> G
```

<details>
<summary>階段速查｜讀取、執行、產出</summary>

|階段|讀取|執行|產出|
|---|---|---|---|
|盤點|課綱、附件|建立教材識別碼|教材清單|
|擷取|video-capture.md或pdf-material-capture.md|依授權擷取|教材證據|
|整理|course-notes-format.md|關聯課程事件|私人筆記|
|驗收|清單、筆記|核對涵蓋率|缺口報告|
|追問|筆記與來源|查證後回答|附來源答覆|

</details>
