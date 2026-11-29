---
layout: post
title: "aphrodite; Reversing Windows binaries "
date: 2026-11-28
tags: [programming]
---

# 1. Debug Flags
# isBeingDebugged()



cherub.cpp
```
    while(!IsDebuggerPresent())
    {

        cout << "No debugger attached" << endl;

        Sleep(2000);
    }

    if(IsDebuggerPresent())
    {

        cout << "Debugger attached" << endl;
        return -1;
    }
```


```
hello
```
