
由于 V2board 默认会下发订阅地址直连的规则，在使用过程中，客户端通过规则去拉取订阅，容易造成直连超时而无法拉取订阅的问题。

默认的 Clash 下发文件为 `app/Http/Controllers/Client/Protocols/Clash.php` ，如下图所示：

![](https://wiki.vtx.team/~gitbook/image?url=https%3A%2F%2F561088352-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F9lyxBeODBAalcsd22Zsc%252Fuploads%252F0YkwcxvZ3O7yNZxl0hji%252Fimage.png%3Falt%3Dmedia%26token%3D59efcd27-c66e-431d-83cd-bac9c2a0e0ae&width=768&dpr=1&quality=100&sign=38854ef5&sv=2)
```
if ($subsDomain) {
        array_unshift($config['rules'], "DOMAIN,{$subsDomain},DIRECT");
}
```
这条代码会默认给 Clash 配置文件下发订阅地址直连的规则，仅需删除或注释即可。

若在打包时有自定义订阅类型，请选择对应 php 文件删除或注释代码，如 `app/Http/Controllers/Client/Protocols/ClashMeta.php`