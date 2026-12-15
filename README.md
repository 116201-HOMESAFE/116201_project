災有所備



# 災有所備 HomeSafe

家庭防災管家網頁專題（功能規劃中），使用 Django 開發。

## 協作規則

1. Git 設定請使用自己的名字，以及綁定 GitHub 帳號的信箱。
2. 開工前先拉取（Pull），確保拿到最新版本。
3. 建議開自己的分支開發，完成後再合併回 main。
4. 禁止強制推送（Force push），推不上去時先 Pull，有問題來找組長。
5. 提交說明要寫清楚改了什麼，例如「新增登入頁表單」。
6. 每個檔案開頭寫註解，說明作者、用途、用在哪個頁面：

    # 作者：學號 姓名 / 用途：使用者登入 / 使用頁面：login.html
7. 金鑰、密碼、API 金鑰一律寫在 .env，不可寫進程式或貼到群組。


## 第一次下載後的環境設定

在專案資料夾開啟 CMD，依序輸入：

    py -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt

確認最前面出現 (venv) 後，產生自己的金鑰：

    python -c "import secrets; print(secrets.token_urlsafe(50))"

輸入 notepad .env 建立新檔，寫入一行（換成剛剛印出的亂碼，等號兩邊不留空格）：

    SECRET_KEY=把你的亂碼貼在這裡

最後建立資料庫：

    python manage.py migrate

## 日常啟動

每次開新的 CMD：

    venv\Scripts\activate
    python manage.py runserver

瀏覽器開啟 127.0.0.1:8000 即可看到網站，按 Ctrl + C 停止。
若有人更新了 requirements.txt，拉取後請再執行一次 pip install -r requirements.txt。


## 分工

| 成員 | 負責項目 |
|------|----------|
| 待補 | 待補 |