Netty的回调及Channel执行流程分析  
在HelloWorld的示例中  
* `HttpServerHandler`继承[SimpleChannelInboundHandler](https://github.com/netty/netty/blob/4.1/transport/src/main/java/io/netty/channel/SimpleChannelInboundHandler.java)类，   
* `SimpleChannelInboundHandler`又继承[ChannelInboundHandlerAdapter](https://github.com/netty/netty/blob/4.1/transport/src/main/java/io/netty/channel/ChannelInboundHandlerAdapter.java)适配器  
* `ChannelInboundHandlerAdapter`中提供了很多和事件相关的回调方法

流程图补画中...