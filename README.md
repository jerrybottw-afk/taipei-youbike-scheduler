# Taipei YouBike 2.0 Scheduler

台北市 YouBike 2.0 即時開放資料定時排程收集工具，每 3 分鐘自動抓取啟用站點資訊並寫入本地 SQLite 資料庫。

## 資料視覺化預覽

### 收集總覽（行政區站點數與可借／可還趨勢）
![台北市 YouBike 2.0 即時資料收集總覽](docs/images/data_overview.png)

### 站點分布與即時車輛充足率
![台北市 YouBike 2.0 站點分布與即時車輛充足率](docs/images/station_map.png)

## 執行流程

```mermaid
flowchart LR
    A["啟動 get_ubike.py"] --> B["建立 taipei 資料表"]
    B --> C["呼叫台北市 YouBike 2.0 API"]
    C --> D["篩選 act == '1' / 去空值與重複"]
    D --> E["INSERT OR IGNORE 寫入 ubikeV2.db"]
    E --> F["每 3 分鐘排程重複執行"]
    F --> C
```

## 專案結構

```text
ubike_schedule/
├── get_ubike.py        # 排程主程式（抓取 API、清洗、寫入 SQLite）
├── run_ubike.bat       # Windows 啟動腳本
├── requirements.txt    # Python 相依套件清單
└── docs/
    └── images/         # README 資料預覽圖
```

> `ubikeV2.db` 因檔案持續成長，已列入 `.gitignore`，執行程式後會自動建立。

## 資料表結構（`taipei`）

主鍵：`PRIMARY KEY (mday, updateTime, sno)`

| 欄位 | 型別 | 說明 |
| :--- | :--- | :--- |
| `mday` | `datetime` | 資料異動時間 |
| `updateTime` | `datetime` | 平台更新時間 |
| `sarea` | `text` | 行政區 |
| `sno` | `text` | 站點代號 |
| `sna` | `text` | 站點名稱 |
| `ar` | `text` | 站點地址 |
| `latitude` | `real` | 緯度 |
| `longitude` | `real` | 經度 |
| `act` | `text` | 站點狀態（`1` 為營運中） |
| `Quantity` | `integer` | 總停車格數 |
| `available_rent_bikes` | `integer` | 目前可借車輛數 |
| `available_return_bikes` | `integer` | 目前可還空位數 |

## 安裝與使用

```powershell
pip install -r requirements.txt
python get_ubike.py
```

或直接執行 `run_ubike.bat`（內建切換至 `C:\app\ubike_schedule` 後啟動，若移動專案資料夾請同步調整路徑）。

- 資料來源：`https://tcgbusfs.blob.core.windows.net/dotapp/youbike/v2/youbike_immediate.json`
- 停止排程：在終端機按下 `Ctrl + C`
