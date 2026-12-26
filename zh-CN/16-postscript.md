# 后记

本书使用以下命令进行排版：

```
@{
	eval `{doctype title.ms}
	eval `{doctype preface.ms}
	mktoc toc | troff -ms
	labels  $CHAPTERS | bib | pic| tbl | eqn | slant  | troff -ms -mpictures
	idx/mkindex index | troff -ms
	eval `{doctype epilog.ms}
} | lp -d stdout > 9intro.ps
```

其中涉及的许多工具都是 shell 脚本。大多数工具来自 UNIX 和 Plan 9，另有一些工具经过了改写，还有少数是专门为本书编写的。
