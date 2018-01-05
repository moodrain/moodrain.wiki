### Config class get and set config in muyu.json
> with download muyujson command, you can easily get a well format json file from moodrain.cn
> 
>and you can uphold different config json file online, and use it anywhere you like.
> 
>the muyu.json current dir will be loaded when a Config class construct.or you can pass your array.
>
>the config in Config class is static, you will get the same config wherever you use it.
#### The method are as follows:
* init(array $config = null)
> if $config is null, an Exception will throw
* firstInit(array $config)
> use this to create a new muyu.json in current dir from array
* tryInit(array $config, bool $write = false)
> if current dir has muyu.json, load muyu.json, or load the $config you pass.
>
> optionally pass $write = true to create muyu.json in current dir if muyu.json not exists.
* set(string $key, $val)
> set a new key => $val in your Config class. Exception will throw if the $key already exists.
* reset(string $key, $val)
> set a $key => $val, if the $key already exists, override it.
* get(string $key)
> get the value from config with the $key, Exception will throw if the $key not found.
* try(string $key, $default)
> get the value with the $key, return $default if $key not found.
* dump()
> dump the current config array.
#### __invoke
* $config($key)
> the same as $config->get($key)
* $config($key, $default)
> the same as $config->try($key, $default)