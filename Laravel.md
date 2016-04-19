###認証
Laravelでは標準の認証用コントローラAuthControllerがある　別に自分で作っても良い
####AuthControllerクラス
トレイト：AuthenticatesAndRegistersUsers・ThrottlesLogins;  
postLogin()：ログインしてくれる

#####AuthenticatesAndRegistersUsersトレイト
```php
public function postLogin(Request $request)
{
    return $this->login($request);
}
```
ログイン処理してくれるpostLogin()の実体はここにある  
loginメソッドを呼び出してるだけ
```php:login()
public function login(Request $request)
{
　　$this->validateLogin($request);
　　$throttles = $this->isUsingThrottlesLoginsTrait();
　　if ($throttles && $lockedOut = $this->hasTooManyLoginAttempts($request)) {
   　　 $this->fireLockoutEvent($request);
    　　return $this->sendLockoutResponse($request);
　　}
　　$credentials = $this->getCredentials($request);
　　if (Auth::guard($this->getGuard())->attempt($credentials, $request->has('remember'))) {
   　　 return $this->handleUserWasAuthenticated($request, $throttles);
　　}
　　if ($throttles && ! $lockedOut) {
   　　 $this->incrementLoginAttempts($request);
　　}
　　return $this->sendFailedLoginResponse($request);
}
```
loginメソッドにログイン処理の実装がある  
1行目にvalidateLogin($request)でバリデートしてる  
```php
protected function validateLogin(Request $request)
{
    $this->validate($request, [
        $this->loginUsername() => 'required', 'password' => 'required',
    ]);
}
```
Controllerクラスのvalidate()がここで呼び出されてる  
バリデーションの内容がここで定義されてる  
デフォルトではloginUsername()が返す'username'と'password'にrequiredがかかる  
loginUsername()はusernameプロパティがあるかどうか調べて無かったらusernameを返す
######validateメソッド
実装はValidatesRequestsトレイトにある  
実際にはRequestとバリデーションの連想配列からValidatorインスタンスを作成してfailesを呼び出してる  
検証に引っかかるならValidationExceptionをthrowする  
どこかで例外を補足して前のページにリダイレクトするみたい  
http://readouble.com/laravel/5/0/0/ja/validation.html
#####getCredentialsメソッド
usernameとpasswordをキーとしてRequestに含まれるキーと紐づく値の連想配列を返す  
#####Auth::attepmtメソッド
第一引数の連想配列とconfig/auth.phpの内容からDBに認証情報が正しいか問い合わせる  
第二引数ではリクエストにrememberが含まれてるかを調べて存在するならremember_tokenカラムに値を入れて自動ログイン出来るようにする  
