2026 07 22 created in Discord (railss)
2026 11 15 moved from Discord (railss)

devise-auth-navbar

1.先搭骨架 (Layout + 共用 Partial)
2.建立測試頁面 (確認 layout + partial 正常渲染)
3.加入 Flash 功能
4.安装 Devise (登入系統)
5.實作互動效果 (Dropdown + JS)
6.設定小圖標

git checkout -b feat/devise-auth-navbar

4.安装 Devise (登入系統)
Gemfile
```ruby
gem "devise"
```
```bash
bundle install
```
(產生會員系統的必要檔案！(以下三行))
(讓 插件 在 專案裡生效！)
```bash
rails g devise:install
rails g devise user
rails db:migrate
```

app/views/shared/_navbar.html.erb (主navbar，管理排版 和 判斷登入狀態)
```erb
<nav class="bg-slate-900 shadow-sm">
  <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
    <div class="flex h-16 items-center justify-between">

      <!-- Left: Brand -->
      <div class="flex items-center space-x-6">
        <%= link_to root_path, class: "text-xl font-semibold tracking-tight text-white" do %>
          JDStore
        <% end %>
      </div>

      <!-- Right: Auth actions -->
      <div class="flex items-center gap-3">
        <% if user_signed_in? %>
          <%= render "shared/navbar_user" %>
        <% else %>
          <%= render "shared/navbar_guest" %>
        <% end %>
      </div>

    </div>
  </div>
</nav>
```

app/views/shared/_navbar_guest.html.erb (未登入用戶的navbar)
```erb
<div class="flex items-center gap-2">
  <%= link_to "註冊",
      new_user_registration_path,
      class: "rounded-md px-3 py-2 text-sm font-medium text-gray-200 transition hover:bg-slate-800 hover:text-white" %>

  <%= link_to "登入",
      new_user_session_path,
      class: "rounded-md bg-white px-4 py-2 text-sm font-medium text-slate-900 transition hover:bg-gray-100" %>
</div>
```

app/views/shared/_navbar_user.html.erb (已登入用戶的navbar)
```erb
<div class="relative" data-controller="dropdown">
  <button
    type="button"
    data-action="click->dropdown#toggle"
    class="flex items-center gap-2 rounded-md px-3 py-2 text-sm font-medium text-gray-200 transition hover:bg-slate-800 hover:text-white focus:outline-none">

    <span class="max-w-[220px] truncate">
      Hi, <%= current_user.email %>
    </span>

    <svg
      class="h-4 w-4 flex-shrink-0 transition duration-150"
      data-dropdown-target="icon"
      fill="none"
      viewBox="0 0 24 24"
      stroke="currentColor">
      <path stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M19 9l-7 7-7-7" />
    </svg>
  </button>

  <div
    data-dropdown-target="menu"
    class="absolute right-0 top-full z-50 hidden pt-2">
    <div class="w-48 rounded-xl border border-gray-200 bg-white py-2 shadow-xl">
      <%= link_to account_orders_path,
          class: "flex items-center px-4 py-2 text-sm text-gray-700 transition hover:bg-gray-50" do %>
        <i class="fa-solid fa-receipt w-5 mr-2 text-gray-400 text-center"></i>
        <%= t("navbar.my_orders") %>
      <% end %>

      <%= link_to destroy_user_session_path,
          data: { turbo_method: :delete },
          class: "flex items-center px-4 py-2 text-sm text-gray-700 transition hover:bg-gray-50" do %>
          <i class="fa-solid fa-right-from-bracket w-5 mr-2 text-gray-400 text-center"></i>
          登出
      <% end %>

    </div>
  </div>
  
</div>
```

開關下拉式選單按鈕的js
（hover負責外觀，JS負責行為，因為手機版不一定能執行hover的行為）
app/javascript/controllers/dropdown_controller.js
```js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["menu", "icon"]

  connect() {
    this.opened = false
    document.addEventListener("click", this.handleOutsideClick)
  }

  disconnect() {
    document.removeEventListener("click", this.handleOutsideClick)
  }

  toggle(event) {
    event.stopPropagation()
    this.opened ? this.close() : this.open()
  }

  open() {
    this.menuTarget.classList.remove("hidden")
    this.iconTarget.classList.add("rotate-180")
    this.opened = true
  }

  close() {
    this.menuTarget.classList.add("hidden")
    this.iconTarget.classList.remove("rotate-180")
    this.opened = false
  }

  handleOutsideClick = (event) => {
    if (!this.element.contains(event.target)) {
      this.close()
    }
  }
}
```

```bash
git status
git add Gemfile Gemfile.lock \
        config/initializers/devise.rb \
        config/locales/devise.en.yml \
        db/migrate/*_devise_create_users.rb \
        db/schema.rb \
        app/models/user.rb \
        config/routes.rb \
        app/views/shared/_navbar.html.erb \
        app/views/shared/_navbar_guest.html.erb \
        app/views/shared/_navbar_user.html.erb \
        app/javascript/controllers/dropdown_controller.js
git commit -m "feat(auth): 建立 Devise 認證系統並整合導覽列登入/登出 UI"

git commit -m "feat(auth): add Devise authentication with navbar integration"
```

5.設定小圖標
app/views/layouts/application.html.erb (從網路下載一份 Font Awesome 的 CSS 樣式檔)
```erb
<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" rel="stylesheet">
```
app/views/shared/_navbar_user.html.erb (登出按鈕新增小圖標)
```erb
      <%= link_to destroy_user_session_path,
          data: { turbo_method: :delete },
          class: "block px-4 py-2 text-sm text-gray-700 transition hover:bg-gray-50" do %>
          <i class="fa-solid fa-right-from-bracket mr-2"></i>
          登出
      <% end %>
```

```bash
git status
git add app/views/layouts/application.html.erb \
        app/views/shared/_navbar_user.html.erb

git commit -m "feat(ui): 新增 Font Awesome 登出圖示"

git commit -m "feat(ui): add Font Awesome logout icon"
```
