---
author: Marcus Koen
title: 1. Cracking - Debug Flags
---

A quick note: https://anti-debug.checkpoint.com/ is absolutely, fucking invaluable resource. This series will show how to patch all the checks mentioned.

# IsDebuggerPresent()
This function is from the Win32 API
Code used:
```
#include <iostream>
#include <windows.h>
using namespace std;

int main()
{

   // cout << "Hello world!" << endl;

    while(!IsDebuggerPresent())
    {

        cout << "No Debugger";
        system("cls");
    }
    //just realized to make this harder give no message
    //To increase difficulty maybe use a function, maybe a decoy as well
    cout << "Debugger Detected" << endl;
    return 0;
}
```
Assembly from said function in x64dbg

<pre><code>00007FF793CD16D0 | 55                       | push rbp                                |
00007FF793CD16D1 | 48:89E5                  | mov rbp,rsp                             |
00007FF793CD16D4 | 48:83EC 20               | sub rsp,20                              |
00007FF793CD16D8 | E8 4A010000              | call idp.7FF793CD1827                   |
00007FF793CD16DD | EB 28                    | jmp idp.7FF793CD1707                    |
00007FF793CD16DF | 48:8D05 6A390000         | lea rax,qword ptr ds:[7FF793CD5050]     | rax:EntryPoint, 00007FF793CD5050:"No Debugger"
00007FF793CD16E6 | 48:89C2                  | mov rdx,rax                             | rdx:EntryPoint, rax:EntryPoint
00007FF793CD16E9 | 48:8B05 F03C0000         | mov rax,qword ptr ds:[<&std::cout>]     | rax:EntryPoint
00007FF793CD16F0 | 48:89C1                  | mov rcx,rax                             | rax:EntryPoint
00007FF793CD16F3 | E8 58000000              | call <JMP.&std::basic_ostream<char, std |
00007FF793CD16F8 | 48:8D05 5D390000         | lea rax,qword ptr ds:[7FF793CD505C]     | rax:EntryPoint, 00007FF793CD505C:"cls"
00007FF793CD16FF | 48:89C1                  | mov rcx,rax                             | rax:EntryPoint
00007FF793CD1702 | E8 E11A0000              | call <JMP.&system>                      |
00007FF793CD1707 | 48:8B05 2A8C0000         | mov rax,qword ptr ds:[<IsDebuggerPresen | rax:EntryPoint
00007FF793CD170E | FFD0                     | call rax                                | rax:EntryPoint
<mark>00007FF793CD1710 | 85C0                     | test eax,eax                            |</mark>
00007FF793CD1712 | 0F94C0                   | sete al                                 |
00007FF793CD1715 | 84C0                     | test al,al                              |
00007FF793CD1717 | 75 C6                    | jne idp.7FF793CD16DF                    |
00007FF793CD1719 | 48:8D05 40390000         | lea rax,qword ptr ds:[7FF793CD5060]     | rax:EntryPoint, 00007FF793CD5060:"Debugger Detected"
00007FF793CD1720 | 48:89C2                  | mov rdx,rax                             | rdx:EntryPoint, rax:EntryPoint
00007FF793CD1723 | 48:8B05 B63C0000         | mov rax,qword ptr ds:[<&std::cout>]     | rax:EntryPoint
00007FF793CD172A | 48:89C1                  | mov rcx,rax                             | rax:EntryPoint
00007FF793CD172D | E8 1E000000              | call <JMP.&std::basic_ostream<char, std |
00007FF793CD1732 | 48:89C1                  | mov rcx,rax                             | rax:EntryPoint
00007FF793CD1735 | 48:8B05 B43C0000         | mov rax,qword ptr ds:[<&JMP.&std::basic | rax:EntryPoint
00007FF793CD173C | 48:89C2                  | mov rdx,rax                             | rdx:EntryPoint, rax:EntryPoint
00007FF793CD173F | E8 1C000000              | call <JMP.&std::ostream::operator<<(std |
00007FF793CD1744 | B8 00000000              | mov eax,0                               |
00007FF793CD1749 | 48:83C4 20               | add rsp,20                              |
00007FF793CD174D | 5D                       | pop rbp                                 |
00007FF793CD174E | C3                       | ret                                     |
</code></pre>
Patching
```
00007FF793CD1717 | 75 C6                    | jne idp.7FF793CD16DF                    |
```
To
```
00007FF793CD1717 | EB C6                    | jmp idp.7FF793CD16DF                    |
```
# CheckRemoteDebuggerPresent()
# Todo unpack dynamically stub .text section unencrypted @ runtime cust dll.
