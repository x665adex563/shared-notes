2026 10 04 created in Discord (railss)
2026 11 15 moved from Discord (railss)

py 筆記
建立 Tkinter 的主視窗，然後把它隱藏起來 (先準備 Tkinter 環境，等等用它跳出選擇資料夾視窗)
```py
    root = Tk()
    root.withdraw()
```
跳出「選擇資料夾」視窗 > 使用者選擇 > 函式回傳「選到的資料夾路徑」 > folder = 把回傳值存起來
```py
    folder = filedialog.askdirectory(title="選擇漫畫資料夾")
```
取得 folder 的路徑最後的名稱
```py
    comic_name = os.path.basename(folder)
```
```py
組合路徑 並存入 viewer，D:\comic_library_viewer\_comic_viewer_output\海賊王
(OUTPUT_ROOT 是從 viewer.py 取得的輸出根目錄)

    viewer = os.path.join(OUTPUT_ROOT, comic_name)
```
有資料夾就用，沒有就創一個
```py
    os.makedirs(viewer, exist_ok=True)
```
建立一個 HTML 檔案名稱，檔名就是漫畫名稱 + .html
```py
index_name = f"{comic_name}.html"
```

執行 generate_index_html 並傳入 四個參數
```py
generate_index_html(
    folder,
    viewer,
    index_name,
    library_root=folder
)
```
組合 viewer 和 index_name，取得 HTML 檔案的完整路徑，再用預設瀏覽器開啟
```py
    webbrowser.open(os.path.join(viewer, index_name))
```
如果 all_item 沒有資料，就設成 none。如果 all_item 是 none，就 變成一個空列表 ( [] )
意思是，確保 all_item 一定要是一個 List，之後可以安心塞資料
```py
def generate_index_html(
    all_items=None,
):
...
    if all_items is None:
        all_items = []
```

把 folder 裡面的所有名稱一個一個拿出來當 d，然後把 folder/d 組成完整路徑，檢查它是不是資料夾；是的話，就把 d 這個名稱放進 subdirs

暫定一個變數 d (用完就沒了，因為沒有 = 去賦予值，他只是個小籃子。所以接下來程式碼裡面的 d 跟這裡的 d 無關)
把 folder 裡掃描到的名稱依序放入 d
如果 folder/d 對應的路徑是資料夾，就把 d 存入 subdirs  (os 是 Python 用來處理作業系統的功能模組)
```py
subdirs = [
    d
    for d in os.listdir(folder)
    if os.path.isdir(os.path.join(folder, d))
]
```
把檔名結尾是圖片檔 的檔案暫時存入 f 後，用 自然排序(自定義的natural_sort_key) 去排序，存入 image 裡
```py
        images = sorted(
            [
                f
                for f in os.listdir(d_path)
                if f.lower().endswith(IMAGE_EXTS)
            ],
            key=natural_sort_key
        )
```
如果 images 存在，創造一個 ViewerItem (內含四個參數(圖片)) 後 存入 item，然後把 item 存入 image_items
否則，創造一個 ViewerItem (內含四個參數(資料夾)) 後 存入 item，然後把 item 存入 folder_items
```py
        if images:
            item = ViewerItem(
                name=d,
                path=d_path,
                images=images,
                type="image"
            )
            image_items.append(item)
        else:
            item = ViewerItem(
                name=d,
                path=d_path,
                images=[],
                type="folder"
            )
            folder_items.append(item)
```
把 folder_items 依照裡面的 name 做自然排序 (因為四個屬性裡面只要用 name 這個屬性排序，所以需要key=lambda才能實行這個功能)
```py
    folder_items.sort(key=lambda item: natural_sort_key(item.name))
```

用 前後章節名稱 是否是 數字 來判斷是不是 001 002 (第一話 第二話) 的關係 (這有一個問題，就是章節是 "第一話" "第二話" 的話，就掃不到)
定義一個變數 item
把剛剛的 items 存入 item
找同時符合 image 且 名字是純數字的，存入 chapter_items
```py
    chapter_items = [
        item
        for item in items
        if item.type == "image" and item.name.isdigit()
    ]
```
用 open(html_file, "w", encoding="utf-8") 開啟檔案(暫定為f)，讓 f 執行 write(template)，把 template 寫入檔案
開啟 html_file 檔案路徑的檔案、
用 write 模式打開 (預設是"r"讀取模式，沒寫"w"的話會無法執行 write 指令)、
文字檔案使用 utf-8 編碼 (因為有中英日文)， 暫時稱他為 f (使用完 python 會自動把檔案關閉)
```py
   with open(html_file, "w", encoding="utf-8") as f:
        f.write(template)
```
如果是圖片的話，就去圖片頁處理
不是圖片的話，就把自己執行一次 generate_index_html()
```py
if item.type == "image":
    ...
else:
    sub_index = f"{item.name}.html"

    generate_index_html(...)
```
```py
generate_chapter_html()
① 找圖片
images = sorted(...)
        ↓
② 決定 HTML 檔名
html_file = ".../001.html"
        ↓
③ 組裝 HTML 內容
template = render_chapter_template(...)
        ↓
④ 真正寫入硬碟
f.write(template)
```

處理資料流程
```py
懶人包
碰到「有圖片的資料夾」→ 產生圖片頁 .html
碰到子資料夾 → 遞迴進去
子資料夾全部處理完 → 回來產生這一層的目錄 .html
```
在 漫畫庫 掃描 動畫化、還沒動畫化 > 得到兩個 ViewerItem (動畫化 → type="folder"、還沒動畫化 → type="folder")

開始 for item in items (先從 動畫化 資料夾 開始)
掃描 動畫化 資料夾 > 得到兩個 ViewerItem (一拳超人 → type="image"、overlord → type="image") > 分別走進 漫畫頁 產生流程，產生 一拳超人.html 和 overlord.html)
動畫化資料夾內的 子資料夾 都處理完了 > 產生 動畫化資料夾的.html

掃描 還沒動畫化 資料夾 > 得到兩個 ViewerItem ... 同上，得到 兩個.html 和 還沒動畫化 資料夾的.html

處理完  動畫化、還沒動畫化 資料夾後，最後才生成 漫畫庫.html

所有的.html檔案是放在同一個資料夾裡統一管理，但不影響結構
```py
原始資料：

漫畫庫/
├── 動畫化/
│   ├── 一拳超人/
│   └── overlord/
└── 還沒動畫化/
    ├── 漫畫A/
    └── 漫畫B/
```

```py
漫畫庫
│
├─ 掃描
│   ├─ 動畫化 → ViewerItem(type="folder")
│   └─ 還沒動畫化 → ViewerItem(type="folder")
│
├─ for item in items
│
├── 動畫化
│   │
│   ├─ 掃描
│   │   ├─ 一拳超人 → ViewerItem(type="image")
│   │   └─ overlord → ViewerItem(type="image")
│   │
│   ├─ 一拳超人
│   │   └─ → 漫畫頁產生流程
│   │        ↓
│   │      掃描圖片
│   │        ↓
│   │      準備圖片 HTML
│   │        ↓
│   │      找到 CSS / JS 路徑
│   │        ↓
│   │      load chapter.html
│   │        ↓
│   │      render_chapter_template()
│   │        ↓
│   │      把資料(HTML參數/CSS/JS)塞進 Template
│   │        ↓
│   │      f.write(template)
│   │        ↓
│   │      一拳超人.html
│   │
│   ├─ overlord
│   │   └─ → 同上 → overlord.html
│   │
│   └─ 子項目全部處理完
│       ↓
│      load index.html
│       ↓
│      render_index_template()
│       ↓
│      把動畫化這層的資料塞進 Template
│       ↓
│      f.write(template)
│       ↓
│      動畫化.html
│
├── 還沒動畫化
│   │
│   ├─ 掃描
│   │   ├─ 漫畫A → ViewerItem(type="image")
│   │   └─ 漫畫B → ViewerItem(type="image")
│   │
│   ├─ 漫畫A
│   │   └─ → 漫畫頁產生流程 → 漫畫A.html
│   │
│   ├─ 漫畫B
│   │   └─ → 漫畫頁產生流程 → 漫畫B.html
│   │
│   └─ 子項目全部處理完
│       ↓
│      render_index_template()
│       ↓
│      f.write(template)
│       ↓
│      還沒動畫化.html
│
└─ 所有子項目全部處理完
    ↓
   render_index_template()
    ↓
   f.write(template)
    ↓
   漫畫庫.html
```

開啟 INDEX_TEMPLATE_PATH 指定的檔案，用讀取模式讀取它的內容，再透過 return 傳出去，讓其他地方可以使用
```py
def load_index_template():
    with open(INDEX_TEMPLATE_PATH, "r", encoding="utf-8") as f:
        return f.read()
```
