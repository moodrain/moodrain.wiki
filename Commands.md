## muyuJson Commands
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

What's more, if you have a look at muyu.bat or muyu.sh, you will know what to do: set the environment param and use command anywhere!


## Other Commands

In fact, muyujson command should be the most useful, which make you get config in anyplace. If you need more, there are other prepared commands. Hope it make your work easier.

### OSS Commands

```
php muyu osslist [$path]
php muyu ossget $file
php muyu ossput $from [$to]
php muyu ossdel $file
```

* OSS is aliyun-oss, see aliyun/aliyun-oss-php-sdk on github.
* if skip the **$path** param, the $path will be /
* if skip the **$to** param, the to will be the same as **$from**
* you can add **-f** to do these commands by force

### FTP Commands

```
php muyu ftplist [$path]
php muyu ftpget $from [$to]
php muyu ftpput $from [$to]
php muyu ftpdel $file
php muyu ftpmkdir $dir
php muyu ftprmdir $dir
```
* similarly **-f** will do commands by force
* if skip **$to** param, it will be the same as **$from**
* when rmdir by force will try to rm the whole dir even if it is not empty

### Mail Commands

```
php muyu maillist $day
php muyu mailread $index [$getAttach]
php muyu maildel $index
php muyu mailsend
```
* if skip **$getAttach**, the attach enclosed with email won't be downloaded, if you set 1, you can get your attch in mailAttachments in your current dir.
* **mailsend** will lead you to send an text email, you should type subject, content, receiver one by one. If the sending fail, it will inform you.
