>java热部署与热加载的联系



- 不重启服务器编译/部署项目

- 都是基于Java的类加载器实现



> 区别



- 热部署在服务器运行时重新部署项目==》侧重重新部署项目

- 热加载在运行时重新加载class==>只加载重新修改的类



> 实现原理



- 热部署是重新加载整个应用

- 热加载在运行时重新加载class



> 使用场景



- 热部署更多的在生产环境使用

- 热加载则更多的是在开发环境使用



> 热部署原理解析



- java类加载过程



  初始化JVM=>产生启动类加载器=》(子类，自动加载)=》标准扩展类加载器=》(子类，自动加载)=》系统类加载器=》加载class文件(交由其父类加载)



- 类加载的五个阶段



  加载=》验证=》准备=》解析=》初始化



- java类热部署



  - 类的热加载实现热部署

   ```java

  protected Class<?> findClass(String name) throws ClassNotFoundException{
  byte[] data=loadClassData(name);
    return this.defineClass(name,data,0,data.length);
  }
   ```



  - 配置tomcat实现热部署











