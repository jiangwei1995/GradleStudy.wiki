* 新建文件夹test
```linux
mkdir test && cd test    
```
* 新建文件settings.gradle <br/>
```linux
touch settings.gradle    
```
* 编辑settings.gradle键入一下内容 <br/>
```gradle
include 'core','web','mobile'  子项目名称逗号隔开
rootProject.name = 'test'     主项目名称
```
* 创建子项目文件夹
```linux
mkdir core && mkdir web && mobile
```
* eclipse打开```File->Import```
* 选择Gradle Project,下一步
* 输入主项目路径,Build Model
* 选择需要导入的项目,Finish 
* 子项目都会继承主项目依赖包
* 子项目之间继承 修改build.gradle
```gradle
dependencies {
  compile project(':core') core项目名称
}
```
* 安装eclipse插件,eclipse打开help->Install new software,输入**http://dist.springsource.com/release/TOOLS/gradle**