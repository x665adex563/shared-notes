2026 10 02 created in Discord (railss)
2026 11 15 moved from Discord (railss)

js 筆記
JS的架構大致上有
1.掛上同一個物件 統一管理 (共用命名空間 Namespace)
window是瀏覽器提供的全域物件 / ChapterApp是自己建立的屬性(掛在window上) / 有的話就用，沒有的話就創一個
```js
window.ChapterApp = window.ChapterApp || {};
```
其他的JS就可以把 自己的功能 掛到 這個 ChapterApp 共用物件上 統一管理
```js
window.ChapterApp.initPageNavigation = function () {
  // 初始化頁面導覽
}
```

2.導入 每個 小功能/資料  需要的參數 (依賴注入 Dependency Injection)
```js
window.ChapterApp.initPageNavigation = function ({
  pageSelect,
  images,
  getReadingMode,
}) {
  // 使用傳入的依賴
};
```

3.回傳 一個物件 (包含兩個函式) (最後面 return 的內容) (內部函式與回傳值)
let：值會被變動 (允許重新指定變數的值)
(例如 A = 10 再指定 A = 20 可以覆蓋)

const：建立不能重新指定的變數 (用來保存資料、物件，甚至函式)，避免意料之外的變動 (防止變數被重新指定，但物件內部仍可修改)
(例如 A = 10 再指定 A = 20 不能覆蓋，但 A 底下的物件的屬性 name: "Tom" 能改成 name: "Jerry")

function：定義函式，把一段動作或邏輯包裝起來，可以在需要時呼叫執行
```js
window.ChapterApp.initPageNavigation = function ({
  pageSelect,
  images,
}) {
  let currentPage = 0;

  function getCurrentPage() {
    return currentPage;
  }

  function updatePage() {
    // 更新頁碼
  }

  return {
    getCurrentPage,
    updatePage,
  };
};
```

4.初始化 & js運作
會有一個地方負責初始化 (當進入這個頁面時，會 準備資料、啟動模組、建立監聽器、設定初始閱讀畫面)
實際上 點擊 滑鼠左鍵 翻頁時，只有 負責這個事件&翻頁功能 的 js 群在運作

5.
把 initUIVisibility這個函式 掛到 ChapterApp 上
```js
window.ChapterApp.initUIVisibility = function () {
```
定義一個變數 uiHideTimer 用來儲存計時器的識別值
```js
 let uiHideTimer;
```
使用場景。在 目前的 HTML文件(document) 找 id="back"元素 (getElementById("back"))，儲存在 back變數 裡面
從 back 這個 HTML 元素的 class 裡面移除 ui-hidden這個 CSS class (back和ui-hidden是自定義的，classList和remove是系統內建的)
意思是 讓 back 出現 (移除隱藏)
```js
  const back = document.getElementById("back");
  function showUI() {
    back.classList.remove("ui-hidden");
```
取消一個 setTimeout 建立的計時器(uiHideTimer)。clearTimeout 跟 setTimeout 是一組的

```js
    clearTimeout(uiHideTimer);
```

如果滑鼠停在 back 的UI上， 則 結束 當前函式的流程
if (符合狀態) 則執行 {return;} 則 結束 當前函式的流程
檢查 back 這個 HTML 元素，目前是否符合 :hover 這個 CSS 狀態。符合則 結束 當前函式的流程
```js
    if (
      back.matches(":hover")
    ) {
      return;
    }
```
當滑鼠離開 back 元素時，執行 showUI()
```js
  back.addEventListener("mouseleave", showUI);
```
讓呼叫 initUIVisibility() 的外部程式可以 取得並使用 function showUI 和 hideUI
例如在 chapter.js 裡面呼叫，就能在 chapter.js 內使用
```js
  return {
    showUI,
    hideUI,
  };
```
在 chapter.js 統一管理從html拿到的元素 和 初始化流程 和 每個.js需要用的變數/函式(這個用ES module能簡化)
```js
const { showUI, hideUI } = ChapterApp.initUIVisibility(); 
```
