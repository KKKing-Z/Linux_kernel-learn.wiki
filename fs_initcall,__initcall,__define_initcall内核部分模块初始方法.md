# inet_init在何时被调用？
在学习linux网络相关源码时，看到了inet_init被fs_initcall所修饰，想要深入了解下其被初始的时机，下面就由此开始：

`fs_initcall(inet_init);`

这个修饰在net/ipv4/af_inet.c文件中

我们向上追溯，发现其定义于include/linux/init.h头文件中

`#define fs_initcall(fn) __define_initcall(fn, 5)`

在此还有其它相关定义，这里就不一一介绍了，其初始化时机与fs_initcall相似

这使用了__define_initcall宏进行了二次修饰，第一个参数为inet_init函数；第二个参数显得有些怪异：有整数，还有看不懂的类型（__define_initcall(fn, 5)，__define_initcall(fn, 5s)）从下面定义看，这表示id

`#define __define_initcall(fn, id) ___define_initcall(fn, id, .initcall##id)`

`#define ___define_initcall(fn, id, __sec) \`
	`static initcall_t __initcall_##fn##id __used \`
		`__attribute__((__section__(#__sec ".init"))) = fn;`

id：Linux将其分为17个级别：early、0、1、1s、2、2s ... 7、7s、rootfs

initcall_t 为函数指针，就在init.h文件上方定义：typedef int (*initcall_t)(void);

__attribute__(__section())函数表示将函数指针放入__section()所表示的代码段中

上面宏的完整意思为将fn函数重命名为__initcal_inet_init5 后 放入 .initcall5.init代码段

上面看完了，这是要干什么呢，把函数重命名后放入指定代码段后要干什么？我们接着往下看

# .initcallxx.init在哪里被使用？

通过全局查找，在vmlinux.lds.h中发现了相关信息

`#define INIT_CALLS_LEVEL(level)`

`#define INIT_CALLS`

vmlinux.lds.h中定义在汇编程序运行过程中使用的相关宏定义，这说明.initcallxx.init相关代码段会在系统启动时被调用，INIT_CALLS会在INIT_DATA_SECTION段进行调用









