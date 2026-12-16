2026 08 05 created in Discord (railss)
2026 11 15 moved from Discord (railss)

admin-auth

必須先登入後，才能進入
必須要有admin權限，才能進入
建立 admin和admin? 判斷式 和 is_admin 參數 (boolean) (為了判斷是否為admin)

修改後台 分頁名稱(layout) + 新增後台 瀏覽頁面(layouts/admin.html.erb)
(http://localhost:3000/admin/products)

git checkout -b feat/admin-auth

1.必須先登入後，才能進入
2.必須要有admin權限，才能進入
app/controllers/admin/profiles_controller.rb
```ruby
before_action :authenticate_user!
before_action :admin_required
```

**3.建立 admin 判斷式**
app/controllers/application_controller.rb (定義 admin_required)
```ruby
def admin_required
  if !current_user.admin?
    redirect_to "/", alert: t("admin.flash.not_admin")
  end
end
```

4.建立 admin? 判斷式
app/models/user.rb (定義 admin(布林值))
admin後面的? 跟上面的 !current_user.admin?的?沒關係，只是表示把admin變成布林值
```ruby
def admin?
  is_admin
end
```

**5.新增 is_admin 參數 (boolean)**
```bash
rails g migration add_is_admin_to_user
```
db/migrate/xxx(一堆數字)_add_is_admin_to_user.rb
```ruby
add_column :users, :is_admin, :boolean, default: false, null: false
```
```bash
rails db:migrate
```

git status
git add app/controllers/admin/profiles_controller.rb \
        app/controllers/application_controller.rb \
        app/models/user.rb \
        db/migrate/*_add_is_admin_to_user.rb
git commit -m "feat(admin-auth): 新增 admin 權限欄位與後台存取限制"

git commit -m "feat(admin-auth): add admin role column and restrict admin page access"

6.新增一個 user 種子檔 ( 不管有沒有存在，都更新 admin 帳號)*
db/seeds.rb
```ruby
user = User.find_or_initialize_by(email: "admin_demo@jdstore.com")
user.password = "demo123"
user.password_confirmation = "demo123"
user.is_admin = true
user.save!
```
```bash
rails db:seed
```

git status
git add db/seeds.rb
git commit -m "chore(admin-auth): 新增種子檔自動建立 admin 帳號"

git commit -m "chore(admin-auth): add seed file to auto-create admin user"

7.加入 i18n 翻譯
config/locales/en.yml
```yml
en:
  admin:
    flash:
      not_admin: "You are not an admin."
```

git status
git add config/locales/en.yml
git commit -m "feat(i18n): 新增後台權限不足提示翻譯"

git commit -m "feat(i18n): add admin authorization flash translation"
