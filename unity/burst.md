“Burst 是一个 IL 的 **LLVM** 前端”

C# → IL → Burst LLVM IR → Machine Code

## The Side Effects Of Static Initialization
> When compile-time evaluation fails, Burst falls back to compiling all static initialization code into an initialization function that it calls once at runtime

这里 “calls once at runtime” 在编辑器下并没有在每次进 play mode 时调用，它只在（Burst 编译后和编辑器启动后的）第一次 play mode 调用，如果 static constructor 中存在副作用，会静默出错