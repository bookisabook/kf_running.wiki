现象：
在本地可以找到，但是linux找不到，需要class方式加载解决问题。
本地解决方案用FileTemplateLoader, linux 使用ClassTemplateLoader。
但是路径要注意。第一个可以使用相对路径。 第二个需要在相对路径还上加上斜杠。
TemplateLoader templateLoader;
        URL resource = TemplateUtil.class.getClassLoader().getResource(filePath);
        try {
            // 这种方式在开发环境跑是没问题的, 但是打成jar包运行就会找不到模板文件了
            templateLoader = new FileTemplateLoader(new File(resource.getPath()));
        } catch (Exception e) {
            log.warn("init fail: {}, try get from jar", e.getMessage());
            String path = "/" + filePath;
            try {
                templateLoader = new ClassTemplateLoader(this.getClass(), path);
            } catch (Exception ex) {
                throw new BusinessException(QualityErrorCodeEnum.FETCH_TEMPLATE_FILE, ex);
            }
        }