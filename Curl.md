#### this Curl is a simple tool to send http request
* Fluent Interface
`$content = $curl->url($url)->query($query)->cookie($cookie)->get();`
* Full Method
`get,post,put,delete,patch`
* Free Option
`$status = $curl->header($header)->file($file)->cookie($cookie)->contentType('application/json')->receive('xml')->post(false)->status();`
> $receive can choose from text,html,json,xml,pdf,zip,jpg,png,gif,bmp,webp, response Content-type and data format will be parsed.
>
> if you need raw content, use `$curl->transfer(false);`
>
* Upload Files
> upload by put, `$curl->file('path/to/file')->put();`
>
> upload by post, `$curl->file(['fileA' => 'path/to/fileA'])->post();`