# 功能圖解與操作範例

[返回下載與完整功能說明](../README.md) · [Revit 2019 連線設定與 v2026.12.23 更新內容](../updates/2026-12-23.md)

以下 30 張畫面全部直接展開，依功能列出設定、CAD 底圖與模型成果。每張圖的樓層、尺寸與顏色為範例設定；請依自己的模型與 CAD 內容操作。圖片可點開查看原始大小。

## 樓層編輯

在表格確認樓層名稱、高度與標高後，按「套用到 Revit」。

![樓層編輯表格顯示地下層、地上層與屋突樓層](../assets/screenshots/levels-editor.png)

## 網格建立

先點選 CAD 軸線圖層，再設定方向、起始號碼並確認預覽。

![網格編號設定包含左右上下方向與起始號碼](../assets/screenshots/grids-numbering.png)

| CAD 底圖 | 建立網格後 |
| --- | --- |
| ![CAD 平面中的原始軸線](../assets/screenshots/grids-cad.png) | ![Revit 網格與軸號建立後的平面](../assets/screenshots/grids-result.png) |

## 結構柱

在目標樓層選擇柱框及柱編號圖層，對照生成後的柱截面位置。

| CAD 柱位 | 生成結果 |
| --- | --- |
| ![CAD 柱框與柱編號](../assets/screenshots/columns-cad.png) | ![生成後的 Revit 結構柱截面](../assets/screenshots/columns-result.png) |

## 結構樑與尺寸表

先選樑雙線，再選同一份 CAD 的編號圖層；圖中可比較 BD-1 等位置的樑。

| CAD 樑線與編號 | 生成結果 |
| --- | --- |
| ![CAD 底圖中的 BD-1、BD-2 與樑線](../assets/screenshots/beams-cad.png) | ![Revit 平面中 BD-1、BD-2 等位置生成的樑](../assets/screenshots/beams-result.png) |

![尺寸表包含 Bn-n、Gn-n 及明列尺寸規則](../assets/screenshots/beams-schedule.png)

此表的 `Bn-n／Gn-n` 對應 50×70；`BB-5~BB-6` 等明列編號仍使用自己的 60×80 尺寸。完成後請核對 TableMatch 報告。

## 建築牆

對照樓梯與電梯區域的 CAD 牆線及生成後牆體。

| CAD 牆線 | 生成結果 |
| --- | --- |
| ![樓梯與電梯區域的 CAD 牆線](../assets/screenshots/walls-cad.png) | ![同區域的 Revit 建築牆](../assets/screenshots/walls-result.png) |

## 結構樓板

以下為結構底圖與樓板生成後的平面範例。

| 底圖及既有模型 | 樓板生成後 |
| --- | --- |
| ![生成樓板前的結構 CAD 與模型](../assets/screenshots/slabs-cad.png) | ![樓板生成後的平面顯示](../assets/screenshots/slabs-result.png) |

## 接合牆體

選擇處理樓層範圍後，比較接合前後的構件交界顯示。

| 接合前 | 接合後 |
| --- | --- |
| ![執行接合牆體前的模型交界](../assets/screenshots/wall-join-before.png) | ![執行接合牆體後的模型交界](../assets/screenshots/wall-join-after.png) |

## 接合樓層交界

以下為處理樓層交界前後的模型畫面。

| 處理前 | 處理後 |
| --- | --- |
| ![接合樓層交界前的模型](../assets/screenshots/floor-join-before.png) | ![接合樓層交界後的模型](../assets/screenshots/floor-join-after.png) |

## 切換柱樑接合

比較切換接合順序前後，柱樑交接位置的顯示差異。

| 切換前 | 切換後 |
| --- | --- |
| ![柱樑接合順序切換前](../assets/screenshots/column-beam-join-before.png) | ![柱樑接合順序切換後](../assets/screenshots/column-beam-join-after.png) |

## 車位編號

設定起始號碼、尾數規則及前後綴，再按「下一步：指定起點」並點選路徑端點。

![車位編號的起始號碼、尾數規則與前後綴設定](../assets/screenshots/parking-settings.png)

| 編號前的路徑與車位 | 沿路徑編號後 |
| --- | --- |
| ![編號前的兩排車位與連續路徑](../assets/screenshots/parking-before.png) | ![依指定路徑連續編為 01 到 20 的車位](../assets/screenshots/parking-result.png) |

## 軸線尺寸

平面範例展示軸線間的連續尺寸與總尺寸。

![建築平面外圍的軸線連續尺寸及總尺寸](../assets/screenshots/grid-dimensions.png)

## 樓層尺寸

剖面範例展示各樓層標高與逐層高度尺寸。

![剖面中的樓層標高與逐層高度尺寸](../assets/screenshots/level-dimensions.png)

## 柱位尺寸

一般柱與混凝土包覆鋼柱範例，可比較截面與定位尺寸。

![一般柱及包覆鋼柱的柱位放樣尺寸](../assets/screenshots/column-dimensions.png)

## 外牆開口尺寸

平面範例展示沿外牆面的開口、牆段與柱牆關係尺寸。

![沿外牆面的開口與牆段尺寸](../assets/screenshots/facade-openings-dimensions.png)

## 內牆尺寸

沿使用者繪製的輔助線，標註牆厚、牆面間距及房間尺寸。

![住宅平面中的內牆厚度、間距及房間尺寸](../assets/screenshots/interior-dimensions.png)

## 視圖命名與編號

先預覽中文名稱及分區，再核對圖號、比例與主從視圖關係。

![中文視圖命名表格及新名稱預覽](../assets/screenshots/view-naming.png)

![視圖編號表格顯示樓層、比例、分區與起始圖號](../assets/screenshots/view-numbering.png)

## 自動圖紙

在清單勾選要放置的視圖，核對圖號、順序、紙上尺寸與間距後確認。

![自動圖紙的視圖選取、順序及紙上尺寸設定](../assets/screenshots/sheet-placement.png)
