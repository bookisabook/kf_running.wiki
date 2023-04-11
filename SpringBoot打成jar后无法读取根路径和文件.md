现象是：本地读取文件没问题，linux环境有问题

Caused by: java.io.FileNotFoundException: XXX.jar!/BOOT-INF/classes!/fonts/simsun.ttc (No such file or directory)

排查发现问题如下：

这是因为打包后Spring试图访问文件系统路径，但无法访问JAR中的路径。


本地访问可以：getClassLoader().getResource("fonts/simsun.ttc"); 获取资源， 从而resource.getPath()路径。
linux环境通过jar包访问，只可以使用class类获取路径.如果通过calss类获取路径有问题，只能通过读取流去获取数据了

 ClassPathResource classPathResource = new ClassPathResource("/fonts/simsun.ttc");
                    File fontFile = new File("fonts/simsun.ttc");
                    FileUtils.copyInputStreamToFile(classPathResource.getInputStream(), fontFile);
                    path = fontFile.getPath();