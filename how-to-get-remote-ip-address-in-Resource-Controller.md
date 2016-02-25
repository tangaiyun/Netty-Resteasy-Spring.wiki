if you depoly your restful service directly and there are no proxy (such as Nginx) ahead, you can do as following:

    import org.jboss.netty.channel.ChannelHandlerContext;

    @PermitAll
    @GET
    @Path("/world")
    @Produces("application/json")
    public Response helloworld(@Context ChannelHandlerContext chc) throws Exception {

        Helloworld hw = new Helloworld("Welcome, HelloWorld:"+chc.getChannel().getRemoteAddress());
        return Response.status(200).entity(hw).build();
    }

in the method and inject a context value with ChannelHandlerContext type.

if you use Nginx as load balancer before restful service server, you can make nginx.conf like this:

`location /resteasy/ {
                                proxy_pass    http://192.168.30.58:8082;
                                proxy_redirect          off;
                                proxy_set_header        Host $host:$server_port;
                                proxy_set_header        X-Real-IP $remote_addr;
                                proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
                                client_max_body_size    10m;
                                client_body_buffer_size 128k;
                                proxy_connect_timeout  2000;
                                proxy_send_timeout      2000;
                                proxy_read_timeout      2000;
                                proxy_buffer_size      4k;
                                proxy_buffers          4 32k;
                                proxy_busy_buffers_size 64k;
                                proxy_temp_file_write_size 64k;
                        }`


so you can write your method as following:

import javax.ws.rs.core.HttpHeaders;

    @PermitAll
    @GET
    @Path("/world")
    @Produces("application/json")
    public Response helloworld(@Context HttpHeaders headers) throws Exception {

        Helloworld hw = new Helloworld("Welcome, HelloWorld: Host-"+headers.getHeaderString("Host")+" X-Real-IP:"+headers.getHeaderString("X-Real-IP")+" X-Forwarded-For:"+headers.getHeaderString("X-Forwarded-For"));
        return Response.status(200).entity(hw).build();
    }


the value of {**headers.getHeaderString("X-Real-IP")**} is the remote client address.


Enjoy it！
