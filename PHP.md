####property_exists(クラス名またはインスタンス, プロパティ名)
クラスにプロパティがあるか調べてboolを返す  
PHPでは親クラスにプロパティを用意しなくて実装時にプロパティが存在するか調べるやりかたをするみたい  
例：return property_exists($this, 'username') ? $this->username : 'email';
