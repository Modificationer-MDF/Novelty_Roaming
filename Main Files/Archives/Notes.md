# 以下是对一些关键字的说明

- `modify`，指强制修改对象、变量的值。无视其是否被 `const` 修饰。
- `section`，将代码块包装成一节，常与 `terminal.execute()` 搭配使用。
- `sudo`，用法同 Linux，用最高权限执行被 `sudo` 修饰代码块。

---

以下是一个示例。

	section example:
		const a = 1;
		modify a = 9; // 与 sudo a = 9 作用效果相同。当然也可以写作 sudo modify a = 9;

	terminal.execute(example);
	
	if (example.finish) terminal.close();