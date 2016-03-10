记录在使用 yii2-starter-kit 中遇到的问题、注意点及经验。

## 遇到的问题备忘

### 1. 语言选择

  因定义了 LocaleBehavior.php，里面按顺序做了几种判断：

  - cookie(_locale)/session(forceUpdateLocale)
  - userProfile 中 locale 字段定义
  - request 对象中的 getPreferredLanguage
  - 最后才是配置中的 Yii::$app->language

  上面的判断最终会被赋值到 Yii::$app->laguage。

### 2. 数据库迁移定义缺失

  user 表中缺少字段 password_reset_token，在访问用户详情页面时，会报错：`Getting unknown property: common\models\User::password_reset_token`。需要去掉backend/views/user/view.php中的 password_reset_token列

  *已修复 [#369](https://github.com/trntv/yii2-starter-kit/issues/369)*

### 3. trntv\filekit\widget\Upload 使用翻译时写死了语言为 en 导致报错

  ```
  The message file for category 'frontend' does not exist: /Users/calefy/workspace/projects/bsk2/common/messages/en/frontend.php
/Users/calefy/workspace/projects/bsk2/vendor/trntv/yii2-file-kit/src/widget/Upload.php (104)
/Users/calefy/workspace/projects/bsk2/frontend/modules/user/views/default/index.php (26)
/Users/calefy/workspace/projects/bsk2/frontend/modules/user/controllers/DefaultController.php (78)
  ```

### 4. common/messages/zh/common.php 翻译错误

  Gender =》姓名，修改为“性别”

### 5. “系统信息”部分不支持iOs

  iOs中访问会报错 `exception 'yii\base\ErrorException' with message 'Undefined index: kern.boottime' in /Users/calefy/workspace/projects/bsk/vendor/trntv/probe/src/provider/AbstractBsdProvider.php:137`


## 需注意

1. 时区设置: `common/config/base.php` 中设置 `timeZone: Asia/Shanghai`


## 学到的

1. {{%table_name}} 这种语法好像是为了 db_prefix 使用的
2. 当前类读取类的静态属性或方法，还可以这样调用：`static::$attr/method()`。之前最常用的是 self 引用
