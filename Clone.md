# 克隆
建议使用三方lib - [cloning](https://github.com/kostaskougios/cloning) by [Kostas Kougios](https://github.com/kostaskougios)

### 使用
    @Autowired
    private Cloner cloner;
    // Cloner cloner = new Cloner();
    MyClass original = new MyClass();
    MyClass copy = cloner.deepClone(original);

### Spring
    <bean id="cloner" class="com.rits.cloning.Cloner"/>
或

    @Bean
    public Cloner cloner() {
      return new Cloner();
    }

示例（带参数）：

    @Bean
    public Cloner cloner() {
      Cloner cloner = new Cloner();
      // 开启对象克隆过程Dump（打印，IDumpCloned的默认实现），默认不打印。也可以自己实现IDumpCloned接口，使用setDumpCloned方法设置。
      cloner.setDumpClonedClasses(true);
      
      // 意义不大，功能类似于关闭克隆功能，直接将参数返回，默认true。
      // cloner.setCloningEnabled(false);
      
      // 克隆时，将transient字段设置为null，基本类型设置为默认值，默认false。
      // cloner.setNullTransient(true);
      
      // 不克隆合成字段（关键在Field.isSynthetic()方法，没搞明白），默认true。
      // cloner.setCloneSynthetics(false);
      
      // 设置忽略哪些类不进行可隆，相同方法dontClone，类似方法registerImmutable。
      // cloner.setExtraImmutables(null);
      
      // 设置当字段为哪些类时，将字段设置为null，类似方法nullInsteadOfClone。
      // cloner.setExtraNullInsteadOfClone(null);

      return cloner;
    }

### 官方文档
[Usage details and examples](https://github.com/kostaskougios/cloning/blob/master/wiki/Usage.md)