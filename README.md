# 供货清单方言的歧义解析与单元格溯源

fixtures/program.txt 是一份源码样例，fixtures/inputs.json 是对应的合成业务输入。manifest.json 记录交接时的原始字节指纹。

## 对接约定

program.txt 记录供货版式维护员提交的一份声明。column 可注明一个主标签和别名。重叠标签可以产生可见的两个候选。header 声明提供所带字段的组。空串是未字面填写，原字节区分 ASCII 数字和全角数字。页和备件内的行列位置从 0 起。签注总数针对指定页，箱号在指定一次供货中唯一；源单元格可以是批号、继承记号或者尚缺。补页的 continues 指原页，版本修订只覆盖同一页指定位置。

## 检查输入

使用 Python 3.11 或更新版本，仅需标准库。运行 `python3 -m unittest -v` 核验实际目录及资料。运行 `python3 fixture_tool.py inspect` 查看源文件行数和输入项，`python3 fixture_tool.py show` 可原样显示源码。--fixtures 参数接受另一份同结构的交接目录。数字、字符、缩进及换行均保留为交接时记录的内容。
