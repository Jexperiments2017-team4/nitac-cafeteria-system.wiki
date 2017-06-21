ここでは、PHPでデータベースのデータを取り出す方法を記す。

## Model
例: `models/Product.php`

```
public function get_data(){
  // pg_query関数の引数にSQL文を渡す
  $result = pg_query(SELECT * FROM products)

  // SQLの結果を配列として返す
  return pg_fetch_array($result))
}
```

## Controller
例: `controllers/ProductController.php`

```
// Modelのインスタンスを作成
$product = new Product()

// 取得したいデータの関数を呼び出してそのままsmartyに追加
$this->view-append('products', $product->get_data());
```

## Template
例: `templates/product_index.tpl`

```
{foreach from=$products item=product}
<p>{$product.name}</p>
<p>{$product.price}</p>
{/foreach}
```