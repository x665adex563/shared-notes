2026 08 05 created in Discord (railss)
2026 11 15 moved from Discord (railss)

admin-layout-ui

git checkout -b feat/admin-layout-ui

1.建立後台 分頁名稱
app/controllers/admin/products_controller.rb
```ruby
layout "admin"
```

touch app/views/layouts/admin.html.erb

git status
git add app/controllers/admin/products_controller.rb app/views/layouts/admin.html.erb
git commit -m "feat(admin-layout): 設定後台 layout 以及側邊選單"

git commit -m "feat(admin-layout): set admin layout and sidebar for admin pages"

config/locales/en.yml
```yml
en:
  admin:
    layout:
      title: "Admin | JD Store"
      app_name: "JD Store Admin"
      header: "Admin Panel"
      back_to_store: "← Back to Store"

    navbar:
      products: "Products"
      orders: "Orders"
```

git status
git add config/locales/en.yml
git commit -m "feat(i18n): 新增 admin layout 與 navbar 的英文翻譯"

git commit -m "feat(i18n): add admin layout and navbar translations"
