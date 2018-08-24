### Interfacing CRISC with your D application

## Notes
(NOTE: This is a more advanced documentation piece. If you're not intending to intergrate CRISC in to applications written in the D programming language. This documentation piece won't be of use to you.)

## The SysCall portion

To integrate your D code with CRISC ASM, you have to make syscalls. SysCalls are special calls that can be made from CRISC to the host application, for example the standard criscexec has 2 syscalls (ontop of `gsfm`): `prtc, rdc`.

To integrate your own syscall, first import libcrisc in to your application via dub or binding to the shared object.

As an example, lets implement a syscall that prints numbers from the fibbonaci sequence.
```d
import crisc;
import std.stdio;

public class SysCallFibbonacciSeq : SysCall {
    this() {
        // This is the name of the syscall in-code
        super("fib");
    }

    this(CPU cpu) {
        // The version that is used during runtime.
        super("fib", cpu);
    }

    public int fib(int n) {
        if (n > 1) return n*fib(n-1);
        return 1;
    }

    public override void execute() {
        // pop an int from the CRISC stack.
        int f = cast(int)valueptr.pop();

        // write the fibbonacci seq of it.
        writeln(fib(f));
    }
}
```

## The implementation portion

When constructing both your assembler and Virtual CPU, you will have to put the syscalls in; in the same order.

IDs are handled at compile-time, so if there's an ID mismatch there could be catastrophic failures.

```d

// Assembler example
auto compiler = new Compiler(true, [new SysCallFibbonacciSeq()]);
ubyte[] myAwesomeCode = compiler.compile(myAwesomeCodeString);

// Processor example
auto processor = new CPU(myAwesomeCode, 32, 512);
processor.PushSyscalls([
	new SysCallFibbonacciSeq(processor)
]);
```