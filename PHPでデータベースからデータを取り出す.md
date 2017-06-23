ここでは、PHPでデータベースのデータを取り出す方法を記す。

## 前置き
- $viewはsmartyのインスタンスで、BaseControllerで宣言されているので、継承した各Controllerで使うことができる
- $viewはHTMLに表示したい変数をまとめておくイメージ

## Model
例: `models/Product.php`

SQLの結果を返す。条件があれば引数で指定したりする。

```
// 引数には$viewを指定する
public function get_data(){
  // pg_query関数の引数にSQL文を渡す
  $result = pg_query(SELECT * FROM products)

  return $result
}
```

ModelからSQLの結果を受け取り$viewに追加する。

## Controller
例: `controllers/ProductController.php`

```
// Modelのインスタンスを作成
$product = new Product()

// 取得したいデータの関数を呼び出す($this->viewに取得したテーブルの内容が追加される)
$data = $product->get_data();

// 1行ずつ読み取り、それを$viewに追加する
while($rows = pg_fetch_array($data)){
  $this->view->append('products', $rows);
}
```

## Template
例: `templates/product_index.tpl`

```
{foreach from=$products item=product}
<p>{$product.name}</p>
<p>{$product.price}</p>
{/foreach}
```