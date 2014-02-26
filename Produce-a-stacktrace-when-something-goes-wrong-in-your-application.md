The small application below shows how to get a C++ stack trace when your application crashes.

**Note:** This really is a simple way which can help during debugging. To get strack traces etc. from deployed applications, it makes sense to use Minidumps instead as they contain must more verbose data to work with when trying to figure out why the application crashed. To generate Minidumps in a cross platform way, [Google Breakpad](https://code.google.com/p/google-breakpad/) is a good place to start.

In addition to the code snippet below, the following articles are useful resources on the topic:

1. [Using Google Breakpad with Qt](https://github.com/JPNaude/dev_notes/wiki/Using-Google-Breakpad-with-Qt)
2. [Generating a Minidump](http://blog.aaronballman.com/2011/05/generating-a-minidump/)
3. [Generating a Stack Crawl](http://blog.aaronballman.com/2011/04/generating-a-stack-crawl/)

## Linux Example

```C++
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// The code below was obtained from:
// http://stackoverflow.com/questions/77005/how-to-generate-a-stacktrace-when-my-gcc-c-app-crashes/1925461#1925461
#ifndef _GNU_SOURCE
#define _GNU_SOURCE
#endif
#ifndef __USE_GNU
#define __USE_GNU
#endif

#include <execinfo.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ucontext.h>
#include <unistd.h>

/* This structure mirrors the one found in /usr/include/asm/ucontext.h */
typedef struct _sig_ucontext {
    unsigned long     uc_flags;
    struct ucontext   *uc_link;
    stack_t           uc_stack;
    struct sigcontext uc_mcontext;
    sigset_t          uc_sigmask;
} sig_ucontext_t;

void crit_err_hdlr(int sig_num, siginfo_t * info, void * ucontext) {
    void *             array[50];
    void *             caller_address;
    char **            messages;
    int                size, i;
    sig_ucontext_t *   uc;

    uc = (sig_ucontext_t *)ucontext;

    /* Get the address at the time the signal was raised */
    #if defined(__i386__) // gcc specific
    caller_address = (void *) uc->uc_mcontext.eip; // EIP: x86 specific
    #elif defined(__x86_64__) // gcc specific
    caller_address = (void *) uc->uc_mcontext.rip; // RIP: x86_64 specific
    #else
    #error Unsupported architecture. // TODO: Add support for other arch.
    #endif

    fprintf(stderr, "\n");
    FILE * backtraceFile;

    // In this example we write the stacktrace to a file. However, we can also just fprintf to stderr (or do both).
    QString backtraceFilePath = "/home/my_user/stacktrace.txt;
    backtraceFile = fopen(backtraceFilePath.toUtf8().data(),"w");

    if (sig_num == SIGSEGV)
        fprintf(backtraceFile, "signal %d (%s), address is %p from %p\n",sig_num, strsignal(sig_num), info->si_addr,(void *)caller_address);
    else
        fprintf(backtraceFile, "signal %d (%s)\n",sig_num, strsignal(sig_num));

    size = backtrace(array, 50);
    /* overwrite sigaction with caller's address */
    array[1] = caller_address;
    messages = backtrace_symbols(array, size);
    /* skip first stack frame (points here) */
    for (i = 1; i < size && messages != NULL; ++i) {
        fprintf(backtraceFile, "[bt]: (%d) %s\n", i, messages[i]);
    }

    fclose(backtraceFile);
    free(messages);

    exit(EXIT_FAILURE);
}

void installSignal(int __sig) {
    struct sigaction sigact;
    sigact.sa_sigaction = crit_err_hdlr;
    sigact.sa_flags = SA_RESTART | SA_SIGINFO;
    if (sigaction(__sig, &sigact, (struct sigaction *)NULL) != 0) {
        fprintf(stderr, "error setting signal handler for %d (%s)\n",__sig, strsignal(__sig));
        exit(EXIT_FAILURE);
    }
}

int main(int argc, char *argv[]) {
    // This example uses Qt, but the concept is not limited to Qt.
    QCoreApplication a(argc, argv);

    // For overview of signals: http://pubs.opengroup.org/onlinepubs/009696699/basedefs/signal.h.html
    // Or, see the definitions in signum.h: http://repo-genesis3.cbi.utsa.edu/crossref/ns-sli/usr/include/bits/signum.h.html

    // For crashes, SIGSEV should be enough.
    installSignal(SIGSEGV);

    // But, you can install handlers for other signals as well:
    //installSignal(SIGBUS);
    //installSignal(SIGFPE);
    //installSignal(SIGILL);
    //installSignal(SIGINT);
    //installSignal(SIGPIPE);
    //installSignal(SIGQUIT);
    //installSignal(SIGTERM);
    //installSignal(SIGTSTP); # This is Ctrl+Z, we need to ignore it. This is to send the process to the background (suspend).
    //installSignal(SIGTTIN);
    //installSignal(SIGTTOU);
    //installSignal(SIGSYS);
    //installSignal(SIGXCPU);
    //installSignal(SIGXFSZ);

    return a.exec();
}
```

## Windows Example

I haven't explored stack traces on Windows but it is possible. However, using Google Breakpad and Minidumps as discussed at the beginning of this page is a better solution.