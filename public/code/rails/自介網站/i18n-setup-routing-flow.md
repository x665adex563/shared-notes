2026 07 22 created in Discord (railss)
2026 11 15 moved from Discord (railss)

i18n-setup-routing-flow

1.網站支援哪些語言
2.哪些路由要套用設定
3.根據網址的 locale 設定當前語言，並讓所有產生的 URL 自動帶上該語言參數。
4.切換語言按鈕

git checkout -b feat/i18n-setup

1.網站支援哪些語言
config/application.rb
```ruby
config.load_defaults 8.1
config.i18n.default_locale = :en
config.i18n.available_locales = [:en, :"zh-TW"]
```

2.哪些路由要套用設定
config/routes.rb
```ruby
Rails.application.routes.draw do
  scope "(:locale)", locale: /en|zh-TW/ do
    devise_for :users
    root "welcome#index"
    get "welcome/index"

  end

get "up" => "rails/health#show", as: :rails_health_check
end
```

3.根據網址的 locale 設定當前語言，並讓所有產生的 URL 自動帶上該語言參數。
app/controllers/application_controller.rb
```ruby
before_action :set_locale

def default_url_options
  { locale: I18n.locale }
end

private

def set_locale
  I18n.locale =
    if I18n.available_locales.map(&:to_s).include?(params[:locale])
      params[:locale].to_sym
    else
      I18n.default_locale
    end
end
```

4.切換語言按鈕的partial
```bash
touch app/views/shared/_locale_switcher.html.erb
```
```erb
<div data-controller="dropdown" class="relative inline-block">
  <!-- Button -->
  <button
    type="button"
    data-action="click->dropdown#toggle"
    class="inline-flex items-center gap-2 rounded-lg bg-gray-100 px-3 py-2 text-sm font-medium text-gray-800 hover:bg-gray-200">

    <span>
      <%= I18n.locale == :en ? "EN" : "中文" %>
    </span>

    <svg class="h-4 w-4 transition-transform"
         data-dropdown-target="icon"
         fill="none"
         stroke="currentColor"
         viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
            d="M19 9l-7 7-7-7" />
    </svg>
  </button>

  <!-- Dropdown -->
  <div
    data-dropdown-target="menu"
    class="absolute right-0 z-50 mt-2 w-32 rounded-lg border bg-white shadow-lg hidden">

    <%= link_to url_for(locale: :en, only_path: true),
        class: "block px-4 py-2 text-sm hover:bg-gray-100 #{'bg-gray-50 font-bold' if I18n.locale == :en}" do %>
      English
    <% end %>

    <%= link_to url_for(locale: :"zh-TW", only_path: true),
        class: "block px-4 py-2 text-sm hover:bg-gray-100 #{'bg-gray-50 font-bold' if I18n.locale == :"zh-TW"}" do %>
      中文
    <% end %>
  </div>
</div>
```

5.加入按鈕
app/views/shared/_navbar.html.erb
```erb
      <div class="flex items-center gap-3">
        <%= render "shared/locale_switcher" %>

        <% if user_signed_in? %>
          <%= render "shared/navbar_user" %>
        <% else %>
          <%= render "shared/navbar_guest" %>
        <% end %>
      </div>
```

6.驗證功能有沒有實裝
app/views/welcome/index.html.erb
```erb
<p>Current locale: <%= t(".test") %></p>
```
```bash
touch config/locales/en.yml
```
```yml
en:
  welcome:
    index:
      test: "en test"
```
```bash
touch config/locales/zh-TW.yml
```
```yml
zh-TW:
  welcome:
    index:
      test: "zh-TW 測試"
```

```bash
git status
git add config/application.rb config/routes.rb \
        app/controllers/application_controller.rb \
        app/views/shared/_navbar.html.erb \
        app/views/shared/_locale_switcher.html.erb \
        app/views/welcome/index.html.erb \
        config/locales/en.yml \
        config/locales/zh-TW.yml
git commit -m "feat(i18n): 新增 i18n 語系路由、Controller locale 設定與導覽列語言切換功能"

git commit -m "feat(i18n): add locale routing, controller support, and navbar language switcher"
```
