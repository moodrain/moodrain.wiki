## muyuJson Command
`php muyu downloadmuyujson`
* This command will download muyujson file from moodrain.cn
* muyujson is a json file contains configs for moodrain or your porject
* you may need an account of moodrain.cn

`php muyu uploadmuyujson`
* upload muyujson in current dir to moodrain.cn
* if the json is not well format, this will cancle

`php muyu removemuyujson`
* remove a muyujson from moodrain.cn

you can add 

```
"command" :
{
    "host" : "https://moodrain.cn"
    "user" : "",
    "pass" : "",
}
```
in your muyujson file, and you don't need to auth any more.

know that the pass is encoded by base64 and you can run `php muyu encodepass` to get base64.