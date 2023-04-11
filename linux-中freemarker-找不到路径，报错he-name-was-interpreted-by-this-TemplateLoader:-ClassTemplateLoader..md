现象：
在本地可以找到，但是linux找不到，需要class方式加载解决问题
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
