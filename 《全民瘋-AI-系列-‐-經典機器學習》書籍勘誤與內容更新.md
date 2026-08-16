感謝您購買《全民瘋 AI 系列 - 經典機器學習》。雖然在出版過程中，書稿已經過多次校對與覆閱，但仍難免會有疏漏或錯誤。另外，由於 scikit-learn 等資料科學套件更新速度相當快，我也會在本網站適時提供相關內容的補充與修正資訊。

若您在閱讀過程中發現任何問題或錯誤，誠摯邀請您透過「[issue回報](https://github.com/andy6804tw/crazyai-ml/issues)」告訴我。非常感謝您的寶貴意見，我將會根據回報內容盡快更新「勘誤表」。

| 頁碼／程式 | 問題類型 | 原文／程式摘錄 | 修正 |
| --- | --- | --- | --- |
| 第 2-9 頁 | 文字敘述 | …每個直方圖的高度表示對應「玻璃」類型的… | 將「玻璃」改為「鳶尾花（Iris）」 |
| 第 2-21 頁 程式 2.13 | 程式碼／警告 | median = df['Value'].mean()<br>df.loc[outliers, 'Value'] = median<br>觸發 FutureWarning | 1. 欄位先轉成浮點數：<br>df['Value'] = df['Value'].astype('float64')<br>再做替換<br><br>2. 或取整再替換：<br>mean_value = int(df['Value'].mean())<br>df.loc[outliers, 'Value'] = mean_value |
| 第 2-29 頁 程式 2.31 | 輸出結果標示 | 輸出名稱應為 MinMax Scaler，而非 StandardScaler | 標題與程式皆使用 MinMaxScaler，輸出名稱同步修正：<br>![](https://github.com/user-attachments/assets/5c94eca8-7e4c-4d5b-b282-2eee55b4ecde) |
| 第 2-42 頁 | 公式排版 | ι 是資料集的平均值；ó 是資料集的標準差 | 將「ι」改為「μ」，將「ó」改為「σ」 |
| 第 2-49 頁 程式 2.34 | 程式碼誤植 | 範例誤用 MinMaxScaler | 將整段程式改為 StandardScaler：<br>![](https://github.com/user-attachments/assets/17b729eb-741e-4f90-af0c-d9fdccc237c7) |
| 第 3-6 頁 程式 3.2 | 程式碼誤植 | plt.scatter('Annual Income (k$)') | plt.xlabel('Annual Income (k$)') |
| 第 5-12 頁 程式 5.4 | 程式碼說明補充 | 書中僅示範 `train_test_split`，未明確說明特徵 X 與目標變數 y 的分離 | 補充說明需先將資料分為特徵與目標變數：<br>X = df_data.drop('target', axis=1)<br>y = df_data['target'] |
| 第 6-26 頁 程式 6.5 | 程式碼缺漏 | 程式中呼叫 `scatter.legend_elements()`，但前面未定義 `scatter` 變數 | 在繪製散佈圖時先接住回傳物件：<br><br># 繪製散佈圖<br>scatter = plt.scatter(X_embedded[:, 0], X_embedded[:, 1], c=y, cmap=plt.cm.Paired)<br># 添加圖例<br>plt.legend(*scatter.legend_elements(), title="Digits", bbox_to_anchor=(1, 0.8))<br>plt.xlabel('T-SNE 1')<br>plt.ylabel('T-SNE 2')<br>plt.show() |
| 第 6 章 程式 6.8、6.10、6.12、6.14、6.16 | 程式碼缺漏 | 書中與範例程式皆僅繪製散點圖，未加入圖例顯示，導致不同類別顏色對應不易辨識 | 於繪製散點圖後補上圖例設定：<br><br># 繪製散點圖<br>scatter = plt.scatter(X0, X1, c=y, cmap=plt.cm.Paired, s=20, edgecolors='k')<br># 添加圖例<br>plt.legend(*scatter.legend_elements(), title="Digits", bbox_to_anchor=(1, 0.8))<br><br>使各類別在視覺化結果中能清楚對應與辨識 |
| 第 6-34 頁 程式 6.12 | 程式碼說明補充 | 模型使用 `C=1`，但圖表標題固定寫成 `C=5`：<br>plt.title(f'C=5\nSVC with polynomial (degree 3) kernel\n Accuracy: {accuracy:.2f}') | 改用變數統一管理參數，確保模型設定與標題顯示一致：<br><br>param_c = 1<br>poly_svc_model = svm.SVC(..., C=param_c)<br>...略...<br>plt.title(f'C={param_c}\nSVC with polynomial (degree 3) kernel\n Accuracy: {accuracy:.2f}') |
| 第 6-41 頁 6.4.1 | 文字敘述 | 文中提到 Kaggle 資料集包含 100 筆資料 | 修正為 30 筆 |
| 第 6-42 頁 程式 6.17 | 程式碼誤植 | df_data = pd.read_csv('../dataset/auto_mpg.csv') | 修正為正確的資料集檔名：<br>df_data = pd.read_csv('../dataset/SalaryData.csv') |
| 第 8-12 頁 8.3 | 資料來源／連結更新 | 「隨機森林（分類）實務應用：糖尿病罹患檢測」原提供的 Kaggle 資料集下載連結已失效 | 更新糖尿病資料集來源，可改由 GitHub 取得 `diabetes.csv`：<br>https://github.com/mtalibfarooq/Machine_Learning_Diabetes_Dataset |
| 第 8-13 頁 程式 8.1 | 程式碼誤植 | df_data = pd.read_csv('../dataset/auto_mpg.csv') | 修正為正確的糖尿病資料集檔名：<br>df_data = pd.read_csv('../dataset/diabetes.csv') |
| 第 8-16 頁 程式 8.5 | 程式碼誤植 | 程式說明為「將數值為 0 的特徵以中位數取代」，但程式使用：<br>zero_features_median = df_data[zero_features].mean() | 將 `mean()` 修正為 `median()`：<br>zero_features_median = df_data[zero_features].median() |
| 第 8-16 頁 程式 8.6 | 程式碼缺漏 | 程式使用 Seaborn 的 `histplot()` 繪製直方圖，但範例中缺少相關套件匯入 | 在程式前補上相關套件：<br>from matplotlib import pyplot as plt<br>import seaborn as sns<br><br>若使用 Jupyter Notebook／Colab，也可加入：<br>%matplotlib inline |
| 第 9-4 頁 圖 9.4 | 圖片說明缺漏 | 圖片未附上對應說明文字 | 補上圖片說明：「圖 9.4　偏差與變異的關係示意」 |


感謝以下讀者協助回報勘誤與提供寶貴建議：
- [lancelotyang1225](https://github.com/lancelotyang1225)
- 輝哥