1、用途： 此镜像用于在一个容器环境中运行多个jar应用，例如springboot可执行jar。
2、应用目录挂载： 多个可执行jar需要放置在一个宿主机目录中，并挂载在容器的 /apps/jars 目录下。 
3、默认开放端口 ： 8080 8070 
4、运行示例： 
   docker run -d --name apollo -v /apps/jars:/apps/jars -p 7001:8080 -p 7002:8090 leijiangping/jar-executer