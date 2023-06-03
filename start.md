
    public class PingServer {
        public static void main(String[] args) throws Exception {
            GameServerBootstrap bootstarp = new GameServerBootstrap();
            bootstarp.registerSocketEvent(101, new PingProcessor());
            bootstarp.registerSendEventIdByProto(102, p_test.p_scene_sm_response_pong.class);
            //开端口服务
            bootstarp.addTcpConnector(8080);
            bootstarp.start();
        }
    
        public static class PingProcessor extends ProtoProcessor<p_sm_scene_request_ping> {
    
            @Override
            public void process(Session session, p_sm_scene_request_ping msg) {
                System.out.println("ok , i see ping");
                session.writeMessage(p_test.p_scene_sm_response_pong.newBuilder());
            }
        }
    }


