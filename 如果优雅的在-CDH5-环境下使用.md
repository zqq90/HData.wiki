
## 背景

我们已经有一个 CDH5 集群, 接下来我们将演示如何因地制宜的使用 HData

## 构建

```sh
mvn package -Pmake-package -Pcdh5 -Dcdh.version=5.7.4
```

+ `-Pmake-package` 是开启打包配置, 构建可以用来部署的 tar.gz 包
+ `-Pcdh5` 将依赖关系切换到 cdh5 的版本, 如: 将 hadoop 版本切换至 2.6.0-${cdh.version}
+ `-Dcdh.version=5.7.4` 设置 cdh 的版本

> 按照此方法得到的包, 将会比缺省的方式小的多, 因为包中没有包含 hadoop hbase hive 等 jar 包

## 使用

因为我们得到的包不包含 hadoop hbase hive 等 jar 包, 因此需要在运行时额外指定, 幸好这并不是很麻烦
我们可用通过 `HDATA_CLASSPATH` 环境变量来添加额外的包即可

+ Hadoop

```sh
export HDATA_CLASSPATH="$(hadoop classpath)"
./bin/hdata --reader hadoop ...
```

+ HBase

```sh
export HDATA_CLASSPATH="$(hbase classpath)"
./bin/hdata --reader hbase ...
```

+ Hive

> Hive 有些复杂, 因为没有 `$(hbase classpath)`

```sh
CDH_HOME="/opt/cloudera/parcels/CDH"
HIVE_HOME="$CDH_HOME/lib/hive"
HIVE_CONF_DIR="$HIVE_HOME/conf"
HIVE_LIB_DIR="$HIVE_HOME/lib"

HDATA_CLASSPATH="$HIVE_CONF_DIR:$(hadoop classpath)"
for f in $HIVE_LIB_DIR/*.jar; do
    HDATA_CLASSPATH="${HDATA_CLASSPATH}:$f"
done
for f in $CDH_HOME/jars/hive-hcatalog-core-*.jar; do
    HDATA_CLASSPATH="${HDATA_CLASSPATH}:$f"
done
export HDATA_CLASSPATH="$HDATA_CLASSPATH"

./bin/hdata --reader hive ...
```

## 小结

+ 充分利用集群上已有的 jar 包, 每次我们上传部署更小的 HData 会更容易更优雅一些
+ 这种方式会连同 `core-site.xml` `hdfs-site.xml` `hbase-site.xml` `hive-site.xml` 等配置文件一同添加到 Classpath, 省去了额外的配置, 具有更高的复制性
