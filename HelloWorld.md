Netty作为HTTP服务器，客户端进行访问，并返回HelloWorld给客户端这样一个示例，了解Netty写法的步骤
## [Server](https://github.com/RootCluster/rc_netty/blob/master/src/main/java/org/incoder/netty/helloworld/Server.java)
服务启动类,程序入口
```java
public static void main(String[] args) throws InterruptedException {
    // 事件循环组
    // bossGroup接收客户端的连接，但不对链接做任何处理，接收到的链接转给workerGroup
    EventLoopGroup bossGroup = new NioEventLoopGroup();
    // workerGroup链接的后续处理，如：获取链接的参数，进行业务处理，返回给客户端
    EventLoopGroup workerGroup = new NioEventLoopGroup();

    try {
        // Netty启动服务端的类
        ServerBootstrap serverBootstrap = new ServerBootstrap();
        serverBootstrap.group(bossGroup, workerGroup)
                .channel(NioServerSocketChannel.class)
                // 自定义的处理器
                .childHandler(new ServerInitializer());
        ChannelFuture channelFuture = serverBootstrap.bind(2222).sync();
        // 关闭
        channelFuture.channel().closeFuture().sync();
    } finally {
        bossGroup.shutdownGracefully();
        workerGroup.shutdownGracefully();
    }
}
```

## [ServerInitializer](https://github.com/RootCluster/rc_netty/blob/master/src/main/java/org/incoder/netty/helloworld/ServerInitializer.java)
自定义服务初始化
```java
@Override
protected void initChannel(SocketChannel ch) throws Exception {
    ChannelPipeline pipeline = ch.pipeline();
    pipeline.addLast("httpServerCodec", new HttpServerCodec());
    pipeline.addLast("httpServerHandler", new HttpServerHandler());
}
```
## [HttpServerHandler](https://github.com/RootCluster/rc_netty/blob/master/src/main/java/org/incoder/netty/helloworld/HttpServerHandler.java)
自定义服务处理器
```java
/**
 * 读取客户端发送过来的请求，并向客户端发送响应
 *
 * @param ctx 处理上下文
 * @param msg Http对象
 * @throws Exception 异常
*/
@Override
protected void channelRead0(ChannelHandlerContext ctx, HttpObject msg) throws Exception {

    System.out.println("通道远程地址" + ctx.channel().remoteAddress());
    Thread.sleep(5000);
    if (msg instanceof HttpRequest) {
        // 先客户端返回的内容
        ByteBuf content = Unpooled.copiedBuffer("Hello World", CharsetUtil.UTF_8);
        FullHttpResponse response = new DefaultFullHttpResponse(HttpVersion.HTTP_1_1, 
                HttpResponseStatus.OK, content);
        // 设置返回header信息
        response.headers().set(HttpHeaderNames.CONTENT_TYPE, "text/plain");
        response.headers().set(HttpHeaderNames.CONTENT_LENGTH, content.readableBytes());
        // 返回给客户端
        ctx.writeAndFlush(response);
        // 关闭链接
        ctx.channel().close();
    }
}
```

## Netty程序写好流程
1. 定义好父子的（bossGroup：获取链接,workerGroup：真正来处理链接）线程组（EventLoopGroup）,服务器启动时关联一个处理器处理器类似Initializer这样的处理器
2. Initializer定义好自定义的或Netty本身提供的ChannelHandler通道处理器,在initChannel中自定义添加若干个处理器
3. 实现自定义处理器ChannelHandler中特定的回调方法