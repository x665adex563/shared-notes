2026 07 22 created in Discord (railss)
2026 11 15 moved from Discord (railss)

layout-and-flash

1.先搭骨架 (Layout + 共用 Partial)
2.建立測試頁面 (確認 layout + partial 正常渲染)
3.加入 Flash 功能
4.安装 Devise (登入系統)
5.實作互動效果 (Dropdown + JS)
6.設定小圖標

git checkout -b feat/layout-and-flash

1.建立測試頁面 (可確認後續的 layout + partial 正常渲染)
先拉一個只放 Hello World! 的空頁面，讓他有東西顯示

```bash
rails g controller welcome index
```

app/views/welcome/index.html.erb
```ruby
<div>
  <h1 class="text-5xl text-red-500 font-bold">Welcome#index</h1>
  <p class="text-muted">Rails 7 is ready </p>
</div>
```

config/routes.rb                               (指定首頁路徑到welcome#index)
```bash
root 'welcome#index'
```

```bash
git status
git add app/controllers/welcome_controller.rb \
        app/views/welcome/index.html.erb \
        config/routes.rb
git commit -m "feat(welcome): 建立 Welcome#index 測試頁面"

git commit -m "feat(welcome): create Welcome#index test page"
```

2.先搭骨架 (Layout + 共用 Partial)
```bash
mkdir app/views/shared

touch app/views/shared/_navbar.html.erb (主navbar，控制切換)
touch app/views/shared/_navbar_guest.html.erb (未登入用戶的navbar)
touch app/views/shared/_navbar_user.html.erb (已登入用戶的navbar)
```
```bash
touch app/views/shared/_footer.html.erb  (footer 加內容，可先留空)
```
```ruby
<footer class="mt-5 py-4 border-t border-gray-200 text-center text-gray-500">
  <p>
    Copyright © <%= Time.current.year %> JDStore
    <br>
    Design by :D
  </p>
</footer>
```
```bash
touch app/views/shared/_flash.html.erb
```
app/views/layouts/application.html.erb (在 application.html.erb 內加入 flashes 這個 partial)
```erb
<body class="bg-gray-50">
  <%= render "shared/navbar" %>

  <main class="container mx-auto mt-4">
    <%= render "shared/flash" %>
    <%= yield %>
  </main>

  <%= render "shared/footer" %>
</body>
```

```bash
git status
git add app/views/shared/_navbar.html.erb \
        app/views/shared/_navbar_guest.html.erb \
        app/views/shared/_navbar_user.html.erb \
        app/views/shared/_footer.html.erb \
        app/views/shared/_flash.html.erb \
        app/views/layouts/application.html.erb

git commit -m "feat(ui): 建立基本 layout 與共用 partials"

git commit -m "feat(ui): create basic layout and shared partials"
```

3.加入 Flash 功能
app/views/shared/_flash.html.erb
```erb
<% flash.each do |type, message| %>
  <% color_classes = case type.to_sym
     when :notice then "bg-green-100 border-green-400 text-green-700"
     when :alert  then "bg-red-100 border-red-400 text-red-700"
     when :warning then "bg-yellow-100 border-yellow-400 text-yellow-700"
     else "bg-blue-100 border-blue-400 text-blue-700"
     end %>

  <div class="border px-4 py-3 rounded relative <%= color_classes %>" role="alert">
    <span class="block sm:inline"><%= message %></span>
    <button onclick="this.parentElement.style.display='none'" 
            class="absolute top-0 bottom-0 right-0 px-4 py-3 font-bold text-xl">
      ×
    </button>
  </div>
<% end %>
```
app/controllers/welcome_controller.rb (加內容for測試功能(ex:早安你好！))
```
  def index
    flash[:notice] = "早安！你好！"
  end
```

```bash
git status
git add app/views/shared/_flash.html.erb \
        app/controllers/welcome_controller.rb
git commit -m "feat(flash): 新增共用 Flash 訊息顯示"

git commit -m "feat(flash): add shared flash messages"
```
