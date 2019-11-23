Netty作为HTTP服务器，客户端进行访问，并返回HelloWorld给客户端这样一个示例，了解Netty写法的步骤

## [HttpServer](https://github.com/RootCluster/rc-cluster-netty/blob/master/src/main/java/org/incoder/netty/http/HttpServer.java)

服务启动类,程序入口
```java
public static void main(String[] args) throws InterruptedException {
    // 事件循环组
    // bossGroup接收客户端的连接，但不对连接做任何处理，接收到的连接转给workerGroup
    EventLoopGroup bossGroup = new NioEventLoopGroup();
    // workerGroup连接的后续处理，如：获取连接的参数，进行业务处理，返回给客户端
    EventLoopGroup workerGroup = new NioEventLoopGroup();

    try {
        // Netty启动服务端的类
        ServerBootstrap serverBootstrap = new ServerBootstrap();
        serverBootstrap.group(bossGroup, workerGroup)
                .channel(NioServerSocketChannel.class)
                // 自定义的处理器
                .childHandler(new HttpServerInitializer());
        ChannelFuture channelFuture = serverBootstrap.bind(2222).sync();
        channelFuture.channel().closeFuture().sync();
    } finally {
        // 关闭
        bossGroup.shutdownGracefully();
        workerGroup.shutdownGracefully();
    }
}
```

## [HttpServerInitializer](https://github.com/RootCluster/rc-cluster-netty/blob/master/src/main/java/org/incoder/netty/http/HttpServerInitializer.java)

自定义服务初始化
```java
@Override
protected void initChannel(SocketChannel ch) throws Exception {
    ChannelPipeline pipeline = ch.pipeline();
    pipeline.addLast("httpServerCodec", new HttpServerCodec());
    // 自定义服务处理器
    pipeline.addLast("HttpServerHandler", new HttpServerHandler());
}
```

## [HttpServerHandler](https://github.com/RootCluster/rc-cluster-netty/blob/master/src/main/java/org/incoder/netty/http/HttpServerHandler.java)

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
        // 构建向客户端返回的内容
        ByteBuf content = Unpooled.copiedBuffer("Hello World", CharsetUtil.UTF_8);
        FullHttpResponse response = new DefaultFullHttpResponse(HttpVersion.HTTP_1_1, HttpResponseStatus.OK, content);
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

## 测试查看

1. 启动 HttpServer 服务
2. 访问启动的服务，使用 curl命令 或者使用浏览器访问进行访问

![netty-http](https://github.com/RootCluster/rc-cluster-netty/blob/master/src/image/netty-http.png)

## Netty程序编写步骤

1. 定义好父子的（bossGroup：获取链接,workerGroup：真正来处理链接）线程组（EventLoopGroup）,服务器启动时关联一个处理器处理器类似Initializer这样的处理器
2. Initializer定义好自定义的或Netty本身提供的ChannelHandler通道处理器，在initChannel中自定义添加若干个处理器
3. 实现自定义处理器ChannelHandler中特定的回调方法

## Netty 作为 HTTP 开发注意点

Netty 基于Servlet的规范，是一种特定的方式（更底层），因此 Netty 更专注于底层的性能等方面，所以在应用层开发时，是由开发人员自行去组装对请求，对 **请求路由** 处理等