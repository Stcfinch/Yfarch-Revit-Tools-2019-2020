# 永豐工坊｜Revit 2019／2020 工具集

永豐工坊協助建築與結構團隊從 CAD 建模、處理構件接合，到標註尺寸、編排圖紙與匯出模型。Revit 2019 另可選裝 **Delures Revit MCP v2.2.0 相容版**，讓自行設定的 AI 用戶端連接 Revit。

Yfarch Revit Tools supports CAD-based modeling, joining, dimensioning, sheet layout and export in Revit 2019 and 2020. Revit 2019 also supports an optional Delures Revit MCP integration for your own AI client.

## 下載 Download

**[下載安裝程式 · Download Setup.exe](https://github.com/Stcfinch/Yfarch-Revit-Tools-2019-2020/releases/latest/download/Yfarch-Revit-Tools-2019-2020_Setup.exe)**　·　[發布紀錄與 SHA-256](https://github.com/Stcfinch/Yfarch-Revit-Tools-2019-2020/releases/latest)　·　[30 張操作截圖](docs/feature-examples.md)

目前版本 [v2026.12.24](updates/2026-12-24.md)。下載後直接執行 `Yfarch-Revit-Tools-2019-2020_Setup.exe`。永豐工坊外掛提供 7 天免費試用，期滿後須啟用授權。

Download and run the setup executable. The Yfarch add-in includes a 7-day trial. Activation is required after the trial.

## 版本與連線功能 Version comparison

| 功能 | Revit 2019 | Revit 2020 |
| --- | --- | --- |
| 永豐工坊建模、標註、出圖與匯出 | 支援 | 支援 |
| 「連線開關」所在面板 | Delures Revit MCP | AI 協同作業 |
| 連線方式 | Delures Revit MCP v2.2.0 相容版，預設勾選 | 沿用原有本機連線 |
| AI 用戶端與模型帳號 | 自行準備 | 自行準備 |
| 永豐工坊內部 AI 代理人團隊 | 未隨附 | 未隨附 |

**只使用一般外掛**時，可在安裝時取消勾選「連線開關」。**要連接 Revit 2019**，請參閱[安裝與連線說明](updates/2026-12-24.md)，其中列出執行環境、用戶端設定路徑與服務開關方式。安裝包內含指定版本的離線檔案，不會自動下載其他版本。

Revit 2020 keeps its existing local connection. Neither version includes an AI client, a model account or Yfarch’s internal agents. For Revit 2019, see the [connection guide](updates/2026-12-24.md).

## 功能分類 Tool groups

| 工作 | 功能 |
| --- | --- |
| CAD 與建模 | 樓層、網格、結構柱樑、建築牆、結構樓板 |
| 接合與切割 | 接合面修正、牆體與樓層交界、柱樑接合順序、樑牆切割 |
| 編號與標註 | 車位編號、軸線、樓層、柱位、內外牆與樑位尺寸 |
| 視圖與交付 | 視圖裁切與命名、自動圖紙化、SketchUp 匯出 |
| 連線與授權 | 連線開關、授權資訊 |

## 支援環境 Supported Environment

- Autodesk Revit 2019 或 2020
- Windows
- 一般外掛需要 .NET Framework 4.7.2 或相容環境。Revit 2019 使用 Delures 連線時，需另備 .NET Framework 4.8 及 .NET 8 Runtime x64。
- 需讀取 DWG 編號與尺寸時，另行安裝 ODA File Converter，並保持 CAD 連結來源檔可讀取。

## 語言支援 Language Support

安裝程式可選繁體中文或英文。Revit 頁籤「永豐工坊」與功能分組固定為繁體中文；英文設定可顯示英文按鈕及部分提示。視圖裁切、視圖命名等操作視窗仍以繁體中文為主。

The installer supports Traditional Chinese and English. The Revit ribbon tab and panel names stay in Traditional Chinese; English settings translate buttons and some prompts. Some feature dialogs are primarily Traditional Chinese.


## 安裝方式 Installation

中文：

1. 關閉要安裝的 Autodesk Revit 2019 或 2020。
2. 下載 `Yfarch-Revit-Tools-2019-2020_Setup.exe`。GitHub 自動產生的兩個 Source code 壓縮檔只收錄公開文件、截圖、授權與倉庫設定，不含外掛原始碼。
3. 可用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 核對安裝檔與發行頁列出的校驗值。
4. 執行安裝程式，選擇 Revit 2019 或 2020。2019 預設勾選「連線開關 [Delures Revit MCP]」，服務隨 Revit 啟動。只使用一般外掛時，可取消勾選。
5. 若兩版都要使用，請分兩次安裝。兩版共用語言與功能選項，安裝程式只更新所選版本的外掛執行檔。
6. 重新開啟 Revit，在「永豐工坊」頁籤使用功能。

在新電腦使用 DWG 柱樑編號與尺寸解析前，請確認已另行安裝 ODA File Converter。若報告已讀到樑號、但顯示 `MissingTableSize`，請檢查該份連結 CAD 是否包含對應尺寸表，以及編號格式是否受到支援；這與完全無法讀取 DWG 是不同的問題。

English:

1. Close Autodesk Revit 2019 or 2020 before installing.
2. Download the Setup.exe file. GitHub’s Source code archives contain only the public documentation, screenshots, license and repository settings.
3. Optionally compare the installer’s SHA-256 hash with the value on the release page.
4. Run setup and choose Revit 2019 or 2020. For 2019, the optional Delures Revit MCP service is selected by default and starts with Revit. Clear the Connection option to skip it. The integration requires .NET Framework 4.8 and the x64 .NET 8 Runtime.
5. Run setup once per Revit version. Language and feature preferences are shared. Only the selected version’s binaries are updated.
6. Restart Revit and open the 「永豐工坊」 ribbon tab.

Install ODA File Converter separately for features that read marks and sizes from DWG files, and keep the linked CAD source accessible. A `MissingTableSize` result means a readable mark could not resolve a matching size; check the schedule and mark format in the linked file.

## 操作與成果截圖 Screenshots

下方各功能直接附上 30 張操作與成果截圖，包含 CAD 與模型對照、設定畫面及接合前後差異。也可前往[完整功能圖解](docs/feature-examples.md)依主題閱讀；圖片可點開查看原始大小。

The feature descriptions below include 30 screenshots with settings and before-and-after examples. See the [illustrated guide](docs/feature-examples.md) for a topic-based walkthrough.

## 功能介紹 Features

### 1. 樓層 Auto Levels

以表格方式建立與管理 Revit 樓層，可讀取既有 Level，調整樓層名稱、樓高與標高，並支援新增地上層、地下層與刪除樓層。套用後會一次寫回 Revit，並同步調整 Grid 的垂直 3D 範圍。

Provides a table-based Revit Level editor for managing level names, floor heights, elevations, above-ground floors, basement floors, deleted levels, and related Grid 3D extents.

在表格確認樓層名稱、高度與標高後，按「套用到 Revit」。

![樓層編輯表格顯示地下層、地上層與屋突樓層](assets/screenshots/levels-editor.png)

### 2. 網格 Auto Grids

由 CAD 軸線圖層產生 Revit Grid。建立前可分別指定左右／上下編號方向，以及數字、英文字母的起始編號，並預覽首尾編號；若與既有軸號重複，會先提示調整。預設為由左到右從 1、由下到上從 A 開始，方向以模型 X/Y 座標為準。

Creates Revit grids from CAD grid layers with selectable numbering directions, starting numbers and letters, and a numbering preview. Existing grid-name conflicts are checked before creation. Directions follow model X/Y coordinates.

先點選 CAD 軸線圖層，再設定方向、起始號碼並確認預覽。啟用軸距自動修正後，平行軸距會調整為 0.5 cm 的倍數。雲形線會標出修正過的網格，出圖前請核對修訂表。

若偵測到全棟裁切範圍，可將網格端點對齊範圍。找不到有效範圍時保留 CAD 線長。垂直網格標號預設在上方，水平網格標號預設在右側。

Optional spacing correction sets parallel grid intervals to multiples of 5 mm. Revision clouds mark adjusted grids. Check the revision schedule before issuing sheets. Grid ends can align with the building crop limits when available.

![網格編號設定包含左右上下方向與起始號碼](assets/screenshots/grids-numbering.png)

| CAD 底圖 | 建立網格後 |
| --- | --- |
| ![CAD 平面中的原始軸線](assets/screenshots/grids-cad.png) | ![Revit 網格與軸號建立後的平面](assets/screenshots/grids-result.png) |

### 3. 結構柱 Auto Structural Columns

由 CAD 柱位圖層產生 Revit 結構柱，支援混凝土柱與 RHS 鋼構柱建模，可讀取 DWG 圖塊屬性與柱號，並輔助柱型比對、Grid 距離校正、修正報告與修訂雲形線標示，適合將平面圖柱位快速轉換為可檢查的結構模型。

Generates Revit structural columns from CAD column layers, supporting both concrete columns and RHS steel columns. It can read DWG block attributes and column marks, assist with type matching, grid-distance correction, correction reports, and revision cloud marking for more checkable structural modeling workflows.

在目標樓層選擇柱框及柱編號圖層，對照生成後的柱截面位置。

| CAD 柱位 | 生成結果 |
| --- | --- |
| ![CAD 柱框與柱編號](assets/screenshots/columns-cad.png) | ![生成後的 Revit 結構柱截面](assets/screenshots/columns-result.png) |

### 4. 結構樑 Auto Structural Beams

選取已連結 CAD 的樑雙線與標號圖層，產生 Revit 結構樑。樑寬取自雙線；樑深優先讀取標號旁的尺寸，否則依標號查同一份 CAD 中可辨識的表格。可讀取圖塊屬性中的編號與尺寸，並輸出未配對或尺寸不符的檢查結果。支援沒有「大梁／小梁」標題、左側尺寸與右側編號對齊的表格，以及帶尾碼的通用樑號。尺寸在左的表格新增支援 `FB／FG／Fb／Fg／FWB` 與 `CB／CG／cb／cg` 編號，保留大小寫、尾碼及原有解析方式。實際操作仍為各樓層分開連結 CAD。

Generates Revit structural beams from selected layers in a linked CAD file. Width comes from the beam lines; depth comes from a nearby annotation or, when available, a matching table in the same CAD file. Block attributes can supply marks and sizes, and the tool reports unmatched marks and size discrepancies. Size-first schedules also support F, C and c beam prefixes while preserving existing parsing, case and suffix distinctions. Link each floor separately.

`Bn-n／Gn-n` 支援英數混合的雙段編號，如 `BD-1`、`BA-1`、`G12-4`；明列編號與範圍尺寸優先於通用規則。詳細畫面見[結構樑與尺寸表圖解](docs/feature-examples.md#結構樑與尺寸表)。

Two-part schedule patterns such as `Bn-n` and `Gn-n` accept alphanumeric parts. Explicit marks and ranges take priority over wildcard rules.

此版本另加入鋼構樑生成、細部尺寸表匯入與匹配、支承端點調整，以及圈出未生成樑編號。補尺寸紀錄依目前樓層篩選，避免混入其他樓層。

This version also adds steel-beam generation, detail-table import and matching, support-end adjustment, and marking of uncreated beam numbers. Missing-size supplementation filters records by the active level.

先選樑雙線，再選同一份 CAD 的編號圖層；圖中可比較 BD-1 等位置的樑。

| CAD 樑線與編號 | 生成結果 |
| --- | --- |
| ![CAD 底圖中的 BD-1、BD-2 與樑線](assets/screenshots/beams-cad.png) | ![Revit 平面中 BD-1、BD-2 等位置生成的樑](assets/screenshots/beams-result.png) |

![尺寸表包含 Bn-n、Gn-n 及明列尺寸規則](assets/screenshots/beams-schedule.png)

此表的 `Bn-n／Gn-n` 對應 50×70；`BB-5~BB-6` 等明列編號仍使用自己的 60×80 尺寸。完成後請核對 TableMatch 報告。

### 5. 建築牆 Auto Architecture Walls

依牆壁類型讀取 CAD 圖層，自動建立 Revit 建築牆，並支援完成面、牆型與開口相關圖層判讀，適合將建築平面 CAD 牆線轉換為 Revit 牆模型。

Generates Revit architecture walls from CAD wall layers, including wall type, finish wall, and opening-related interpretation workflows.

對照樓梯與電梯區域的 CAD 牆線及生成後牆體。

| CAD 牆線 | 生成結果 |
| --- | --- |
| ![樓梯與電梯區域的 CAD 牆線](assets/screenshots/walls-cad.png) | ![同區域的 Revit 建築牆](assets/screenshots/walls-result.png) |

### 6. 結構樓板 Auto Structural Slabs

由 CAD 或模型邊界產生 Revit 結構樓板，減少手動描繪樓板邊界與重複設定構件的時間，適合樓層平面建模與結構板配置作業。

Creates Revit structural slabs from CAD or model boundaries to reduce repetitive slab boundary drafting and setup work.

以下為結構底圖與樓板生成後的平面範例。

| 底圖及既有模型 | 樓板生成後 |
| --- | --- |
| ![生成樓板前的結構 CAD 與模型](assets/screenshots/slabs-cad.png) | ![樓板生成後的平面顯示](assets/screenshots/slabs-result.png) |

### 7. 接合面修正 Auto Join Face Align

以結構柱邊界面為基準，修正牆端接柱位置的極小面偏差，減少牆柱接合後產生的雜線或細縫。

Aligns tiny wall-to-column face offsets against structural column faces to reduce join display artifacts caused by very small positioning drift.

### 8. 接合牆體 Auto Wall Join

依照指定樓層範圍，自動處理牆體與相關構件的 Join Geometry，減少牆交接位置的手動整理時間。

Automatically processes Join Geometry for walls and related elements within selected levels, reducing manual wall cleanup work.

選擇處理樓層範圍後，比較接合前後的構件交界顯示。

| 接合前 | 接合後 |
| --- | --- |
| ![執行接合牆體前的模型交界](assets/screenshots/wall-join-before.png) | ![執行接合牆體後的模型交界](assets/screenshots/wall-join-after.png) |

### 9. 接合樓層交界 Auto Floor Boundary Join

依照指定樓層範圍，自動處理樓層交界附近的 Join Geometry，改善樓板、牆體或上下樓層邊界附近的幾何整理效率。

Processes Join Geometry around floor or level boundaries to improve model cleanup near slab, wall, and level transition conditions.

以下為處理樓層交界前後的模型畫面。

| 處理前 | 處理後 |
| --- | --- |
| ![接合樓層交界前的模型](assets/screenshots/floor-join-before.png) | ![接合樓層交界後的模型](assets/screenshots/floor-join-after.png) |

### 10. 切換柱樑接合 Column And Beam Join Switch

依照指定樓層範圍，批次切換柱樑之間的接合順序，協助整理柱、樑交接時的顯示與幾何關係。

Batch switches column-beam join order within selected levels to help control visibility and geometry behavior at intersections.

比較切換接合順序前後，柱樑交接位置的顯示差異。

| 切換前 | 切換後 |
| --- | --- |
| ![柱樑接合順序切換前](assets/screenshots/column-beam-join-before.png) | ![柱樑接合順序切換後](assets/screenshots/column-beam-join-after.png) |

### 11. 切割樑牆 Auto Cut Beam-Wall

在平面圖中依使用者選取的切割線處理結構樑與牆體，可批次切割樑牆交會位置，並搭配 Join Geometry 讓平面表現維持乾淨。

Cuts beam-wall intersections based on selected plan-view cut lines and supports cleanup with Join Geometry for clearer plan representation.

### 12. 車位編號 Parking Space Numbering

選取連續路徑並設定編號格式後，在圖上使用端點鎖點指定路徑起點，沿線更新停車位的備註編號。點到中間接點或其他位置會要求重選，按 Esc 可取消；完成後會反白選取第一個完成編號的車位。

Updates parking-space comments along a selected route, starting from an endpoint picked with endpoint snapping. Invalid picks can be retried, Esc cancels before changes, and the first numbered parking space is selected on completion.

設定起始號碼、尾數規則及前後綴，再按「下一步：指定起點」並點選路徑端點。

![車位編號的起始號碼、尾數規則與前後綴設定](assets/screenshots/parking-settings.png)

| 編號前的路徑與車位 | 沿路徑編號後 |
| --- | --- |
| ![編號前的兩排車位與連續路徑](assets/screenshots/parking-before.png) | ![依指定路徑連續編為 01 到 20 的車位](assets/screenshots/parking-result.png) |

### 13. 軸線尺寸 Grid Dimension

在平面圖中選取同方向平行 Grid，自動產生連續軸線尺寸與總長尺寸，適合快速完成軸線到軸線的外層尺寸標註。

Creates continuous grid dimensions and overall dimensions from selected parallel grids in plan views.

平面範例展示軸線間的連續尺寸與總尺寸。

![建築平面外圍的軸線連續尺寸及總尺寸](assets/screenshots/grid-dimensions.png)

### 14. 樓層尺寸 Level Dimension

在立面圖或剖面圖中依 Level 建立逐層高度與分段總高度尺寸，可依 GL、R1FL 與屋突段落整理樓層高度標註。

Creates level height dimensions in elevation or section views, including floor-by-floor dimensions and grouped overall height dimensions.

剖面範例展示各樓層標高與逐層高度尺寸。

![剖面中的樓層標高與逐層高度尺寸](assets/screenshots/level-dimensions.png)

### 15. 柱位尺寸 Column Layout Dimension

針對柱位放樣圖產生柱位定位尺寸，可依選取柱與軸線建立柱中心、柱邊或軸線定位尺寸，並支援混凝土包覆 RHS 鋼柱的分層標註邏輯。完成後會輸出診斷資訊，協助檢查未成功標註或特殊配對的位置。

Creates column layout dimensions from selected columns and grids, supporting column center, column edge, and grid-based positioning dimensions, including layered dimensioning for concrete-encased RHS steel columns. Diagnostic output helps review skipped, failed, or special pairing conditions.

一般柱與混凝土包覆鋼柱範例，可比較截面與定位尺寸。

![一般柱及包覆鋼柱的柱位放樣尺寸](assets/screenshots/column-dimensions.png)

### 16. 外牆大尺寸 Facade Major Dimension

依結構柱與建築牆標註外牆主要進退面尺寸。使用者選取同一面向的柱牆並點選尺寸線側，工具會建立主要段落尺寸與總尺寸。

Creates major facade dimensions from selected structural columns and architecture walls, including primary facade steps and overall dimensions.

### 17. 外牆小尺寸 Facade Detail Dimension

標註外牆面內的門窗、開口、Grid 與柱牆細部尺寸，適合整理外牆面段落內的局部小尺寸與開口關係。

Creates detailed facade dimensions for openings, grids, columns, walls, and local facade segments.

平面範例展示沿外牆面的開口、牆段與柱牆關係尺寸。

![沿外牆面的開口與牆段尺寸](assets/screenshots/facade-openings-dimensions.png)

### 18. 外牆大小尺寸 Facade Auto Dimension

依選取的外牆相關物件自動判斷面向，並整合產生外牆大尺寸與外牆小尺寸，減少分開操作的時間。

Automatically determines the facade direction from selected elements and creates both major and detail facade dimensions.

### 19. 內牆尺寸 Interior Wall Dimension

選取內牆與使用者事先繪製的尺寸輔助線，沿輔助線自動標註牆面間距、牆厚與房間尺寸，適合室內隔間尺寸整理。

Creates interior wall dimensions along user-drawn guide lines, including wall spacing, wall thickness, and room-related distances.

沿使用者繪製的輔助線，標註牆厚、牆面間距及房間尺寸。

![住宅平面中的內牆厚度、間距及房間尺寸](assets/screenshots/interior-dimensions.png)

### 20. 樑位尺寸 Structural Beam Dimension

用於筏基層平面，依使用者繪製的 Detail Line 輔助線，自動標註結構樑邊界與樑距，協助整理筏基層樑位尺寸。

Creates structural beam dimensions in raft foundation plans using user-drawn Detail Line guides, helping annotate beam boundaries and spacing more efficiently.

### 21. 地下外牆尺寸 Basement Exterior Wall Dimension

針對地下層外牆平面，選取同一面向的結構柱與 Grid，自動建立柱寬、柱距，以及柱邊與 Grid 關係尺寸，協助整理地下外牆定位標註。

Creates basement exterior wall dimensions from selected structural columns and grids on the same side, including column widths, column spacing, and column-edge-to-grid relationships.

### 22. 視圖裁切 View Crop

先以四個參考平面建立全區及分區範圍，再依實際視圖類型選擇樓層視圖。每張視圖可分別採用只裁全區或全區加分區，並自動開啟裁剪與範圍可見。可建立或更新分區從屬視圖，設定保存在 RVT，重跑時依最新參考平面位置更新。

Define overall and zone boundaries with reference planes, then select plan views by their actual view type. Each view can use overall-only or overall-plus-zone processing, with crop visibility enabled and dependent views created or updated.

### 23. 視圖命名 View Naming

同一按鈕提供中文命名與編號／重排兩個功能。中文命名依樓層及用途產生圖名，保留樑位高程等特殊用途，並以保留的視圖推算共用樓層範圍。分區從屬視圖附加區名。圖號依樓層由低到高，同層以比例數字 150、100、50 排序；主視圖顯示所含圖號範圍與實際比例，從屬視圖各占一號。新增視圖後可重排使後方順延，並提供預覽及重名檢查。

Provides separate Chinese-title and drawing-number workflows. Preserve drawing purposes and zones, infer shared-floor titles from retained views, and reorder by level then descending scale denominator. New views can be inserted by rerunning numbering; previews and duplicate-name checks are included.

先預覽中文名稱及分區，再核對圖號、比例與主從視圖關係。

![中文視圖命名表格及新名稱預覽](assets/screenshots/view-naming.png)

![視圖編號表格顯示樓層、比例、分區與起始圖號](assets/screenshots/view-numbering.png)

### 24. 自動圖紙化 Auto Sheet View Placement

同一按鈕提供「圖紙修正定位」與「自動放圖紙」。前者可勾選專案已載入的圖框族與型別，自動偵測外框及可放區，不必先建立空白圖紙；後者依圖號建立圖紙並放置視圖。視圖尺寸與排版以編輯裁剪的 CropBox 為準，先比較不同分排與圖框的可放空間。底排各視圖的裁剪下緣距圖框空白區底線 3 cm，多張視圖依設定間距排列；2×2 等兩排張數相同的排法共用左緣。試放後若整組 Viewport 上緣超出空白區，會撤回並改試下一方案；全部不合適時才保留置中位置。同一主視圖拆出的從屬視圖會使用相同圖框型別。

Detects the border and usable area of loaded title block families without requiring blank sheets. It creates sheets from view numbers and compares candidate arrangements by their edited crop bounds and available sheet space. Each view in the bottom row has a 3 cm gap above the title block's blank-area bottom edge; a 2×2 layout aligns the left edges of both rows. If a trial viewport group extends above the usable area, the add-in rolls it back and tries the next arrangement. It keeps a centered placement only if all candidates fail. Dependent views from the same primary view use the same title block type.

在清單勾選要放置的視圖，核對圖號、順序、紙上尺寸與間距後確認。

![自動圖紙的視圖選取、順序及紙上尺寸設定](assets/screenshots/sheet-placement.png)

### 25. SketchUp Export

將目前 Revit 3D 視圖先匯出為 DWG，再啟動 SketchUp 2020 轉成可開啟的 SKP 檔，協助模型交換、簡報與後續視覺化作業。工具會以目前作用中的 3D 視圖作為輸出範圍，輸出資料夾會建立在 RVT 檔案旁的 `RevitToSketchUpExports`，若 SketchUp 未自動完成轉換，也會保留批次檔與 Ruby 腳本供使用者重新執行。

Exports the active Revit 3D view to DWG and launches SketchUp 2020 to convert it into a compatible SKP file for model exchange, presentation, and visualization workflows. The output is saved beside the RVT file in `RevitToSketchUpExports`, with batch and Ruby fallback scripts kept for rerunning the conversion if SketchUp does not finish automatically.

### 26. 連線開關 Connection

**Revit 2019** 在「永豐工坊」頁籤的「Delures Revit MCP」面板按「連線開關」，即可查看本機服務狀態、開關目前視窗的連線，或查看代理人活動。關閉連線只對這次執行有效。安裝包內含 [Delures Revit MCP v2.2.0](https://github.com/Delures/revit-mcp/tree/4fbaa880a49374e490c95257d7ea9121a89350b5) 的 2019 相容版，AI 用戶端與代理人需另行設定。請參閱[安裝與連線說明](updates/2026-12-24.md)。

**Revit 2020** 沿用原有的「AI 協同作業」本機連線功能。本次 Delures 整合僅適用於 2019。

In Revit 2019, use Connection in the Delures Revit MCP panel to check the local service, toggle it for the current session or view agent activity. The offline installer includes the 2019 compatibility build of Delures Revit MCP v2.2.0. Configure your own AI client separately. Revit 2020 keeps its existing local connection.

### 27. 授權資訊 License Information

提供授權狀態查看功能，可確認試用狀態、機器碼、到期日，並依畫面指示申請或更新授權。

Shows license and trial information, including machine code, expiration status, and activation or renewal guidance.

## 適用對象 Who This Is For

本工具適合：

- 使用 Autodesk Revit 2019 或 2020 的建築與結構工作流程
- 需要處理大量重複建模工作的使用者
- 需要快速整理模型接合、編號或匯出流程的 BIM 團隊
- 想降低手動操作錯誤並提高建模一致性的專案

This toolset is designed for:

- Architecture and structure workflows using Autodesk Revit 2019 or 2020
- Users who need to reduce repetitive modeling tasks
- BIM teams that need faster model cleanup, numbering, joining, and export workflows
- Projects that require better modeling consistency and fewer manual mistakes

## 授權與啟用 License And Activation

本軟體安裝後可免費試用 7 天。試用期結束後，需要完成授權啟用才可繼續使用。您可在 Revit 內開啟「授權資訊」，查看試用狀態、機器碼、到期日，並依畫面指示申請或更新授權。

After installation, this software includes a 7-day free trial. After the trial period expires, license activation is required to continue using the tools. Open "License Information" in Revit to check the trial status, machine code, expiration date, and instructions for purchasing or renewing a license.

## 更新方式 Updates

新版會發布在 GitHub Releases 頁面。更新時請下載最新版安裝包，關閉 Revit 後再執行安裝。

New versions will be published on the GitHub Releases page. To update, download the latest release package, close Revit, and run the installer.

## 問題回報 Support

如果遇到問題，可以在本倉庫開 GitHub Issue，建議提供：

- Revit 版本
- Windows 版本
- 使用的工具名稱
- 操作步驟
- 錯誤訊息或截圖

If you find a problem, please open a GitHub Issue and include:

- Revit version
- Windows version
- Tool name
- Steps to reproduce
- Error message or screenshot
