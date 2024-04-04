Welcome to the padavan-4.4 wiki!
源码地址本身就是一个云编译项目，只须fork到自己帐户，随便改一下文件并保存就会自动触发云编译。
配置文件只须留意：trunk/build_firmware_modify与trunk/configs/templates/你机型.config。
由于默认会自动编译其支持的全部机型，打开.github/workflows/CI.yml，留意24－29行，删除另外两个不属于你机型的build_variant与targets的整行（注意缩进），只保留你机型build_variant与targets，targets双引号就须保留你机型。
