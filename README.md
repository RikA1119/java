# Java 練習

Java 課程的練習作品，從基本輸出、條件判斷，到物件導向與 Swing 視窗程式。

## 內容

| 資料夾 | 主題 | 說明 |
|---|---|---|
| `Java/Java1` | Hello World | 基本文字輸出 |
| `Java/Java2` | if 條件判斷 | 輸入 3、4、5 或 7，印出對應的星號圖形 |
| `Java/Java3` | 三維向量 | 加、減、純量乘法、內積、外積 |
| `Java/Java4` | 3×3 矩陣 | 單位矩陣、轉置、乘法、行列式、反矩陣 |
| `Java/Java5` | 視窗程式：數字計算 | 計算兩數的最大公因數、最小公倍數，並判斷是否互質 |
| `Java/Java6` | 視窗程式：小畫家 | 畫直線、矩形、圓角矩形和實心矩形，可選顏色 |

> `Java5` 和 `Java6` 目前只有編譯後的 `.class` 檔，原始碼待補。

## 執行方式

需要先安裝 JDK。以下指令都在專案根目錄執行。

```bash
# Java1：Hello World
javac -encoding UTF-8 -d out/Java1 Java/Java1/src/j1/helloworld.java
java -cp out/Java1 j1.helloworld

# Java2：星號圖形（執行後輸入 3、4、5 或 7）
javac -encoding UTF-8 -d out/Java2 Java/Java2/src/j2/If_else_test.java
java -cp out/Java2 j2.If_else_test

# Java3：三維向量
javac -encoding UTF-8 -d out/Java3 Java/Java3/src/J3/vector_3D.java Java/Java3/src/J3/vector_3D_test.java
java -cp out/Java3 J3.vector_3D_test

# Java4：3×3 矩陣
javac -encoding UTF-8 -d out/Java4 Java/Java4/src/Matrix3x3.java Java/Java4/src/MatrixTest.java
java -cp out/Java4 MatrixTest

# Java5、Java6：直接執行編譯好的視窗程式
java -cp Java/Java5/bin GUI_GCD_LCM_RP
java -cp Java/Java6/bin Painter
```
