# 功能圖解與操作範例

[返回下載與完整功能說明](../README.md) · [v2026.12.22 更新內容](../updates/2026-12-22.md)

以下為使用者提供的實際操作截圖，展示主要設定與成果。每張圖的樓層、尺寸、顏色與圖框是該範例的設定；操作時請依自己的模型及 CAD 內容指定。點選圖片可查看原圖，各組畫面可展開閱讀。

## 樓層與網格

<details>
<summary>展開：樓層編輯與網格編號設定</summary>

樓層表格可編輯名稱、高度與標高，確認後按「套用到 Revit」。

![樓層表格顯示地下層、地上層與屋突樓層的高度及標高](../assets/screenshots/levels-editor.png)

讀取 CAD 軸線圖層後，選擇數字與英文字母的編號方向、起點，查看首尾預覽再建立網格。

![網格編號設定，包含左右上下方向、起始值與編號預覽](../assets/screenshots/grids-numbering.png)

</details>

## 結構柱

<details>
<summary>展開：CAD 柱位與生成結果</summary>

在目標樓層點選柱框及柱編號圖層。圖中同一區域可比較 CAD 柱框與生成後的灰色柱截面。

| CAD 底圖 | 生成結果 |
| --- | --- |
| ![CAD 底圖中的柱框與柱編號](../assets/screenshots/columns-cad.png) | ![對應位置生成 Revit 結構柱](../assets/screenshots/columns-result.png) |

</details>

## 結構樑與尺寸表

先選樑雙線圖層，再選同一份連結 CAD 的編號圖層。樑寬取自雙線，樑深優先讀鄰近標註，否則查尺寸表。

<details open>
<summary>展開：CAD 底圖、通用尺寸表與生成結果</summary>

底圖可見 `BD-1`、`BD-2` 等樑號，以及待辨識的樑線。

![CAD 底圖中的 BD-1、BD-2 與樑雙線](../assets/screenshots/beams-cad.png)

表格中的 `Bn-n／Gn-n` 對應 50×70，英數雙段編號如 `BD-1` 可套用此規則。`BB-5~BB-6` 等明列編號使用自己的 60×80 尺寸，優先於通用規則。

![尺寸表包含明列編號、範圍與 Bn-n 及 Gn-n 通用規則](../assets/screenshots/beams-schedule.png)

生成範例可看到 `BD-1` 等位置上的樑。完成後仍請查看 TableMatch 報告，核對未配對、缺尺寸與尺寸差異。

![Revit 平面顯示 BD-1、BD-2 與其他已生成樑](../assets/screenshots/beams-result.png)

</details>

## 接合牆體

<details>
<summary>展開：接合前後的顯示差異</summary>

選擇處理樓層範圍後，工具執行牆體與相關構件的 Join Geometry。以下範例可比較交界線與接合後的顯示。

| 接合前 | 接合後 |
| --- | --- |
| ![接合前可見構件交界線與局部間隙](../assets/screenshots/wall-join-before.png) | ![執行接合牆體後的同區域顯示](../assets/screenshots/wall-join-after.png) |

</details>

## 車位編號

<details>
<summary>展開：編號規則與沿路徑編號結果</summary>

設定起始號碼、尾數 4 的處理方式，以及需要的前後綴。按「下一步：指定起點」後，點選路徑端點，從該端沿線編號。

![車位編號設定，包含起始號碼、尾數規則及前後綴](../assets/screenshots/parking-settings.png)

圖中以虛線路徑連續編排兩排車位，號碼由 01 延續至 20。

![兩排車位依指定路徑連續編為 01 到 20](../assets/screenshots/parking-result.png)

</details>

## 尺寸標註

<details>
<summary>展開：柱位放樣與內牆尺寸成果</summary>

柱位放樣範例展示柱截面、Grid 與定位尺寸；包覆鋼柱可看到內外層截面的尺寸關係。

![一般柱及混凝土包覆鋼柱的柱位放樣尺寸](../assets/screenshots/column-dimensions.png)

內牆尺寸範例展示沿輔助線標註的牆厚、牆面間距與房間尺寸。

![住宅平面中的內牆厚度、間距及房間尺寸](../assets/screenshots/interior-dimensions.png)

</details>

## 視圖命名與編號

<details>
<summary>展開：中文名稱與圖號預覽</summary>

中文命名與圖號編排分開執行。先確認樓層、用途與分區名稱，再依預覽核對圖號、比例及主從視圖關係。

![中文視圖命名表格，顯示新名稱預覽與分區](../assets/screenshots/view-naming.png)

![視圖圖號編排表格，顯示樓層、比例、分區與起始圖號](../assets/screenshots/view-numbering.png)

</details>

## 自動圖紙

<details>
<summary>展開：視圖選取與放置到圖紙的結果</summary>

在清單勾選要放置的視圖，確認圖號、順序、紙上尺寸與間距。完成後核對圖框內的視圖位置及邊界。

![自動圖紙清單包含視圖選取、順序與紙上尺寸](../assets/screenshots/sheet-placement.png)


</details>
