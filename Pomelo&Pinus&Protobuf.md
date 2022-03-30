# Pomelo Pinus 和 Protobuf

## 简述

* Pomelo是网易开源的nodejs游戏框架 已停止维护

    <https://github.com/NetEase/pomelo>

* Pinus是基于pomelo的typescript实现，目前仍在维护

    <https://github.com/node-pinus/pinus>

* ProtocolBuffer是谷歌出品的多平台序列化库

    <https://github.com/protocolbuffers/protobuf>

* Protobufjs是ProtocolBuffer的纯javescript实现，支持typescript声明

    <https://github.com/protobufjs/protobuf.js>

## 一些想法

* 写惯了强类型语言，对于js这种弱类型极度不习惯，能上typescript让编译器处理语法错误还是尽量上
* pinus号称typescripy，但是很多地方还是js的习惯居多，写着有点难受
* 前端cocos creator3.4开始支持npm，可以引用部分支持
* protobufjs使用proto文件可以同时生成js和ts声明，并且每个Message结构都有IMessage结构的interface声明
* 如果前端和服务器都使用typescript的interface声明，则可以最大可能降低前后端交互对结构的工作复杂度

## 结果

* 虽然creator支持npm但是commonjs和es2015貌似差别还不小，暂时无法前后端引用同一个npm包包含proto结构，但是可以使用同一套proto分开生成
* 对于pomelo自带的json版proto不太喜欢，使用了protobufjs解析
* 写了个demo <https://github.com/darklinden/pinus-creator-protobufjs-websocket>
