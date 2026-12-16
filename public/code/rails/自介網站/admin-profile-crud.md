2026 07 22 created in Discord (railss)
2026 08 05 updated in Discord (railss)
2026 11 15 moved from Discord (railss)

admin-profile-crud

/admin/profile
├── Profile 表單
├── Skill 清單與新增/編輯/刪除
└── Profile Links 新增/編輯/刪除

/admin/projects
└── Project CRUD
    ├── 基本資料
    ├── 選擇既有 Skills
    └── Project Links 新增/編輯/刪除

後台CRUD
1.建立 Model
2.Routes 設定
3.設定new/edit view頁面的 partial（_form.html.erb）
4.Controller + new/create 功能
5.Index 頁面
6.Edit/Update 功能
7.Destroy 功能
8.加入 Locale 翻譯

```bash
git checkout -b feat/admin-products-crud
```

1.建立 Model
```bash
rails g model Product title:string description:text quantity:integer price:integer
rails db:migrate
```
```bash
git status
git add db/migrate/* app/models/product.rb db/schema.rb
git commit -m "feat(admin-products): 建立 Product model 與 migration"

git commit -m "feat(admin-products): create Product model and migration"
```

2.Routes 設定
config/routes.rb
```ruby
namespace :admin do
  resources :products
end
```
```bash
git status
git add config/routes.rb
git commit -m "feat(admin-products): 設定 Admin namespace 與 products routes"

git commit -m "feat(admin-products): setup Admin namespace and products routes"
```

3.設定new/edit view頁面的 partial（_form.html.erb）
```bash
rails g controller admin::products
```
```bash
touch app/views/admin/products/_form.html.erb
```
```erb
<%= form_with model: [:admin, @product], local: true do |f| %>

  <% if @product.errors.any? %>
    <div class="mb-4 text-red-600">
      <ul>
        <% @product.errors.full_messages.each do |msg| %>
          <li><%= msg %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

  <!-- Title -->
  <div class="mb-4">
    <%= f.label :title, t("activerecord.attributes.product.title"), class: "block text-gray-700 font-medium mb-1" %>
    <%= f.text_field :title, class: "w-full border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500" %>
  </div>

  <!-- Description -->
  <div class="mb-4">
    <%= f.label :description, t("activerecord.attributes.product.description"), class: "block text-gray-700 font-medium mb-1" %>
    <%= f.text_area :description, class: "w-full border rounded px-3 py-2 h-24 focus:outline-none focus:ring-2 focus:ring-blue-500" %>
  </div>

  <!-- Quantity -->
  <div class="mb-4">
    <%= f.label :quantity, t("activerecord.attributes.product.quantity"), class: "block text-gray-700 font-medium mb-1" %>
    <%= f.number_field :quantity, class: "w-full border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500" %>
  </div>

  <!-- Price -->
  <div class="mb-6">
    <%= f.label :price, t("activerecord.attributes.product.price"), class: "block text-gray-700 font-medium mb-1" %>
    <%= f.number_field :price, step: 1, class: "w-full border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500" %>
  </div>

  <!-- Submit Button -->
  <div>
    <%= f.submit submit_label,
    data: { disable_with: t("common.submitting") },
    class: "bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500" %>
  </div>
<% end %>```

```bash
git status
git add app/controllers/admin/products_controller.rb \
        app/views/admin/products \
        app/helpers/admin/products_helper.rb
git commit -m "feat(admin-products): 建立共用 _form partial 並套用 Tailwind 樣式"

git commit -m "feat(admin-products): add shared form partial for product CRUD"
```

4.Controller + new/create 功能
app/controllers/admin/products_controller.rb 
```ruby
class Admin::ProductsController < ApplicationController
  def new
    @product = Product.new
  end

  def create
    @product = Product.new(product_params)
    if @product.save
      redirect_to admin_products_path, notice: t("admin.products.flash.created")
    else
      render :new
    end
  end

private

  def product_params
    params.require(:product).permit(:title, :description, :quantity, :price)
  end
end
```

```bash
git status
git add app/controllers/admin/products_controller.rb \
        app/views/admin/products/new.html.erb
git commit -m "feat(admin-products): 實作商品建立流程 (new/create)"

git commit -m "feat(admin-products): implement product creation flow (new/create)"
```

5.Index 頁面
app/controllers/admin/products_controller.rb 
```ruby
class Admin::ProductsController < ApplicationController
  def index
    @products = Product.all
  end
end
```

touch app/views/admin/products/index.html.erb
```erb
<div class="overflow-hidden rounded-2xl border border-gray-200 bg-white shadow-sm">
  <!-- Header -->
  <div class="flex items-center justify-between border-b border-gray-200 px-6 py-4">
    <h2 class="text-xl font-semibold text-gray-900">
      <%= t("admin.products.index.title") %>
    </h2>

    <%= link_to new_admin_product_path,
        class: "inline-flex items-center rounded-lg bg-slate-900 px-4 py-2 text-sm font-medium text-white transition hover:bg-slate-800" do %>
      <i class="fa-solid fa-plus mr-2"></i>
      <%= t("admin.products.index.new") %>
    <% end %>
  </div>

  <!-- Table -->
  <div class="overflow-x-auto">
    <table class="min-w-full divide-y divide-gray-200">
      <thead class="bg-gray-50">
        <tr>
          <th class="px-6 py-3 text-left text-xs font-semibold uppercase tracking-wider text-gray-500">
            #
          </th>
          <th class="w-[220px] px-6 py-3 text-left text-xs font-semibold uppercase tracking-wider text-gray-500">
            <%= t("admin.products.index.product_pic") %>
          </th>
          <th class="px-6 py-3 text-left text-xs font-semibold uppercase tracking-wider text-gray-500">
            <%= t("admin.products.index.name") %>
          </th>
          <th class="px-6 py-3 text-left text-xs font-semibold uppercase tracking-wider text-gray-500">
            <%= t("admin.products.index.price") %>
          </th>
          <th class="px-6 py-3 text-center text-xs font-semibold uppercase tracking-wider text-gray-500">
            <%= t("admin.products.index.stock") %>
          </th>
          <th class="w-[260px] px-6 py-3 text-xs font-semibold tracking-wider text-gray-500">
            <div class="flex justify-center">
              <%= t("admin.products.index.options") %>
            </div>
          </th>
        </tr>
      </thead>
```

```erb
      <tbody class="divide-y divide-gray-100 bg-white">
        <% @products.each do |product| %>
          <tr class="hover:bg-gray-50">
            <td class="whitespace-nowrap px-6 py-4 text-sm text-gray-700">
              <%= product.id %>
            </td>
            <td class="px-6 py-4">
              <%= link_to product_path(product), class: "block w-fit" do %>
                <% if product.image.attached? %>
                  <%= image_tag product.image,
                      class: "h-20 w-20 rounded-lg border border-gray-200 object-cover" %>
                <% else %>
                  <%= image_tag "https://placehold.co/200x200?text=No+Pic",
                      class: "h-20 w-20 rounded-lg border border-gray-200 object-cover" %>
                <% end %>
              <% end %>
            </td>
            <td class="px-6 py-4 text-sm font-medium text-gray-900">
              <%= product.title %>
            </td>

            <td class="px-6 py-4 text-sm text-gray-700">
              <%= number_to_currency(product.price, unit: t("currency.unit"), precision: 0) %>
            </td>
            <td class="px-6 py-4 text-center text-sm text-gray-700">
              <%= product.quantity %>
            </td>
            <td class="w-[260px] whitespace-nowrap px-6 py-4 text-sm">
              <div class="flex items-center justify-center gap-2 whitespace-nowrap">
                <%= link_to edit_admin_product_path(product),
                    class: "inline-flex items-center whitespace-nowrap rounded-md border border-gray-300 px-3 py-1.5 text-sm font-medium text-gray-700 transition hover:bg-gray-100" do %>
                  <i class="fa-regular fa-pen-to-square mr-2"></i>
                  <%= t("admin.products.index.edit") %>
                <% end %>
```

```erb
                <%= link_to admin_product_path(product),
                    data: {
                      turbo_method: :delete,
                      turbo_confirm: t("admin.products.confirm.delete")
                    },
                    class: "inline-flex items-center whitespace-nowrap rounded-md border border-red-300 px-3 py-1.5 text-sm font-medium text-red-600 transition hover:bg-red-50" do %>
                  <i class="fa-regular fa-trash-can mr-2"></i>
                  <%= t("admin.products.index.delete") %>
                <% end %>
              </div>
            </td>
          </tr>
        <% end %>
      </tbody>
    </table>
  </div>
</div>
```

```bash
git status
git add app/views/admin/products/index.html.erb app/controllers/admin/products_controller.rb
git commit -m "feat(admin-products): 實作 index 商品列表頁"

git commit -m "feat(admin-products): implement index view with product list"
```

6.Edit/Update 功能
app/controllers/admin/products_controller.rb 
```ruby
class Admin::ProductsController < ApplicationController
  before_action :set_product, only: [:edit, :update]

  def edit
  end

  def update
    if @product.update(product_params)
      redirect_to admin_products_path, notice: t("admin.products.flash.updated")
    else
      render :edit
    end
  end

  private

  def set_product
    @product = Product.find(params[:id])
  end
end
```

```bash
git status
git add app/views/admin/products/edit.html.erb app/views/admin/products/new.html.erb app/controllers/admin/products_controller.rb
git commit -m "feat(admin-products): 實作商品編輯功能"

git commit -m "feat(admin-products): implement product editing (edit/update)"
```

7.Destroy 功能
app/controllers/admin/products_controller.rb 
```ruby
class Admin::ProductsController < ApplicationController
  before_action :set_product, only: [:show, :edit, :update, :destroy]

  def destroy
    @product.destroy
    redirect_to admin_products_path, notice: t("admin.products.flash.deleted")
  end
end
```

```bash
git status
git add app/controllers/admin/products_controller.rb
git commit -m "feat(admin-products): 實作 destroy 功能，並加入 before_action :set_product"

git commit -m "feat(admin-products): implement destroy action with before_action :set_product"
```

8.加入 Locale 翻譯
config/locales/en.yml (activerecord = ActiveRecord資料庫、attributes = 屬性。會出現在"錯誤訊息"裡面提示的就需要   activerecord: attributes:，其餘的不用)
```yml
en:
  common:
    submitting: "Submitting..."

  currency:
    unit: "NT$"

  activerecord:
    attributes:
      product:
        title: "Title"
        description: "Description"
        quantity: "Quantity"
        price: "Price"

  admin:
    products:
      new:
        page_title: "New Product"
        submit_label: "Create Product"

      edit:
        page_title: "Edit Product"
        submit_label: "Update Product"

      index:
        title: "Products"
        new: "New Product"
        product_pic: "Product Image"
        name: "Name"
        price: "Price"
        stock: "Stock"
        options: "Options"
        edit: "Edit"
        delete: "Delete"

      flash:
        created: "Product was successfully created."
        updated: "Product was successfully updated."
        deleted: "Product was successfully deleted."

      confirm:
        delete: "Are you sure you want to delete this product?"
```

```bash
git status
git add config/locales/en.yml
git commit -m "feat(i18n): 新增 admin products 相關翻譯"

git commit -m "feat(i18n): add translations for admin products"
```
