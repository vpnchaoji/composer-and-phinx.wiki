# 执行迁移文件
>vendor\robmorgan\phinx\bin\phinx migrate -e development
# 执行 seed 文件
>vendor\robmorgan\phinx\bin\phinx seed:run -e development
# 创建迁移文件(create命令用来创建迁移脚本文件，需要一个参数：脚本名。迁移脚本命名应该保持驼峰命名法)
>vendor\robmorgan\phinx\bin\phinx create MyNewMigration
# 这将创建一个新的迁移脚本，格式是 YYYYMMDDHHMMSS_my_new_migration.php ，前14个字符是当前的timestamp，精确到秒。
# 打开新创建的迁移脚本并编写数据库修改。执行以上的Phinx命令将会把迁移脚本创建到 phinx.yml 里面指定的路径。
# 你可以冲重写模板文件，并在创建爱你的时候指定模板
>vendor\robmorgan\phinx\bin\phinx create MyNewMigration --template="<file>"
# 可以提供一个模板类，这个类必须继承接口 Phinx\Migration\CreationInterface
>vendor\robmorgan\phinx\bin\phinx create MyNewMigration --class="<class>"


https://tsy12321.gitbooks.io/phinx-doc/content/database-seeding.html