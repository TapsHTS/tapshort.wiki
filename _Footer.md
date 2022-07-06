## `GET` /:shorturl

<table>
   <tr>
       <td>shorturl</td>
       <td>Short code generated and stored in database that gives access to the link</td>
       <td>Example: 491751</td>
   </tr>
</table>

## `DELETE` /:shorturl

<table>
   <tr>
       <td>shorturl</td>
       <td>Short code generated and stored in database</td>
       <td>Example: 491751</td>
   </tr>
</table>

## `POST` /

*You need to set a JSON body like that:*

```
{ "url":"https://google.com" }
```