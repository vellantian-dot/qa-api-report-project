QA API Homework

專案用途
========
此專案會抓取 API 資料，將欄位轉為中文，產生 Excel 報表、計算遊戲勝率，並將結果上傳至 Google Sheet。

環境準備
========
請先安裝專案使用的 Python 套件：

    pip install requests pandas openpyxl gspread google-auth pytest

如要執行 Google Sheet 上傳，請將服務帳戶憑證檔命名為 credentials.json，放在專案根目錄。此檔案包含敏感資訊，請勿提交至 Git。

執行報表流程
============
執行：

    python main.py

流程會：

1. 抓取 API 資料。
2. 將欄位名稱轉為中文。
3. 產生 winlose_report.xlsx 原始報表。
4. 計算各遊戲勝率，產生 game_win_rate.xlsx。
5. 對勝率超過 5% 的項目輸出警示並寫入 logs/warning.log。
6. 上傳勝率報表至 Google Sheet。

執行測試與 Allure 報表
=======================
執行測試：

    python -m pytest --alluredir=allure-results

產生 Allure 報表：

    allure generate allure-results -o allure-report --clean

開啟報表：

    allure open allure-report

測試涵蓋 API 回傳、Excel 產生、警示紀錄及中文欄位轉換。
