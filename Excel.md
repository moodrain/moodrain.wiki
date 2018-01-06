### Excel
#### Excel tool is just a package of box/spout.
> the same as others, this tool us fluent interface.
>
> to browser and to file is ready for output.
>
> it only supports xlsx format.
* read

`$excel->file('path/to/xlsx')->toArray();`
>
> if the xlsx is too large, iterator is accessible

`$excel->next();`
* write
> * to file
>
> `$excel->data($data)->file('path/to/xlsx')->save();`
> * to browser
>
> `$excel->data($data)->file('downloadFilename')->download();`
>
> if the data is to large, iterator is accessible
>
> `$excel->toFile('path/to/file');`
>
> `$excel->add($row);`
>
> `$excel->close();`
