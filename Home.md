欢迎使用！
```
vendor('Func.Valid');
$validators = [
    'uid' => 'r',
    'brand_id' => 'r',
    'model_id' => 'r',
    'realname' => 'r',
    'tel'      => 'r|tel',
    'address'  => 'r',
    'reason'   => 'r'
];

if ($err = Jq\Valid::is_valid($validators,$this->param)) {
    $this->json->setErr(10001,$err);
    $this->json->Send();
}
```