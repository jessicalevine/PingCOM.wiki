The following are build flags that did not turn out to be necessary, but might come in handy some time later.

## Compiling
General: `-DUNICODE -D_WIN32_WINNT=0x0602 -DWIN32 -D_WIN32_DCOM -DCOM_NO_WINDOWS_H`

x_i.c: `-D_MIDL_USE_GUIDDEF_`

## Linking
General: `-lkernel32 -lrpcns4 -lrpcrt4`