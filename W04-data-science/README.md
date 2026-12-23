# 第四周學習紀錄

## 專案名稱與簡介
-目的:資料處理、轉換、分析得到想要的數據
-主題:學生數據分析
## 執行畫面 / 圖表 / 網頁連結
-Class Data Explorer 程式碼
<img width="244" height="54" alt="image" src="https://github.com/user-attachments/assets/57646e8d-2e68-4835-8551-f3c506928725" />  

-高分與不及格篩選
<img width="276" height="214" alt="image" src="https://github.com/user-attachments/assets/e57fa25a-7b92-4d5e-ab13-2b1006288071" />


## 如何執行這支程式
### 1. 讀取 CSV 檔案:
利用  df = pd.read_csv('data.csv')

### 2. 基本統計:
平均值 df["math"].mean()
最高分 df["math"].max()
最低分 df["math"].min()
中位數 df["math"].median()

條件篩選:利用 布林遮罩過濾資料表

### 3. 輸出結果

## 觀察結果
- ### 向量化運算
    : 不須用用到迴圈，直接宣告即可，對整欄資料下達指令

- ### 資料規模和欄位資訊如何掌握
    : 利用df.shape #回傳格式 (列數, 欄數)和df.columns 列出所有變數名稱，方便後續選取資料
