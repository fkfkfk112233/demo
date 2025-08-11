# Django 學生/老師 API 專案

本專案是一個使用 Django 5 + Django REST Framework (DRF) 建立的簡易 API，提供學生與老師的基本資料查詢。

## 主要功能
- 查詢所有學生資料，包含學生姓名與所屬老師姓名。

## 專案結構
- `api/`：主要 app，包含 models、views、serializers、urls。
- `school/`：Django 專案設定。
- `main.py`：簡單的 Python 執行入口（非 Django 啟動用）。

## 安裝與啟動
1. 安裝依賴（建議使用虛擬環境）：
	 ```bash
	 pip install django djangorestframework
	 ```
2. 資料庫遷移：
	 ```bash
	 python manage.py migrate
	 ```
3. 啟動伺服器：
	 ```bash
	 python manage.py runserver
	 ```

## API 說明
- 取得所有學生資料：
	- `GET /api/student`
	- 回傳範例：
		```json
		[
			{
				"id": 1,
				"name": "Alice",
				"teacher_name": "aaa"
			},
			...
		]
		```

## 其他
- 可透過 Django admin 管理學生與老師資料。
- 預設資料庫為 SQLite。

---