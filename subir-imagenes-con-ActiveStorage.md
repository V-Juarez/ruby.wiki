## Subir imagen del producto

iniciar el proceso de imagen

```ruby
rails active_storage:install
```
mensaje de confimacion
```sh
Copied migration 20220718045646_create_active_storage_tables.active_storage.rb from active_storage
```
> nota: Las imagenes nunca se suben a la base de datos(Solo guarda la ruta al archivo). A cambio se recomienda utilizar aws3, google, drobox. Para guardar los archivos.

## correr migration

```sh
rails db:migrate
```
### migration
```sh
== 20220718045646 CreateActiveStorageTables: migrating ========================
-- create_table(:active_storage_blobs, {:id=>:primary_key})
   -> 0.0689s
-- create_table(:active_storage_attachments, {:id=>:primary_key})
   -> 0.0376s
-- create_table(:active_storage_variant_records, {:id=>:primary_key})
   -> 0.0231s
== 20220718045646 CreateActiveStorageTables: migrated (0.1299s) ===============
```

en el modelo
```rb
  hast_one_attached :avatar, :photo
  # :avatar -> Programa para usuarios,imagen
  # :photo -> imagen product
```
## form

```ruby
<%= form.label :photo %>
<%= form.file_field :photo %>
```

## controllers

```rb
  def product_params
    params.require(:product).permit(:title, :description, :price, :photo)
  end
```